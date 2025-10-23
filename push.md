```mermaid
sequenceDiagram
participant Provider as "Push Provider (FCM/APNs/HCM)"
participant OS as "OS Notification Service"
participant App as "App (Push Handler)"
participant DB as "Local Database"
participant UI as "Chat Screen"

Provider->>OS: Deliver push (payload)
OS->>App: onPushReceived(payload)
App->>App: Parse payload (type, chatId, messageId)
App->>DB: Save message data (if included)
App->>App: Check app state (foreground / background)

alt App in background
App->>OS: Show system notification
else App in foreground
App->>UI: Show in-app banner
end

OS->>App: onNotificationTapped(payload)
App->>DB: Mark message as "read" / "opened"
App->>UI: Navigate to chat screen (chatId)
UI->>DB: Load chat messages
UI-->>User: Display chat with highlighted message


```


```mermaid
sequenceDiagram
    autonumber
    participant Provider as Push Provider (FCM/HCM/APNs)
    participant OS as OS Notification Service
    participant RN as React Native App
    participant Firebase as FirebaseMessagingService
    participant DB as Local Database
    participant UI as UI Layer (InAppNotification / ChatScreen)

    %% Foreground case
    rect rgb(40, 40, 40)
    Note over RN: 📱 App in FOREGROUND
    Provider->>OS: Deliver push payload
    OS->>RN: onNotificationReceivedForeground
    RN->>RN: processNotification()
    RN->>RN: handleInAppNotification()
    RN->>UI: open InAppNotification.tsx
    UI->>UI: run openNotification()
    end
    
    Note over Provider,UI: ⬇️ NEXT SCENARIO ⬇️

%% Background case
    rect rgb(40, 40, 40)
Note over RN: 📲 App in BACKGROUND
    Provider->>Firebase: Deliver push payload
    Firebase->>RN: onNotificationReceivedBackground
    RN->>RN: processNotification()
    RN->>DB: Save message data (message, channels, users, etc.)
    OS->>RN: onNotificationOpened (user taps notification)
    RN->>UI: openNotification() → navigate to chat
    end

    Note over Provider,UI: ⬇️ NEXT SCENARIO ⬇️


%% Quit case
    rect rgb(40, 40, 40)
    Note over RN: 🚀 App in QUIT / NOT RUNNING
    Provider->>OS: Show notification
    OS->>User: User taps notification
    OS->>RN: Launch App Activity
    RN->>RN: registerAppLaunchedListener()
    RN->>RN: await launchUI() & checkEntrypoint()
    RN->>RN: Notifications.getInitialNotification()
    RN-->>RN: Returns Notification if launched via push
    RN->>RN: onNotificationReceivedBackground → processNotification()
    RN->>RN: backgroundNotification()
    RN->>DB: Write message & related data
    RN->>UI: Navigate to chat screen (openNotification)
    end

```
