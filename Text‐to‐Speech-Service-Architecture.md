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
### `MainActivity`

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        // Initialization of all services
        StateManagerService.init(applicationContext)
        
        // ... remaining code
    }
    
    override fun onDestroy() {
        super.onDestroy()
        StateManagerService.shutdown()
    }
}
```

## Use in the application

### 1. Voice alerts in Danger Mode

```kotlin
class DangerModeOrchestrator(
    private val ttsService: TextToSpeechServiceInterface = 
        StateManagerService.textToSpeechService
) {
    private fun announceEmergency() {
        val message = "Emergency detected. Sending alert to emergency contacts."
        ttsService.speak(message)
    }
    
    fun onDangerDetected() {
        announceEmergency()
        // ... rest of the logic
    }
}
```

### 2. Voice confirmation with TTS + STT

```kotlin
@Composable
fun VoiceConfirmationScreen(
    ttsService: TextToSpeechServiceInterface,
    sttService: SpeechToTextServiceInterface,
    onConfirmed: () -> Unit,
    onCancelled: () -> Unit
) {
    LaunchedEffect(Unit) {
        // 1. Announce the question
        ttsService.speak("Do you need help? Say yes or no.")
        
        // 2. Wait for the synthesis to finish
        ttsService.uiState
            .first { !it.isSpeaking }
        
        // 3. Listen the answer
        try {
            val confirmed = sttService.listenForConfirmation()
            if (confirmed) {
                ttsService.speak("Sending emergency alert now.")
                onConfirmed()
            } else {
                ttsService.speak("Alert cancelled.")
                onCancelled()
            }
        } catch (e: CancellationException) {
            ttsService.speak("No response detected. Alert cancelled.")
            onCancelled()
        }
    }
    
    // ... UI
}
```

### 3. Voice feedback for actions

```kotlin
class EmergencyActionsViewModel(
    private val ttsService: TextToSpeechServiceInterface
) : ViewModel() {
    
    fun onSmsSent(success: Boolean) {
        if (success) {
            ttsService.speak("Emergency message sent successfully.")
        } else {
            ttsService.speak("Failed to send emergency message. Please try again.")
        }
    }
    
    fun onCallPlaced(success: Boolean) {
        if (success) {
            ttsService.speak("Calling emergency contact.")
        } else {
            ttsService.speak("Failed to place call. Please dial manually.")
        }
    }
}
```

### 4. Voice instructions for navigation

```kotlin
class NavigationViewModel(
    private val ttsService: TextToSpeechServiceInterface
) : ViewModel() {
    
    fun announceDirection(direction: String, distance: Int) {
        val message = "In $distance meters, $direction"
        ttsService.speak(message)
    }
    
    fun announceHazard(hazardType: String) {
        val message = "Warning: $hazardType detected ahead. Proceed with caution."
        ttsService.speak(message)
    }
}
```

## State visualization

### Composable example

```kotlin
@Composable
fun TextToSpeechIndicator(
    service: TextToSpeechServiceInterface
) {
    val uiState by service.uiState.collectAsState()
    
    Column(
        modifier = Modifier.padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        // Synthesis indicator
        if (uiState.isSpeaking) {
            CircularProgressIndicator()
            Spacer(modifier = Modifier.height(8.dp))
            Text("Speaking...")
        }
        
        // On-going text
        uiState.spokenText?.let { text ->
            Text(
                text = text,
                style = MaterialTheme.typography.bodyLarge,
                textAlign = TextAlign.Center
            )
        }
        
        // RMS visualization (simulated)
        if (uiState.isSpeaking && uiState.rms > 0f) {
            SoundWaveVisualization(level = uiState.rms)
        }
        
        // Error
        uiState.errorMessage?.let { error ->
            Text(
                text = error,
                color = MaterialTheme.colorScheme.error,
                style = MaterialTheme.typography.bodyMedium
            )
        }
    }
}

