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
              │  Appelle speak()    │
              │  Observe uiState    │
              └─────────────────────┘
```

