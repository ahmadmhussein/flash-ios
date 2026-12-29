# ⚡️ Flash Chat – iOS Messaging App

A messaging app for iOS, similar to WhatsApp, built with Swift, UIKit and Firebase. I built this app while following an iOS development course, to practice table views, custom cells and a cloud backend.

> 🚧 **Work in progress:** sending messages to Firestore works; loading and listening for messages in real time is the next step.

## ✨ Features
- User registration and login with Firebase Authentication
- Sending messages that are saved to Cloud Firestore (sender + message body)
- Chat screen built with `UITableView` and a custom message cell (`.xib`)
- Animated typing effect on the welcome screen (CLTypingLabel)
- Log out from the chat screen

## 🛠 Tech Stack
- **Language:** Swift
- **UI:** UIKit, Storyboards, Auto Layout, custom `UITableViewCell` (.xib)
- **Navigation:** UINavigationController and segues
- **Backend:** Firebase Authentication, Cloud Firestore
- **Dependencies:** CocoaPods (CLTypingLabel), Swift Package Manager (Firebase)

## 📚 What I Practiced
- `UITableView` data sources and delegates
- Creating custom views with `.xib` files
- Writing data to Firestore
- Organizing constants in a `Constants` file with static properties
- Navigation with a navigation controller and segues

## 📁 Project Structure
```
Flash Chat iOS13/
├── Controllers/   # Welcome, Login, Register, Chat
├── Views/         # Main.storyboard, MessageCell (.swift + .xib)
├── Constants.swift
└── message.swift  # Message model
```

## 🚀 Getting Started
1. Clone the repository:
   ```bash
   git clone https://github.com/ahmadmhussein/flash-ios.git
   ```
2. Run `pod install`, then open `Flash Chat iOS13.xcworkspace` in Xcode.
3. Add your own `GoogleService-Info.plist` from the Firebase console.
4. Build and run on the Simulator.

## 👨‍💻 Author
Ahmad Hussein – [LinkedIn](https://www.linkedin.com/in/ahmad-hussein-ios) · [GitHub](https://github.com/ahmadmhussein)
