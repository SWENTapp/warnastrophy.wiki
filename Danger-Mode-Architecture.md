This page describes the complete architecture of Warnastrophy's Danger Mode, a core feature that automatically detects emergency situations and triggers appropriate safety actions.

## Overview

Danger Mode is an automated safety system that:
- Detects hazardous areas (hazards)
- Monitors the user's physical activity via sensors
- Automatically alerts emergency contacts
- Triggers emergency calls and text messages
- Allows for optional voice confirmation

## Global architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                    DangerModeOrchestrator                       │
│              (Central coordination)                             │
└──────┬────────────┬────────────┬────────────┬────────────┬──────┘
       │            │            │            │            │
       ▼            ▼            ▼            ▼            ▼
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ Danger   │ │Movement  │ │  User    │ │   GPS    │ │ Contacts │
│  Mode    │ │ Service  │ │  Prefs   │ │ Service  │ │   Repo   │
│ Service  │ │          │ │          │ │          │ │          │
└──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘
       │            │            │            │            │
       ▼            ▼            ▼            ▼            ▼
┌──────────────────────────────────────────────────────────────────┐
│                     Emergency Actions                            │
│                   (SMS + Calls)                                  │
└──────────────────────────────────────────────────────────────────┘
```

## Main components

### 1. `DangerModeService`

