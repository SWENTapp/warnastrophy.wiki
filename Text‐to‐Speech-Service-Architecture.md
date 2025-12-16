This page describes the architecture of Warnastrophy's vocal synthesis service (Text-to-speech), used for voice communication and the audio alerts in danger mode.

## Overview

The `TextToSpeechService` is a voice synthesis service that : 
- Converts text to synthesized speech
- Provides audio alerts in emergency situations
- Exposes the synthesis status for the UI
- Manages asynchronous initialization of the TTS engine
- Queues texts before initialization

## Global Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                  TextToSpeechService                        │
│  ┌───────────────────────────────────────────────────┐      │
│  │         Android TextToSpeech Engine               │      │
│  └───────────────┬───────────────────────────────────┘      │
│                  │                                          │
│                  ▼                                          │
│  ┌───────────────────────────────────────────────────┐      │
│  │         OnInitListener                            │      │
│  │  • Asynchronous initialization                    │      │
│  │  • Language configuration                         │      │
│  └───────────────┬───────────────────────────────────┘      │
│                  │                                          │
│                  ▼                                          │
│  ┌───────────────────────────────────────────────────┐      │
│  │   UtteranceProgressListener                       │      │
│  │  • onStart()    • onDone()                        │      │
│  │  • onError()                                      │      │
│  └───────────────┬───────────────────────────────────┘      │
│                  │                                          │
│                  ▼                                          │
│  ┌───────────────────────────────────────────────────┐      │
│  │   State Management (MutableStateFlow)             │      │
│  │   TextToSpeechUiState                             │      │
│  └───────────────┬───────────────────────────────────┘      │
│                  │                                          │
│                  ▼                                          │
│  ┌───────────────────────────────────────────────────┐      │
│  │   Pending Queue                                   │      │
│  │   Pending text if not initialized                 │      │
│  └───────────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
              ┌─────────────────────┐
              │  UI / Orchestrator  │
              │  Calls speak()      │
              │  Observes uiState   │
              └─────────────────────┘
```

## Service state

### `TextToSpeechUiState`

```kotlin
data class TextToSpeechUiState(
    val errorMessage: String? = null,    // Error message
    val isSpeaking: Boolean = false,     // Currently synthesizing
    val rms: Float = 0f,                 // Simulated level for visualization
    val spokenText: String? = null       // Text currently being read
)
```

**State transitions** : 

```
┌──────────────┐
│   Initial    │
│ isSpeaking   │
│   = false    │
└──────┬───────┘
       │
       │ speak("text")
       ▼
┌──────────────┐
│  Initializing│ ← If not yet initialized
│ pendingText  │
│   = "text"   │
└──────┬───────┘
       │
       │ onInit(SUCCESS)
       ▼
┌──────────────┐
│  Speaking    │
│ isSpeaking   │
│   = true     │
│ rms = 20.0   │
│ spokenText   │
└──────┬───────┘
       │
       │ onDone()
       ▼
┌──────────────┐
│   Done       │
│ isSpeaking   │
│   = false    │
│ rms = 0.0    │
│ spokenText   │
│   = null     │
└──────┬───────┘
       │
       │ onError()
       ▼
┌──────────────┐
│   Error      │
│ errorMessage │
│   set        │
│ isSpeaking   │
│   = false    │
└──────────────┘
```

## Interface and implementation

### `TextToSpeechServiceInterface` interface

```kotlin
interface TextToSpeechServiceInterface {
    val uiState: StateFlow<TextToSpeechUiState>
    
    /**
     * Synthesizes the provided text into speech.
     * If the engine is not initialized, queues the text.
     * 
     * @param text The text to synthesize
     */
    fun speak(text: String)
    
     /**
     * Stops the current synthesis and resets the state.
     * The engine remains available for new syntheses.
     */
    fun destroy()
}
```

### Main implementation

```kotlin
class TextToSpeechService(
    private val context: Context,
    private val errorHandler: ErrorHandler
) : OnInitListener, TextToSpeechServiceInterface
```

**Inheritance** : 

- `OnInitListener` : To handle the asynchronous initialization of the TTS engine
- `TextToSpeechServiceInterface` : Public interface of the service

## Voice synthesis mechanism

### 1. Asynchronous initialization

```kotlin
private var textToSpeech: TextToSpeech = TextToSpeech(context, this)
private var isInitialized = false
private var pendingText: String? = null

override fun onInit(status: Int) {
    isInitialized = status == TextToSpeech.SUCCESS
    
    if (isInitialized) {
        // Engine configuration
        textToSpeech.language = Locale.getDefault()
        textToSpeech.setOnUtteranceProgressListener(utteranceListener)
        
        // Pending text synthesis
        pendingText?.let {
            speak(it)
            pendingText = null
        }
    } else {
        // Initialization error
        _uiState.update {
            it.copy(errorMessage = "TTS initialization failed")
        }
        errorHandler.addErrorToScreen(
            ErrorType.TEXT_TO_SPEECH_ERROR,
            Screen.Communication
        )
    }
}
```

**Initialization flow** : 

```
TextToSpeechService created
       │
       ▼
TextToSpeech(context, this)
       │
       │ [Asynchronous initialization]
       │
       ▼
onInit(status) called
       │
       ├─── SUCCESS ──────┐
       │                  ▼
       │          ┌──────────────┐
       │          │ Configure    │
       │          │ language     │
       │          └──────┬───────┘
       │                 │
       │                 ▼
       │          ┌──────────────┐
       │          │ Set listener │
       │          └──────┬───────┘
       │                 │
       │                 ▼
       │          ┌──────────────┐
       │          │ Speak pending│
       │          │    text      │
       │          └──────────────┘
       │
       └─── ERROR ────────┐
                          ▼
                  ┌──────────────┐
                  │ Set error    │
                  │   message    │
                  └──────────────┘