@Composable
fun SoundWaveVisualization(level: Float) {
    // Simplified visualization of sound waves
    val animatedLevel by animateFloatAsState(
        targetValue = level,
        animationSpec = tween(durationMillis = 100)
    )
    
    Box(
        modifier = Modifier
            .fillMaxWidth()
            .height(60.dp)
    ) {
        Canvas(modifier = Modifier.matchParentSize()) {
            val centerY = size.height / 2
            val amplitude = animatedLevel * 2
            
            // Draw wavy bars
            for (i in 0 until 20) {
                val x = (size.width / 20) * i
                val height = amplitude * (sin(i * 0.5f) + 1)
                
                drawLine(
                    color = Color.Green,
                    start = Offset(x, centerY - height),
                    end = Offset(x, centerY + height),
                    strokeWidth = 4f
                )
            }
        }
    }
}
```

## Usage scenarios

### Scenario 1 : Simple synthesis after initialization

```
T=0s    Service created
        ├─→ TextToSpeech(context, this)
        └─→ Asynchronous initialization ...

T=0.5s  onInit(SUCCESS)
        ├─→ isInitialized = true
        ├─→ language = Locale.getDefault()
        └─→ listener configured

T=2s    speak("Emergency alert") called
        ├─→ spokenText = "Emergency alert"
        ├─→ utteranceId = "1234567890"
        └─→ engine.speak(QUEUE_FLUSH)

T=2.1s  onStart("1234567890")
        ├─→ isSpeaking = true
        ├─→ rms = 20.0
        └─→ UI displays indicator

T=4s    onDone("1234567890")
        ├─→ isSpeaking = false
        ├─→ rms = 0.0
        └─→ spokenText = null

[Synthesis completed]
```

### Scenario 2 : Synthesis with `pendingText`

```
T=0s    Service created
        └─→ TextToSpeech(context, this)

T=0.1s  speak("Help needed") called IMMEDIATELY
        ├─→ isInitialized = false
        ├─→ pendingText = "Help needed"
        ├─→ textToSpeech = TextToSpeech(context, this)
        └─→ return (no synthesis)

T=0.5s  onInit(SUCCESS)
        ├─→ isInitialized = true
        ├─→ Configure language and listener
        ├─→ pendingText = "Help needed"
        └─→ speak("Help needed")
            ├─→ Synthesis completed
            └─→ pendingText = null

T=0.6s  onStart()
        └─→ isSpeaking = true

T=2s    onDone()
        └─→ isSpeaking = false
```

### Scenario 3 : Synthesis error

```
T=0s    [Normal initialization]

T=2s    speak("Test message")
        └─→ engine.speak() returns ERROR

T=2s    Error handling
        ├─→ errorMessage = "Speech synthesis error"
        ├─→ rms = 0.0
        ├─→ errorHandler.addError(TEXT_TO_SPEECH_ERROR)
        └─→ UI displays error

[Synthesis failed]
```

### Scenario 4 : Synthesis interruption

```
T=0s    speak("This is a long message that will be interrupted")
        └─→ onStart()

T=1s    [On-going synthesis, isSpeaking = true]

T=1.5s  speak("Emergency alert") called
        ├─→ Mode QUEUE_FLUSH
        ├─→ Previous synthesis interrupted
        └─→ New synthesis begins

T=1.6s  onStart("new_utteranceId")
        └─→ spokenText = "Emergency alert"

T=3s    onDone("new_utteranceId")
        └─→ Alert synthesis completed
```

### Scenario 5 : Initialization failed

```
T=0s    Service created
        └─→ TextToSpeech(context, this)

T=0.5s  onInit(ERROR)
        ├─→ isInitialized = false
        ├─→ errorMessage = "TTS initialization failed"
        └─→ errorHandler.addError(TEXT_TO_SPEECH_ERROR)

T=1s    speak("Test") called
        ├─→ pendingText = "Test"
        ├─→ textToSpeech = TextToSpeech(context, this)
        └─→ Reset attempt

T=1.5s  onInit(SUCCESS) -  Reset successful
        └─→ `pendingText` synthesis
