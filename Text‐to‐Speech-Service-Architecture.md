This page describes the architecture of Warnastrophy's vocal synthesis service (Text-to-speech), used for vocal communication and the audio alerts in danger mode.

## Overview

The `TextToSpeechService` is a vocal synthesis service that : 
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

