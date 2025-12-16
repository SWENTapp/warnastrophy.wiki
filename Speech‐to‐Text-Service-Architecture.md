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

## Initialization in the application

### `StateManagerService`

```kotlin
object StateManagerService {
    lateinit var speechToTextService: SpeechToTextServiceInterface
    
    fun init(context: Context) {
        // ... other initializations
        
        // Initializing the voice recognition service
        speechToTextService = SpeechToTextService(appContext, errorHandler)
        
        // ... other initializations
    }
    
    fun shutdown() {
        // ... cleaning-up other services
        
        if (::speechToTextService.isInitialized) {
            speechToTextService.destroy()
        }
    }
}
```

### `MainActivity`

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // Initializing all services
        StateManagerService.init(applicationContext)
        
        // ... remaining code
    }
}
```

## Usage in `DangerModeOrchestrator`

### Voice confirmation activation

```kotlin
class DangerModeOrchestrator {
    private var _voiceConfirmationEnabled = false
    
    fun setVoiceConfirmationEnabled(enabled: Boolean) {
        _voiceConfirmationEnabled = enabled
    }
}
```

### Voice confirmation flow

```kotlin
private suspend fun triggerEmergencyProtocol(preferences: DangerModePreferences) {
    // ... creation of PendingAction
    
    _state.value = OrchestratorState(
        isWaitingForConfirmation = true,
        pendingAction = pendingAction,
        confirmationTimeoutSeconds = CONFIRMATION_TIMEOUT_SECONDS
    )
    
    // Check if voice confirmation enabled
    if (_voiceConfirmationEnabled) {
        // Display voice confirmation screen
        _showVoiceConfirmationScreen.value = true
    } else {
        // Execute action directly
        scope.launch { executeEmergencyAction(pendingAction) }
    }
}
```

### Voice confirmation screen (UI example)

```kotlin
@Composable
fun VoiceConfirmationScreen(
    speechToTextService: SpeechToTextServiceInterface,
    onConfirmed: () -> Unit,
    onCancelled: () -> Unit
) {
    val uiState by speechToTextService.uiState.collectAsState()
    
    LaunchedEffect(Unit) {
        try {
            // Start listening
            val confirmed = speechToTextService.listenForConfirmation()
            
            if (confirmed) {
                onConfirmed()
            } else {
                onCancelled()
            }
        } catch (e: CancellationException) {
            onCancelled()
        }
    }
    
    Column(
        modifier = Modifier.fillMaxSize(),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalAlignment = Alignment.CenterVertically
    ) {
        // Visual audio level indicator
        if (uiState.isListening) {
            AudioLevelIndicator(level = uiState.rmsLevel)
        }
        
        // Recognized text
        uiState.recognizedText?.let { text ->
            Text("Recognized: $text")
        }
        
        // Error message
        uiState.errorMessage?.let { error ->
            Text("Error: $error", color = Color.Red)
        }
        
        // Instructions
        Text("Say 'Yes' to confirm or 'No' to cancel")
    }
}
```

## Mock for the tests

### MockSpeechToTextService

```kotlin
class MockSpeechToTextService : SpeechToTextServiceInterface {
    private val _uiState = MutableStateFlow(SpeechRecognitionUiState())
    override val uiState: StateFlow<SpeechRecognitionUiState> = _uiState
    
    override suspend fun listenForConfirmation(): Boolean {
        _uiState.value = SpeechRecognitionUiState(
            isListening = true,
            recognizedText = "yes"
        )
        return true
    }
    
    override fun destroy() {
        _uiState.value = SpeechRecognitionUiState()
    }
}
```

**Use in testing** :

```kotlin
@Test
fun `voice confirmation triggers emergency action`() = runTest {
    // Given
    val mockSpeechService = MockSpeechToTextService()
    val orchestrator = DangerModeOrchestrator(
        // ... autres dépendances
    )
    orchestrator.setVoiceConfirmationEnabled(true)
    
    // When
    orchestrator.triggerEmergencyProtocol(preferences)
    val confirmed = mockSpeechService.listenForConfirmation()
    if (confirmed) {
        orchestrator.onConfirmation()
    }
    
    // Then
    verify(smsSender).sendSms(any(), any())
}
```

## Usage scenarios

### Scenario 1 : Voice confirmation succeeded

```
T=0s    Danger detected, emergency protocol triggered
        └─→ _showVoiceConfirmationScreen = true