```

## Error handling

### TTS Error types

```kotlin
// Codes d'erreur TextToSpeech
TextToSpeech.ERROR = -1                      // Generic error
TextToSpeech.ERROR_SYNTHESIS = -3            // Synthesis error
TextToSpeech.ERROR_SERVICE = -4              // TTS service unavailable
TextToSpeech.ERROR_OUTPUT = -5               // Audio output error
TextToSpeech.ERROR_NETWORK = -6              // Network error
TextToSpeech.ERROR_NETWORK_TIMEOUT = -7      // Network timeout
TextToSpeech.ERROR_INVALID_REQUEST = -8      // Invalid request
TextToSpeech.ERROR_NOT_INSTALLED_YET = -9    // TTS not installed
```

### Errors processing

```kotlin
override fun onError(utteranceId: String?, errorCode: Int) {
    val errorMessage = when (errorCode) {
        TextToSpeech.ERROR_SYNTHESIS -> "Speech synthesis failed"
        TextToSpeech.ERROR_SERVICE -> "TTS service unavailable"
        TextToSpeech.ERROR_OUTPUT -> "Audio output error"
        TextToSpeech.ERROR_NETWORK -> "Network error"
        TextToSpeech.ERROR_NETWORK_TIMEOUT -> "Network timeout"
        TextToSpeech.ERROR_INVALID_REQUEST -> "Invalid request"
        TextToSpeech.ERROR_NOT_INSTALLED_YET -> "TTS engine not installed"
        else -> "Unknown TTS error: $errorCode"
    }
    
    Log.e(TAG, "TTS Error: $errorMessage")
    
    _uiState.value = _uiState.value.copy(
        rms = 0f,
        errorMessage = errorMessage,
        isSpeaking = false
    )
    
    errorHandler.addErrorToScreen(
        ErrorType.TEXT_TO_SPEECH_ERROR,
        Screen.Communication
    )
    
    // Stop and clean-up
    destroy()
}
```

### Fallback on error

```kotlin
class DangerModeOrchestrator {
    private fun announceWithFallback(message: String) {
        try {
            ttsService.speak(message)
            
            // Check for errors after a short delay
            viewModelScope.launch {
                delay(500)
                if (ttsService.uiState.value.errorMessage != null) {
                    // Fallback : display visual notification
                    showVisualNotification(message)
                }
            }
        } catch (e: Exception) {
            // Immediate fallback
            showVisualNotification(message)
        }
    }
}
```

## Advanced configuration

### 1. Synthesis parameters

```kotlin
class TextToSpeechService {
    fun configure(
        pitch: Float = 1.0f,
        speechRate: Float = 1.0f
    ) {
        if (isInitialized) {
            textToSpeech.setPitch(pitch)
            textToSpeech.setSpeechRate(speechRate)
        }
    }
}
```

**Values** :
- `pitch` : 0.5 to 2.0 (1.0 = normal)
- `speechRate` : 0.5 to 2.0 (1.0 = normal)

### 2. Multiple languages

```kotlin
fun setLanguage(locale: Locale): Boolean {
    val result = textToSpeech.setLanguage(locale)
    return when (result) {
        TextToSpeech.LANG_AVAILABLE,
        TextToSpeech.LANG_COUNTRY_AVAILABLE,
        TextToSpeech.LANG_COUNTRY_VAR_AVAILABLE -> true
        TextToSpeech.LANG_MISSING_DATA,
        TextToSpeech.LANG_NOT_SUPPORTED -> {
            Log.w(TAG, "Language not supported: $locale")
            false
        }
        else -> false
    }
}
```

### 3. Synthesis with callback

```kotlin
fun speakWithCallback(
    text: String,
    onStart: () -> Unit,
    onComplete: () -> Unit,
    onError: (String) -> Unit
) {
    val listener = object : UtteranceProgressListener() {
        override fun onStart(utteranceId: String?) {
            onStart()
        }
        
        override fun onDone(utteranceId: String?) {
            onComplete()
        }
        
        override fun onError(utteranceId: String?, errorCode: Int) {
            onError("Error code: $errorCode")
        }
    }
    
    textToSpeech.setOnUtteranceProgressListener(listener)
    speak(text)
}
```

## Resources clean-up

### In Activity/Fragment

```kotlin
class CommunicationActivity : ComponentActivity() {
    private val ttsService by lazy {
        StateManagerService.textToSpeechService
    }
    
    override fun onPause() {
        super.onPause()
        // Stop synthesis when pausing
        ttsService.destroy()
    }
    
    override fun onDestroy() {
        super.onDestroy()
        // Complete shutdown when destroyed
        (ttsService as? TextToSpeechService)?.shutdown()
    }
}
```

### In Composable

```kotlin
@Composable
fun VoiceAlertScreen() {
    val ttsService = remember {
        StateManagerService.textToSpeechService
    }
    
    DisposableEffect(Unit) {
        onDispose {
            ttsService.destroy()
        }
    }
    
    // ... rest of composable
}
```
### In ViewModel

```kotlin
class EmergencyViewModel(
    private val ttsService: TextToSpeechServiceInterface
) : ViewModel() {
    
    fun announceEmergency(message: String) {
        ttsService.speak(message)
    }
    
    override fun onCleared() {
        super.onCleared()
        ttsService.destroy()
    }
}
```

## Tests

### Unit tests

```kotlin
@Test
fun `speak sets spoken text in state`() {
    // Given
    val context = ApplicationProvider.getApplicationContext<Context>()
    val service = TextToSpeechService(context, ErrorHandler())
    
    // Simulate successful initialization
    service.onInit(TextToSpeech.SUCCESS)
    
    // When
    service.speak("Test message")
    
    // Then
    assertEquals("Test message", service.uiState.value.spokenText)
}

