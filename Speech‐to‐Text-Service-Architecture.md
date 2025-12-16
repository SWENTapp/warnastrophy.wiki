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