T=1s    Confirmation screen displayed
        └─→ LaunchedEffect starts listenForConfirmation()

T=1s    SpeechToTextService
        ├─→ isListening = true
        ├─→ speechRecognizer.startListening()
        └─→ Suspended coroutine

T=3s    User says "hello"
        ├─→ onResults(["hello"])
        ├─→ parseConfirmation("hello") = null
        ├─→ recognizedText = "hello"
        └─→ restartListening()

T=5s    User says "yes"
        ├─→ onResults(["yes"])
        ├─→ parseConfirmation("yes") = true
        ├─→ isConfirmed = true
        ├─→ completeListening("yes")
        │   ├─→ speechRecognizer.stopListening()
        │   └─→ continuation.resumeWith(Result.success(true))
        └─→ Coroutine resumes with result = true

T=5s    UI received result = true
        └─→ onConfirmed() called

T=5s    Orchestrator
        ├─→ _showVoiceConfirmationScreen = false
        └─→ executeEmergencyAction(pendingAction)

T=6s    SMS sent, appel launched
```

### Scenario 2 : Vocal refusal

```
T=0s    [Same beginning as scenario 1]

T=5s    User says "no"
        ├─→ onResults(["no"])
        ├─→ parseConfirmation("no") = false
        ├─→ isConfirmed = false
        ├─→ completeListening("no")
        └─→ continuation.resumeWith(Result.success(false))

T=5s    UI received result = false
        └─→ onCancelled() called

T=5s    Orchestrator
        ├─→ _showVoiceConfirmationScreen = false
        ├─→ lastActionTaken = Cancelled
        └─→ No emergency action executed
```

### Scenario 3 : Recognition not available

```
T=0s    Danger detected, protocol triggered
        └─→ _showVoiceConfirmationScreen = true

T=1s    LaunchedEffect starts listenForConfirmation()
        ├─→ isRecognitionAvailable(context) = false
        ├─→ errorHandler.addError(SPEECH_RECOGNITION_ERROR)
        └─→ continuation.cancel(CancellationException)

T=1s    UI catch CancellationException
        └─→ onCancelled() called

T=1s    Fallback : Execution without voice confirmation
        or error display to the user
```

### Scenario 4 : Repeated recognition errors

```
T=0s    [Normal beginning]

T=2s    Ambient noise too loud 
        ├─→ onError(ERROR_SPEECH_TIMEOUT)
        ├─→ errorMessage = "no matches found"
        └─→ restartListening()

T=4s    User says something inaudible
        ├─→ onResults([]) (empty list)
        ├─→ recognizedText = null
        └─→ Continues listening (no restart)

T=6s    User says "yes" louder
        ├─→ onResults(["yes"])
        ├─→ parseConfirmation("yes") = true
        └─→ Success
```

## Permissions handling

```xml
<manifest>
    <uses-permission android:name="android.permission.RECORD_AUDIO" />
</manifest>
```

### Verification at runtime

```kotlin
// In the Activity or ViewModel
private val recordAudioPermission = android.Manifest.permission.RECORD_AUDIO

fun checkAndRequestPermission() {
    when {
        ContextCompat.checkSelfPermission(
            context,
            recordAudioPermission
        ) == PackageManager.PERMISSION_GRANTED -> {
            // Permission granted, use the service
            startVoiceConfirmation()
        }
        
        shouldShowRequestPermissionRationale(recordAudioPermission) -> {
            // Display explanation before asking
            showPermissionRationale()
        }
        
        else -> {
            // Ask the permission
            requestPermissionLauncher.launch(recordAudioPermission)
        }
    }
}