@Test
fun `pending text is spoken after initialization`() {
    // Given
    val context = ApplicationProvider.getApplicationContext<Context>()
    val service = TextToSpeechService(context, ErrorHandler())
    
    // When - speak before initialization
    service.speak("Pending message")
    
    // Then - check pendingText is saved
    // (nécessite reflection ou méthode de test)
    
    // When - initialization
    service.onInit(TextToSpeech.SUCCESS)
    
    // Then - message should be synthesized
    assertEquals("Pending message", service.uiState.value.spokenText)
}

@Test
fun `onError sets error message and stops speaking`() {
    // Given
    val context = ApplicationProvider.getApplicationContext<Context>()
    val errorHandler = mock<ErrorHandler>()
    val service = TextToSpeechService(context, errorHandler)
    
    // When
    service.utteranceListener.onError("utterance1", TextToSpeech.ERROR_SYNTHESIS)
    
    // Then
    assertNotNull(service.uiState.value.errorMessage)
    assertFalse(service.uiState.value.isSpeaking)
    verify(errorHandler).addErrorToScreen(
        ErrorType.TEXT_TO_SPEECH_ERROR,
        Screen.Communication
    )
}
```

### Integration tests

```kotlin
@Test
fun `full TTS flow with mock engine`() = runTest {
    // Given
    val context = ApplicationProvider.getApplicationContext<Context>()
    val service = TextToSpeechService(context, ErrorHandler())
    
    // Simulate initialization
    service.onInit(TextToSpeech.SUCCESS)
    
    // When - synthesis
    service.speak("Test message")
    
    // Simulate callbacks
    service.utteranceListener.onStart("utterance1")
    assertTrue(service.uiState.value.isSpeaking)
    
    advanceTimeBy(2000) // Simulate synthesis duration
    
    service.utteranceListener.onDone("utterance1")
    assertFalse(service.uiState.value.isSpeaking)
}
```

### Tests with MockTextToSpeechService

```kotlin
@Test
fun `orchestrator announces emergency via TTS`() = runTest {
    // Given
    val mockTts = MockTextToSpeechService()
    val orchestrator = DangerModeOrchestrator(
        ttsService = mockTts
    )
    
    // When
    orchestrator.triggerEmergencyProtocol(preferences)
    
    // Then
    val state = mockTts.uiState.value
    assertTrue(state.isSpeaking)
    assertNotNull(state.spokenText)
    assertTrue(state.spokenText!!.contains("Emergency"))
}
```

## Best practices

### 1. Always check before initialization

```kotlin
// ❌ BAD
fun speak(text: String) {
    textToSpeech.speak(text, TextToSpeech.QUEUE_FLUSH, null, "id")
}

// ✅ GOOD
fun speak(text: String) {
    if (!isInitialized) {
        pendingText = text
        textToSpeech = TextToSpeech(context, this)
        return
    }
    textToSpeech.speak(text, TextToSpeech.QUEUE_FLUSH, null, "id")
}
```

### 2. Clean-up resources

```kotlin
// ❌ BAD
class MyActivity : Activity() {
    private val tts = TextToSpeechService(this, ErrorHandler())
    // Service never clean-up - memory leak !
}

// ✅ GOOD
class MyActivity : Activity() {
    private val tts = TextToSpeechService(this, ErrorHandler())
    
    override fun onDestroy() {
        super.onDestroy()
        tts.shutdown()
    }
}
```

### 3. Use `QUEUE_FLUSH` for the alerts

```kotlin
// ✅ GOOD - Emergency alerts
fun announceEmergency(message: String) {
    // QUEUE_FLUSH : interrompt immédiatement
    textToSpeech.speak(message, TextToSpeech.QUEUE_FLUSH, null, id)
}

