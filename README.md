<p align="center"><img src="https://dasa7d6hxd0bp.cloudfront.net/images/mirrorfly.webp" alt="MirrorFly" width="260"></p>

# MirrorFly iOS Chat SDK

Add enterprise-grade messaging to your iOS app with this step-by-step implementation guide. This readme
covers requirements, installation, project setup, registration and the messaging features.

## Requirements

- iOS 15.0 or later
- Xcode 26.2 or later

The SDK is a binary Swift package. It contains the chat engine and its API; your app builds the user
interface.

## Things To Be Noted Before You Get Started

### SDK License Key

To integrate the MirrorFly Chat SDK into your app, you need an SDK License Key. The MirrorFly server uses
this key to authenticate the SDK in your application.

To get the License Key:

1. Register [here](https://www.mirrorfly.com/contact-sales.php) to get a MirrorFly User account.
2. [Login](https://console.mirrorfly.com/) to your account.
3. Get the License key from the application **Info** section.

<p align="center"><img src="https://www.mirrorfly.com/docs/assets/images/license-key-a1173e922ebff14b6ae1a2428f822eec.png" alt="License key" width="520"></p>

## Integrate the Chat SDK

**Step 1: Add the MirrorFlySDK package**

1. Open your project in Xcode and choose **File > Add Package Dependencies**.
2. Paste this URL in the search field:

```text
https://github.com/MirrorFly/MirrorFlyChatSDK
```

3. Set **Dependency Rule** to **Exact Version** and enter `1.0.1`.
4. Click **Add Package**.
5. Select the **MirrorFlySDK** product, choose your app target and click **Add Package**.

Using `Package.swift`:

```swift
dependencies: [
    .package(url: "https://github.com/MirrorFly/MirrorFlyChatSDK", exact: "1.0.1"),
]
```

The package also adds the matching MirrorFlyCallKit (`2.0.3`) and Realm. Do not add another copy of Realm
to the same app (through Swift Package Manager or CocoaPods).

**Step 2: Project setup**

Signing & Capabilities:

- **Push Notifications**
- **Background Modes:** Remote notifications
- **App Groups** (shared with your notification and share extensions)

`Info.plist`, for the media your app lets users send:

| Key | Purpose |
|---|---|
| `NSCameraUsageDescription` | Take photos and videos |
| `NSMicrophoneUsageDescription` | Record audio messages |
| `NSPhotoLibraryUsageDescription` | Attach photos and videos |

## Configure the SDK server & Data

Copy the license key from the Overview section in the Console dashboard.

```swift
let LICENSE_KEY = "xxxxxxxxxxxxxxxxxxxxxx"
let APP_GROUP_ID = "group.com.example.app"
```

## Initialize ChatSDK

Call this inside `didFinishLaunchingWithOptions` of your `AppDelegate`.

```swift
import MirrorFlySDK

func initializeChat() {
    ChatManager.setAppGroupContainerId(id: APP_GROUP_ID)
    ChatManager.initializeSDK(licenseKey: LICENSE_KEY) { isSuccess, flyError, flyData in
        // handle initialization result
    }
}
```

## Registration

Register the user once, and again only after a logout.

```swift
import MirrorFlySDK

func register(userIdentifier: String, deviceToken: String) {
    do {
        try ChatManager.registerApiService(for: userIdentifier, deviceToken: deviceToken) { isSuccess, _, flyData in
            if isSuccess {
                let userJid = flyData["userJid"] as? String
                print(userJid ?? "")
            }
        }
    } catch {
        // handle the failure
    }
}
```

After registration, save your own contact details. They are needed when you send group messages.

```swift
import MirrorFlySDK

func saveOwnProfile(userJid: String, name: String) {
    _ = ContactManager.shared.saveTempContact(userId: userJid, name: name)
}
```

## Connect to the Chat Server

After registration the SDK connects to the chat server automatically, and connects or disconnects as the
app state changes.

## Observe Connection Events

```swift
import MirrorFlySDK

final class ConnectionObserver: NSObject, ConnectionEventDelegate {
    func onConnected() { /* open the conversation screen */ }
    func onDisconnected() { }
    func onConnectionFailed(error: FlyError) { }
    func onReconnecting() { }
}

let connectionObserver = ConnectionObserver()

func observeConnection() {
    ChatManager.shared.connectionDelegate = connectionObserver
}
```

## Preparing user JID

```swift
import MirrorFlySDK

func jid(for userName: String) -> String? {
    try? FlyUtils.getJid(from: userName)
}
```

## Send a One-to-One Message

```swift
import MirrorFlySDK

func send(text: String, to chatJid: String) {
    _ = ChatMessageService.shared.sendTextMessage(to: chatJid, text: text) { isSaved, message in
        if isSaved {
            // update the UI with `message`
        }
    }
}
```

The same method sends to a group: pass the group JID.

## Receive a Message

Set the delegate and implement `MessageEventsDelegate`.

```swift
import MirrorFlySDK

final class MessageObserver: NSObject, MessageEventsDelegate {
    func onMessageReceived(message: ChatMessage, chatJid: String) {
        // message.messageTextContent is the text received from chatJid
    }
    func onMessageStatusUpdated(messageId: String, chatJid: String, status: MessageStatus) { }
    func onMediaStatusUpdated(message: ChatMessage) { }
    func onMediaStatusFailed(error: String, messageId: String, errorCode: Int) { }
    func onMediaProgressChanged(message: ChatMessage, progressPercentage: Float) { }
    func onMessagesClearedOrDeleted(messageIds: [String]) { }
    func onMessagesDeletedforEveryone(messageIds: [String]) { }
    func showOrUpdateOrCancelNotification() { }
    func onMessagesCleared(toJid: String, deleteType: String?) { }
    func setOrUpdateFavourite(messageId: String, favourite: Bool, removeAllFavourite: Bool) { }
    func onMessageTranslated(message: ChatMessage, jid: String) { }
    func clearAllConversationForSyncedDevice() { }
    func onMessageEdited(message: ChatMessage) { }
    func onChatCleared(toJid: String, chatClearType: ChatClearType) { }
    func onMessageDeleted(toJid: String, messageIds: [String], messageDeleteType: MessageDeleteType) { }
    func onAllChatsCleared() { }
}

let messageObserver = MessageObserver()

func observeMessages() {
    ChatManager.shared.messageEventsDelegate = messageObserver
}
```

## Recent Chats

```swift
import MirrorFlySDK

func recentChats() -> [RecentChat] {
    ChatManager.getRecentChatList()
}
```

## Create a Group

```swift
import MirrorFlySDK

func createGroup(name: String, memberJids: [String]) {
    do {
        try GroupManager.shared.createGroup(groupName: name, participantJidList: memberJids,
                                            groupImageFileUrl: "") { isSuccess, _, _ in
            if isSuccess {
                // open the new group
            }
        }
    } catch {
        // handle the failure
    }
}
```

## Logout

```swift
import MirrorFlySDK

func logout() {
    ChatManager.logoutApi { isSuccess, _, _ in
        if isSuccess {
            // show the login screen
        }
    }
}
```