private val requestPermissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestPermission()
) { isGranted: Boolean ->
    if (isGranted) {
        startVoiceConfirmation()
    } else {
        // Permission denied, disable voice confirmation
        orchestrator.setVoiceConfirmationEnabled(false)
    }
}
```

### Handling lack of permission

```kotlin
try {
    val confirmed = speechToTextService.listenForConfirmation()
    // ...
} catch (e: SecurityException) {
    // Missing RECORD_AUDIO permission
    Log.e(TAG, "RECORD_AUDIO permission not granted")
    errorHandler.addError(ErrorType.PERMISSION_DENIED)
    
    // Fallback : execute without confirmation
    executeEmergencyAction(pendingAction)
}
```

### Android error types

```kotlin
// SpeechRecognizer constants
ERROR_AUDIO = 3                 // Audio error
ERROR_CLIENT = 5                // Client error
ERROR_INSUFFICIENT_PERMISSIONS = 9  // Missing permission
ERROR_NETWORK = 2               // Network error
ERROR_NETWORK_TIMEOUT = 1       // Network timeout
ERROR_NO_MATCH = 7              // No match
ERROR_RECOGNIZER_BUSY = 8       // Recognizer busy
ERROR_SERVER = 4                // Server error
ERROR_SPEECH_TIMEOUT = 6        // Speech timeout
```

### Error handling

```kotlin
override fun onError(error: Int) {
    val errorMessage = when (error) {
        SpeechRecognizer.ERROR_AUDIO -> "Audio recording error"
        SpeechRecognizer.ERROR_CLIENT -> "Client side error"
        SpeechRecognizer.ERROR_INSUFFICIENT_PERMISSIONS -> "Permission denied"
        SpeechRecognizer.ERROR_NETWORK -> "Network error"
        SpeechRecognizer.ERROR_NETWORK_TIMEOUT -> "Network timeout"
        SpeechRecognizer.ERROR_NO_MATCH -> "No speech match"
        SpeechRecognizer.ERROR_RECOGNIZER_BUSY -> "Recognition service busy"
        SpeechRecognizer.ERROR_SERVER -> "Server error"
        SpeechRecognizer.ERROR_SPEECH_TIMEOUT -> "No speech input"
        else -> "Unknown error: $error"
    }
    
    Log.w(TAG, "Speech recognition error: $errorMessage")
    
    _uiState.update {
        it.copy(
            errorMessage = errorMessage,
            isListening = false,
            rmsLevel = 0f
        )
    }
    
    // Automatically retry, except for critical errors
    if (error !in criticalErrors) {
        restartListening()
    } else {
        // Critical error, cancel and notify
        currentContinuation?.cancel(
            CancellationException("Critical error: $errorMessage")
        )
        currentContinuation = null
    }
}

private val criticalErrors = setOf(
    SpeechRecognizer.ERROR_INSUFFICIENT_PERMISSIONS,
    SpeechRecognizer.ERROR_CLIENT
)
```

## Resources clean-up

### `destroy()` method

```kotlin
override fun destroy() {
    // 1. Clean-up continuation
    currentContinuation = null
    
    // 2. Stop and destroy recognizer
    speechRecognizer.stopListening()
    speechRecognizer.destroy()
    
    // 3. Recreate a new recognizer for a future usage
    speechRecognizer = SpeechRecognizer.createSpeechRecognizer(context)
    
    // 4. Reset state
    _uiState.value = SpeechRecognitionUiState()
}
```

**When to call `destroy()`** : 
- When the Activity/Fragment is destroyed
- When the service is no longer necessary
- In the coroutine `invokeOnCancellation`
- In `StateManagerService.shutdown()`

### In an Activity

```kotlin
class VoiceConfirmationActivity : ComponentActivity() {
    private val speechService by lazy {
        StateManagerService.speechToTextService
    }
    
    override fun onDestroy() {
        super.onDestroy()
        speechService.destroy()
    }
}
```

### In a Composable

```kotlin
@Composable
fun VoiceConfirmationScreen() {
    val speechService = remember {
        StateManagerService.speechToTextService
    }
    
    DisposableEffect(Unit) {
        onDispose {
            speechService.destroy()
        }
    }
    
    // ... rest of composable
}
```

## Best practices

### 1. Always clean-up the resources

```kotlin
// ❌ BAD
fun useService() {
    val service = SpeechToTextService(context)
    service.listenForConfirmation()
    // Not cleaned-up service - memory leak !
}

// ✅ GOOD
@Composable
fun VoiceConfirmationScreen() {
    val service = remember { StateManagerService.speechToTextService }
    
    DisposableEffect(Unit) {
        onDispose {
            service.destroy()
        }
    }
}
```

### 2. Observe the state for the reactive UI

```kotlin
// ✅ GOOD
@Composable
fun VoiceConfirmationUI() {
    val uiState by speechService.uiState.collectAsState()
    
    when {
        uiState.isListening -> ListeningIndicator(uiState.rmsLevel)
        uiState.recognizedText != null -> RecognizedText(uiState.recognizedText)
        uiState.errorMessage != null -> ErrorDisplay(uiState.errorMessage)
    }
}
```

### 3. Correctly handle life cycle

```kotlin
// ✅ GOOD
class VoiceViewModel : ViewModel() {
    private val speechService = StateManagerService.speechToTextService
    