// ✅ GOOD - Sequential informations
fun announceDirections(steps: List<String>) {
    steps.forEachIndexed { index, step ->
        val mode = if (index == 0) {
            TextToSpeech.QUEUE_FLUSH
        } else {
            TextToSpeech.QUEUE_ADD
        }
        textToSpeech.speak(step, mode, null, "step_$index")
    }
}
```

### 4. Observe the state for the UI

```kotlin
// ✅ GOOD
@Composable
fun SpeechIndicator() {
    val ttsState by ttsService.uiState.collectAsState()
    
    if (ttsState.isSpeaking) {
        AnimatedSpeakerIcon()
    }
}
```

### 5. Manage languages gracefully

```kotlin
// ✅ GOOD
fun speakInUserLanguage(text: String) {
    val userLocale = Locale.getDefault()
    val isSupported = ttsService.setLanguage(userLocale)
    
    if (!isSupported) {
        Log.w(TAG, "Language $userLocale not supported, falling back to English")
        ttsService.setLanguage(Locale.ENGLISH)
    }
    
    ttsService.speak(text)
}
```

## Complete sequence diagram

```
User    UI/Comp   TTS        Android      Utterance
        osable   Service    TTS Engine    Listener
 │         │        │           │            │
 │ Action  │        │           │            │
 │ urgence │        │           │            │
 ├────────>│        │           │            │
 │         │        │           │            │
 │         │ speak  │           │            │
 │         │("alert")           │            │
 │         ├───────>│           │            │
 │         │        │           │            │
 │         │     isInit?        │            │
 │         │        │           │            │
 │         │     if not:        │            │
 │         │     pending        │            │
 │         │        │           │            │
 │         │     if yes:        │            │
 │         │        │ speak     │            │
 │         │        ├──────────>│            │
 │         │        │           │            │
 │         │        │      onStart           │
 │         │        │<──────────┼───────────>│
 │         │        │           │            │
 │         │     isSpeaking     │            │
 │         │     = true         │            │
 │         │        │           │            │
 │         │◄───────┤           │            │
 │         │  state │           │            │
 │         │        │           │            │
 │  Hears  │        │           │            │
 │ "alert" │        │           │            │
 │<────────────────────────────────          │
 │         │        │           │            │
 │         │        │      [Synthesis]       │
 │         │        │           │            │
 │         │        │       onDone           │
 │         │        │<──────────┼───────────>│
 │         │        │           │            │
 │         │     isSpeaking     │            │
 │         │     = false        │            │
 │         │        │           │            │
 │         │◄───────┤           │            │
 │         │  state │           │            │
```

## Comparison Speech-to-Text vs Text-to-Speech

| Aspect | Speech-to-Text | Text-to-Speech |
|--------|----------------|----------------|
| **Direction** | Speech → Text | Text → Speech |
| **Async** | Suspend coroutine | Callbacks listeners |
| **RMS** | Reak (microphone) | Simulated (constante) |
| **Retry** | Automatic on error | No retry |
| **Queue** | N/A | QUEUE_FLUSH / QUEUE_ADD |
| **Confirmation** | Parses "yes"/"no" | N/A |
| **Pending** | N/A | pendingText if not init |
| **Mock** | Returns true immediately | Sets isSpeaking=true |
| **Utilisation** | Voice confirmation | Alerts, feedback |

## Summary

Warnastrophy's `TextToSpeechService` is a robust component that:

1. **Handles asynchronous initialization** of the Android TTS engine
2. **Queues** texts before initialization
3. **Provides real-time status** via StateFlow
4. **Supports interruptions** with QUEUE_FLUSH
5. **Handles errors** robustly
6. **Cleans up resources** properly
7. **Supports testing** via interface and mock

The service is used to:
- Announce detected emergencies
- Give voice instructions
- Provide feedback on actions
- Communicate with the user hands-free

Unlike Speech-to-Text, which uses suspended coroutines, TTS uses an asynchronous callback model based on Android SDK listeners.

## Resources

- [Android TextToSpeech](https://developer.android.com/reference/android/speech/tts/TextToSpeech)
- [UtteranceProgressListener](https://developer.android.com/reference/android/speech/tts/UtteranceProgressListener)
- [SSML (Speech Synthesis Markup Language)](https://www.w3.org/TR/speech-synthesis/)
- [Locale Support](https://developer.android.com/reference/java/util/Locale)
- [Audio Focus Management](https://developer.android.com/guide/topics/media-apps/audio-focus)