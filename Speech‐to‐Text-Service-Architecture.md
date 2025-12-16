This page describes the the architecture of Warnastrophy's speech recognition service (Speech-to-Text), 
used primarily for voice confirmation in danger mode.

## Overview

The `SpeechToTextService` is a voice recognition service that : 
- Listens to user audio input in real time
- Transcribes speech into text
- Detects "yes" or "no" confirmations
- Provides visualization data (RMS level)
- Automatically retries if recognition fails

## Global architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    SpeechToTextService                      │
│  ┌───────────────────────────────────────────────────┐      │
│  │         Android SpeechRecognizer API              │      │
│  └───────────────┬───────────────────────────────────┘      │
│                  │                                          │
│                  ▼                                          │
│  ┌───────────────────────────────────────────────────┐      │
│  │         RecognitionListener                       │      │
│  │  • onResults()      • onError()                   │      │
│  │  • onRmsChanged()   • onReadyForSpeech()          │      │
│  └───────────────┬───────────────────────────────────┘      │
│                  │                                          │
│                  ▼                                          │
│  ┌───────────────────────────────────────────────────┐      │
│  │   State Management (MutableStateFlow)             │      │
│  │   SpeechRecognitionUiState                        │      │
│  └───────────────┬───────────────────────────────────┘      │
│                  │                                          │
│                  ▼                                          │
│  ┌───────────────────────────────────────────────────┐      │
│  │   Confirmation Logic                              │      │
│  │   parseConfirmation()                             │      │
│  └───────────────┬───────────────────────────────────┘      │
│                  │                                          │
│                  ▼                                          │
│  ┌───────────────────────────────────────────────────┐      │
│  │   Coroutine Continuation                          │      │
│  │   Resume with Result<Boolean>                     │      │
│  └───────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
              ┌─────────────────────┐
              │  UI / Orchestrator  │
              │  Observes uiState   │
              │  Waits confirmation │
              └─────────────────────┘
```

## Service state

### `SpeechRecognitionUiState`

```kotlin
data class SpeechRecognitionUiState(
    val isListening: Boolean = false,        // Listening service
    val rmsLevel: Float = 0f,                // Audio level for visualization
    val recognizedText: String? = null,      // Last recognized text
    val errorMessage: String? = null,        // Error message
    val isConfirmed: Boolean? = null         // true = "yes", false = "no", null = in progress
)
```

**State transitions** : 

```
┌──────────────┐
│   Initial    │
│ isListening  │
│   = false    │
└──────┬───────┘
       │
       │ listenForConfirmation()
       ▼
┌──────────────┐
│  Listening   │
│ isListening  │
│   = true     │
│ rmsLevel     │
│  updating    │
└──────┬───────┘
       │
       ├─── Non-confirmation Text  ──┐
       │                             │
       │                             ▼
       │                     ┌──────────────┐
       │                     │   Restart    │
       │                     │  Listening   │
       │                     └──────┬───────┘
       │                            │
       │◄───────────────────────────┘
       │
       ├─── "yes" / "no" ───┐
       │                    │
       │                    ▼
       │            ┌──────────────┐
       │            │ isConfirmed  │
       │            │   = true/    │
       │            │     false    │
       │            └──────┬───────┘
       │                   │
       │                   ▼
       │            ┌──────────────┐
       │            │ Complete &   │
       │            │   Return     │
       │            └──────────────┘
       │
       └─── Error  ───┐
                      │
                      ▼
              ┌──────────────┐
              │ errorMessage │
              │   set        │
              └──────┬───────┘
                     │
                     ▼
              ┌──────────────┐
              │   Restart    │
              │  Listening   │
              └──────────────┘
```

## Interface and implementation

### `SpeechToTextServiceInterface`

```kotlin
interface SpeechToTextServiceInterface {
    val uiState: StateFlow<SpeechRecognitionUiState>
    
    /**
     * Listens until it receives a “yes” or “no” confirmation.
     * Pauses until a response is detected.
     * 
     * @return true if “yes”, false if “no”
     * @throws CancellationException if recognition is not available
     */
    suspend fun listenForConfirmation(): Boolean
    
    /**
     * Frees the service's resources.
     * Must be called when the service is no longer needed.
     */
    fun destroy()
}
```

### Main implementation

### 1. Intent configuration

```kotlin
private val speechRecognizerIntent =
    Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH).apply {
        putExtra(
            RecognizerIntent.EXTRA_LANGUAGE_MODEL,
            RecognizerIntent.LANGUAGE_MODEL_FREE_FORM
        )
        putExtra(RecognizerIntent.EXTRA_LANGUAGE, Locale.ENGLISH.toString())
    }