    fun startListening() {
        viewModelScope.launch {
            try {
                val confirmed = speechService.listenForConfirmation()
                handleConfirmation(confirmed)
            } catch (e: CancellationException) {
                handleCancellation()
            }
        }
    }
    
    override fun onCleared() {
        super.onCleared()
        speechService.destroy()
    }
}
```

### 4. Correctly use `suspendCancellableCoroutine`

```kotlin
// ✅ GOOD - Cancellation handling
suspend fun listenForConfirmation() = suspendCancellableCoroutine { continuation ->
    currentContinuation = continuation
    
    // Clean-up on cancellation
    continuation.invokeOnCancellation {
        currentContinuation = null
        _uiState.value = _uiState.value.copy(isListening = false)
        destroy()
    }
    
    speechRecognizer.startListening(intent)
}
```

### 5. Test with Mock, not with the real service

```kotlin
// ✅ GOOD - Deterministic tests
@Test
fun `voice confirmation flow`() = runTest {
    val mockService = MockSpeechToTextService()
    val orchestrator = DangerModeOrchestrator(
        speechService = mockService
    )
    
    orchestrator.setVoiceConfirmationEnabled(true)
    // ... test logic
}
```

## Complete sequence diagram

```
User    UI/Comp   Speech      Android      Cont-
        osable    Service   Recognizer    inuation
 │         │         │           │           │
 │  Danger │         │           │           │
 │ detected│         │           │           │
 ├────────>│         │           │           │
 │         │         │           │           │
 │         │ listen  │           │           │
 │         │ForConf  │           │           │
 │         ├────────>│           │           │
 │         │         │           │           │
 │         │      suspend        │           │
 │         │   cancellable       │           │
 │         │   coroutine         │           │
 │         │         │           │           │
 │         │         │ save      │           │
 │         │         │continuation           │
 │         │         ├──────────────────────>│
 │         │         │           │           │
 │         │         │ start     │           │
 │         │         │Listening  │           │
 │         │         ├──────────>│           │
 │         │         │           │           │
 │         │ [suspended]         │           │
 │         │         │           │           │
 │  Says   │         │           │           │
 │ "hello" │         │           │           │
 ├────────────────────────────────>          │
 │         │         │           │           │
 │         │         │ onResults │           │
 │         │         │<──────────┤           │
 │         │         │           │           │
 │         │      parse="hello"  │           │
 │         │         │           │           │
 │         │      restart        │           │
 │         │         ├──────────>│           │
 │         │         │           │           │
 │  Says   │         │           │           │
 │  "yes"  │         │           │           │
 ├────────────────────────────────>          │
 │         │         │           │           │
 │         │         │ onResults │           │
 │         │         │<──────────┤           │
 │         │         │           │           │
 │         │      parse="yes"    │           │
 │         │      =true          │           │
 │         │         │           │           │
 │         │         │ stop      │           │
 │         │         ├──────────>│           │
 │         │         │           │           │
 │         │         │ resume    │           │
 │         │         │ (true)    │           │
 │         │         ├──────────────────────>│
 │         │         │           │           │
 │         │ [resumes]           │           │
 │         │<────────┤           │           │
 │         │  true   │           │           │
 │         │         │           │           │
 │         │ onConf  │           │           │
 │         │irmed()  │           │           │
 │         ├────────────────────────────────────> Orchestrator
 │         │         │           │           │
```

## Summary

Warnastrophy's `SpeechToTextService` is a sophisticated component that:

1. **Uses the Android API** for speech recognition to transcribe speech
2. **Pauses coroutines** until a valid confirmation is obtained
3. **Automatically retries** if the text is not a confirmation
4. **Handles errors** robustly with fallbacks
5. **Provides UI status** in real time via StateFlow
6. **Cleans up resources** properly to avoid memory leaks
7. **Supports testing** via an interface and mock

The service is primarily used in Danger Mode to obtain voice confirmation before executing emergency actions, providing a crucial hands-free experience in emergency situations.

## Resources

- [Android SpeechRecognizer](https://developer.android.com/reference/android/speech/SpeechRecognizer)
- [RecognizerIntent](https://developer.android.com/reference/android/speech/RecognizerIntent)
- [Kotlin Coroutines](https://kotlinlang.org/docs/coroutines-overview.html)
- [suspendCancellableCoroutine](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/suspend-cancellable-coroutine.html)
- [StateFlow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/)