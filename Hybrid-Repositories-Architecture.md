This document explains the architecture of the Warnastrophy application's hybrid repositories, 

which enable seamless synchronization between local and remote storage.

## Overview

Hybrid repositories combine two data sources:
- **Local**: Persistent storage on the device (DataStore)
- **Remote**: Cloud storage (Firebase Firestore)

This architecture offers several advantages:
- **Offline mode**: The application works even without an internet connection
- **Automatic synchronization**: Data is synchronized as soon as possible
- **Performance**: Fast reading from the local cache
- **Resilience**: Automatic failover in case of server unavailability