```

**Parameters** : 
- `LANGUAGE_MODEL_FREE_FORM` : Free speech recognition (vs. web search)
- `EXTRA_LANGUAGE` : English only for confirmations

### `RecognitionListener`

```kotlin
private val recognitionListener = object : RecognitionListener {
    override fun onResults(results: Bundle?) {
        val matches = results?.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)
        if (matches.isNullOrEmpty()) {
            // No result, continue listening
            _uiState.update {
                it.copy(isListening = true, recognizedText = null, errorMessage = null)
            }
            return
        }
        
        val spokenText = matches[0] // Best match
        _uiState.update { it.copy(recognizedText = spokenText) }
        
        when (val confirmation = parseConfirmation(spokenText)) {
            null -> {
                // Not a confirmation, retry
                _uiState.update {
                    it.copy(isListening = true, recognizedText = spokenText)
                }
                restartListening()
            }
            else -> {
                // Confirmation detected, complete
                _uiState.update { it.copy(isConfirmed = confirmation) }
                completeListening(spokenText)
            }
        }
    }
    
    override fun onError(error: Int) {
        // Recognition error, retry
        _uiState.update {
            it.copy(errorMessage = "no matches found", isListening = false)
        }
        restartListening()
    }
    
    override fun onRmsChanged(rmsdB: Float) {
        // Audio level update for visualization
        _uiState.update { it.copy(rmsLevel = rmsdB.coerceAtLeast(0f)) }
    }
    
    // ... other methods (onReadyForSpeech, onBeginningOfSpeech, etc.)
}
```

**Main callbacks** : 

| Callback | Triggering | Action |
|----------|---------------|--------|
| `onResults()` | Recognized text | Analyzes and parses confirmation |
| `onError()` | Recognition error | Restarts listening |
| `onRmsChanged()` | Audio level changes | Updates visualization |
| `onReadyForSpeech()` | Ready for listening | No action |
| `onBeginningOfSpeech()` | Start of speech detected | No action |
| `onEndOfSpeech()` | End of speech detected | No action |

### 3. Confirmations parsing

```kotlin
private fun parseConfirmation(text: String?): Boolean? {
    return when (text?.lowercase(Locale.ROOT)?.trim()) {
        "yes",
        "yeah" -> true
        "no" -> false
        else -> null
    }
}
```

**Logic** : 
- "yes", "yeah" → `true` (positive confirmation)
- "no" → `false` (negative confirmation)
- Other text → `null` (not a confirmation, continue listening)

**Examples** : 

| Recognized text | Result | Action |
|---------------|----------|--------|
| "yes" | `true` | Immediately returns |
| "yeah" | `true` | Immediately returns |
| "no" | `false` | Immediately returns |
| "hello" | `null` | Continue listening |
| "maybe" | `null` | Continue listening |
| "I don't know" | `null` | Continue listening |

### 4. suspend function `listenForConfirmation()` 

```kotlin
override suspend fun listenForConfirmation() = suspendCancellableCoroutine { continuation ->
    // 1. Check voice recognition availability
    if (!SpeechRecognizer.isRecognitionAvailable(context)) {
        errorHandler.addErrorToScreen(
            ErrorType.SPEECH_RECOGNITION_ERROR,
            Screen.Communication
        )
        continuation.cancel(
            CancellationException("Speech recognition not available")
        )
        return@suspendCancellableCoroutine
    }
    
    // 2. Initialize state
    _uiState.value = _uiState.value.copy(
        isListening = true,
        rmsLevel = 0f,
        recognizedText = null,
        errorMessage = null
    )
    
    // 3. Save progress to continue later
    currentContinuation = continuation
    
    // 4. Start recognition
    speechRecognizer.apply {
        setRecognitionListener(recognitionListener)
        startListening(speechRecognizerIntent)
    }
    
    // 5. Handle cancellation
    continuation.invokeOnCancellation {
        currentContinuation = null
        _uiState.value = _uiState.value.copy(isListening = false)
        destroy()
    }
}
```

**Suspension mechanism** : 

```
Caller (Orchestrator)
       │
       │ launch { listenForConfirmation() }
       ▼
suspendCancellableCoroutine
       │
       │ Coroutine suspension
       │ continuation saved
       │
       ▼
  [Pending]
       │
       │ [User talks]
       │
       ▼
RecognitionListener.onResults()
       │
       │ parseConfirmation() → true/false
       │
       ▼
completeListening()
       │
       │ continuation.resumeWith(Result.success(confirmed))
       │
       ▼
Caller resumes
       │
       │ val result = listenForConfirmation()
       ▼
  Continue execution
```

### 5. Listening completion

```kotlin
private fun completeListening(spokenText: String) {
    // 1. Parse confirmation
    val confirmed = parseConfirmation(spokenText) ?: false
    
    // 2. Retrieve and clean-up continuation
    val continuation = currentContinuation
    currentContinuation = null
    
    // 3. Update final state
    _uiState.update {
        it.copy(
            isListening = false,
            rmsLevel = 0f,
            recognizedText = spokenText,
            errorMessage = null
        )
    }
    
    // 4. Stop recognizer
    speechRecognizer.stopListening()
    speechRecognizer.destroy()
    speechRecognizer = SpeechRecognizer.createSpeechRecognizer(context)
    
    // 5. Resume coroutine with the result
    continuation?.resumeWith(Result.success(confirmed))
}
```

### 6. Automatic restart

```kotlin
private fun restartListening() {
    _uiState.update {
        it.copy(isListening = true, rmsLevel = 0f, errorMessage = null)
    }
    speechRecognizer.startListening(speechRecognizerIntent)
}
```

**Restart cases** : 

- Text recognized, but not a confirmation
- Recognition error (e.g.: ambient noise)
- No obtained result