```

### 2. `UtteranceProgressListener`

```kotlin
private val utteranceListener = object : UtteranceProgressListener() {
    override fun onStart(utteranceId: String?) {
        _uiState.value = _uiState.value.copy(
            isSpeaking = true,
            rms = DEFAULT_RMS,  // 20.0f
            errorMessage = null,
            spokenText = _uiState.value.spokenText ?: pendingText
        )
    }
    
    override fun onDone(utteranceId: String?) {
        _uiState.value = _uiState.value.copy(
            isSpeaking = false,
            rms = 0f,
            spokenText = null
        )
    }
    
    override fun onError(utteranceId: String?, errorCode: Int) {
        _uiState.value = _uiState.value.copy(
            rms = 0f,
            errorMessage = "Speech synthesis error"
        )
        errorHandler.addErrorToScreen(
            ErrorType.TEXT_TO_SPEECH_ERROR,
            Screen.Communication
        )
        destroy()
    }
}
```

**Synthesis lifecycle callbacks** : 

| Callback | Triggering | Action |
|----------|---------------|--------|
| `onStart()` | Start synthesis | `isSpeaking = true`, `rms = 20.0` |
| `onDone()` | Eng synthesis | `isSpeaking = false`, reset state |
| `onError()` | Synthesis error | Set error, call `destroy()` |

**Difference with Speech-to-Text** : 

- No automatic restart on error
- Simulated RMS (constant) vs. actual microphone RMS
- No parsing/confirmation logic

### 3. `speak()` function

```kotlin
override fun speak(text: String) {
    pendingText = text
    if (text.isBlank()) return
    
    // Reset if necessary
    if (!isInitialized) {
        textToSpeech = TextToSpeech(context, this)
        return // Will be synchronized after onInit via pendingText
    }
    
    val engine = textToSpeech
    
    // Update state
    _uiState.value = _uiState.value.copy(spokenText = text)
    
    // Generation of a unique ID for this synthesis
    val utteranceId = System.currentTimeMillis().toString()
    
    // Synthesis with QUEUE_FLUSH mode (replaces any ongoing synthesis)
    val result = engine.speak(text, TextToSpeech.QUEUE_FLUSH, null, utteranceId)
    
    if (result == TextToSpeech.ERROR) {
        _uiState.value = _uiState.value.copy(
            rms = 0f,
            errorMessage = "Speech synthesis error"
        )
        errorHandler.addErrorToScreen(
            ErrorType.TEXT_TO_SPEECH_ERROR,
            Screen.Communication
        )
    }
}
```

**Queue modes** : 

```kotlin
// QUEUE_FLUSH : Replaces the ongoing synthesis
engine.speak(text, TextToSpeech.QUEUE_FLUSH, null, utteranceId)

// QUEUE_ADD : Add to queue
engine.speak(text, TextToSpeech.QUEUE_ADD, null, utteranceId)
```

**In Warnastrophy**: `QUEUE_FLUSH` is used to ensure that emergency alerts are immediately audible.

### 4. `pendingText` handling

```kotlin
private var pendingText: String? = null

// When calling speak() before initialization
override fun speak(text: String) {
    pendingText = text
    if (!isInitialized) {
        textToSpeech = TextToSpeech(context, this)
        return // Pending text
    }
    // ... normal synthesis
}

// After initialization
override fun onInit(status: Int) {
    if (status == TextToSpeech.SUCCESS) {
        // ... configuration
        
        pendingText?.let {
            speak(it)
            pendingText = null
        }
    }
}
```

**`pendingText` scenario** : 

```
T=0s    Service created
        └─→ TextToSpeech(context, this)
            └─→ Asynchronous initialization...

T=0.1s  speak("Emergency alert") called
        ├─→ isInitialized = false
        ├─→ pendingText = "Emergency alert"
        └─→ return (no synthesis)

T=0.5s  onInit(SUCCESS) called
        ├─→ isInitialized = true
        ├─→ Configure language, listener
        ├─→ pendingText = "Emergency alert"
        └─→ speak("Emergency alert")
            ├─→ Synthesis completed
            └─→ pendingText = null
```

### 5. Resources clean-up

```kotlin
override fun destroy() {
    textToSpeech.stop()
    _uiState.value = TextToSpeechUiState() // Reset state
}

fun shutdown() {
    textToSpeech.shutdown()
    isInitialized = false
    pendingText = null
    _uiState.value = TextToSpeechUiState()
}
```

**Difference `destroy()` vs `shutdown()`** : 

| Method | Action | Usage |
|---------|--------|-------------|
| `destroy()` |  Stops the on-going synthesis, resets state | Between two syntheses |
| `shutdown()` | Completely frees the TTS engine | Final service's destruction |

**Importance**: `shutdown()` must be called to release the system resources of the TTS engine.

## Initialization in the application

### `StateManagerService`

```kotlin
object StateManagerService {
    lateinit var textToSpeechService: TextToSpeechServiceInterface
    
    fun init(context: Context) {
        // ... other initializations
        
        //  Initializing the speech synthesis service  
        textToSpeechService = TextToSpeechService(appContext, errorHandler)
        
        // ... other initializations
    }
    
    fun shutdown() {
        // ... cleaning-up other resources
        
        if (::textToSpeechService.isInitialized) {
            (textToSpeechService as? TextToSpeechService)?.shutdown()
        }
    }
}
```
