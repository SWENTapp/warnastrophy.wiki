This document explains the architecture of the Warnastrophy application's hybrid repositories, 

which enable seamless synchronization between local and remote storage.

## Overview

Hybrid repositories combine two data sources:
- **Local**: Persistent storage on the device (DataStore/Room)
- **Remote**: Cloud storage (Firebase Firestore)

This architecture offers several advantages:
- **Offline mode**: The application works even without an internet connection
- **Automatic synchronization**: Data is synchronized as soon as possible
- **Performance**: Fast reading from the local cache
- **Resilience**: Automatic failover in case of server unavailability

## Global architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        ViewModel                            │
│                  (Business logic)                           │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  Hybrid Repository                          │
│  ┌────────────────────────────────────────────────────┐     │
│  │  • local ↔ remote synchronization                  │     │
│  │  • Remote availability status management           │     │
│  │  • Fallback strategy                               │     │
│  └────────────────────────────────────────────────────┘     │
└──────────────┬────────────────────────┬─────────────────────┘
               │                        │
               ▼                        ▼
    ┌──────────────────┐    ┌──────────────────┐
    │ Local Repository │    │ Remote Repository│
    │   (Room/         │    │   (Firestore)    │
    │    DataStore)    │    │                  │
    └──────────────────┘    └──────────────────┘
```

## Implemented hybrid repositories

The application uses three hybrid repositories:

### 1. `HybridContactRepository`
Manages the user's emergency contacts.

### 2. `HybridHealthCardRepository`
Manages the user's health card.

### 3. `HybridUserPreferencesRepository`
Manages user preferences (dark mode, alerts, etc.).

## Initialization based on authentication

```kotlin
private fun initializeRepositories(isAuthenticated: Boolean) {
    if (isAuthenticated) {
        // Hybrid mode : synchronization with Firebase
        HealthCardRepositoryProvider.useHybridEncrypted(applicationContext, db, auth)
        ContactRepositoryProvider.initHybrid(applicationContext, db)
        UserPreferencesRepositoryProvider.initHybrid(applicationContext.userPrefsDataStore, db)
    } else {
        // Local mode only : no synchronization
        HealthCardRepositoryProvider.init(applicationContext)
        ContactRepositoryProvider.initLocal(applicationContext)
        UserPreferencesRepositoryProvider.initLocal(applicationContext.userPrefsDataStore)
    }
}
```

**Logic**:
- **User connected** → Hybrid repositories enabled
- **User non-connected** → Local repositories only

## Synchronization mechanism

###  Reading strategy

The hybrid repositories follow a **Remote-First with Local Fallback** strategy:

```
┌──────────────┐
│ Read Request │
└──────┬───────┘
       │
       ▼
┌─────────────────┐
│ Try Remote Read │
└──────┬──────────┘
       │
       ├─── Success ──────┐
       │                  ▼
       │          ┌──────────────┐
       │          │ Sync to Local│
       │          └──────┬───────┘
       │                 │
       │                 ▼
       │          ┌──────────────┐
       │          │Return Remote │
       │          │    Data      │
       │          └──────────────┘
       │
       └─── Failure ─────┐
                         ▼
                 ┌──────────────┐
                 │ Read from    │
                 │   Local      │
                 └──────┬───────┘
                        │
                        ▼
                 ┌──────────────┐
                 │Return Local  │
                 │    Data      │
                 └──────────────┘
```

### Writing strategy

The hybrid repositories follow a **Local-First with Remote Sync** strategy:

```
┌───────────────┐
│ Write Request │
└───────┬───────┘
        │
        ▼
┌────────────────┐
│ Write to Local │
└───────┬────────┘
        │
        ├─── Success ──────┐
        │                  ▼
        │         ┌─────────────────┐
        │         │ Is Remote       │
        │         │ Available?      │
        │         └────┬────────────┘
        │              │
        │              ├─── Yes ──────┐
        │              │               ▼
        │              │      ┌─────────────────┐
        │              │      │ Write to Remote │
        │              │      └────┬────────────┘
        │              │           │
        │              │           ├─── Success ─→ Return Success
        │              │           │
        │              │           └─── Failure ──┐
        │              │                           ▼
        │              │                  ┌────────────────┐
        │              │                  │ Mark Remote as │
        │              │                  │  Unavailable   │
        │              │                  └────────────────┘
        │              │
        │              └─── No ─────→ Return Local Success
        │
        └─── Failure ──→ Return Failure
```

## Detailed implementation

### 1. `HybridContactRepository`

#### Characteristics
- Manages emergency contacts with ID, last name, first name, number, email
- Supports complete CRUD operations
- Two-way synchronization

#### Reading flow

```kotlin
override suspend fun getAllContacts(userId: String): Result<List<Contact>> {
    try {
        // 1. Remote read attempt
        val remoteResult = remote.getAllContacts(userId)
        if (remoteResult.isSuccess) {
            val remoteContacts = remoteResult.getOrThrow()
            
            // 2. Synchronization to local
            syncRemoteToLocal(userId, remoteContacts)
            
            // 3. Mark remote as available
            syncMutex.withLock { isRemoteAvailable = true }
            
            return Result.success(remoteContacts)
        }
    } catch (e: Exception) {
        // 4. If unsuccessful, mark remote as unavailable
        syncMutex.withLock { isRemoteAvailable = false }
        Log.e(TAG, "Remote getAllContacts failed: ${e.localizedMessage}")
    }
    
    // 5. Fallback to local
    return local.getAllContacts(userId)
}
```

#### Writing flow

```kotlin
override suspend fun addContact(userId: String, contact: Contact): Result<Unit> {
    return updateBothRepositories(
        localOperation = { local.addContact(userId, contact) },
        remoteOperation = { remote.addContact(userId, contact) }
    )
}

private suspend fun updateBothRepositories(
    localOperation: suspend () -> Result<Unit>,
    remoteOperation: suspend () -> Result<Unit>
): Result<Unit> {
    // 1. Local writing first
    val localResult = localOperation()
    if (localResult.isFailure) {
        return localResult
    }
    
    // 2. Check if remote is available
    val shouldUpdateRemote = syncMutex.withLock { isRemoteAvailable }
    if (!shouldUpdateRemote) return localResult
    
    // 3. Attempt remote writing
    val remoteResult = remoteOperation()
    if (remoteResult.isFailure) {
        syncMutex.withLock { isRemoteAvailable = false }
        Log.e(TAG, "Remote update failed, marking remote as unavailable")
        return remoteResult
    }
    
    return localResult
}
```

#### Incremental synchronization

```kotlin
private suspend fun syncRemoteToLocal(userId: String, remoteContacts: List<Contact>) {
    try {
        // 1. Retrieve existing local contacts
        val localContacts = local.getAllContacts(userId).getOrNull().orEmpty()
        val localIds = localContacts.map { it.id }.toSet()
        
        // 2. Add only new contacts
        for (contact in remoteContacts) {
            if (contact.id !in localIds) {
                local.addContact(userId, contact)
            }
        }
    } catch (e: Exception) {
        Log.e(TAG, "Sync to local failed: ${e.localizedMessage}")
    }
}
```