# 🛍️ medi — Flutter Firebase Inventory Management System

[![Flutter Version](https://img.shields.io/badge/Flutter-v3.7.0+-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart Version](https://img.shields.io/badge/Dart-v3.0+-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![Firebase Support](https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com)
[![Platform Support](https://img.shields.io/badge/Platform-Android%20%7C%20iOS%20%7C%20Web-455A64?style=for-the-badge)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

An elegant, real-time inventory and product management application crafted with **Flutter** and powered by **Firebase Firestore** & **Firebase Authentication**. Features cross-platform support (Android, iOS, Web, and Desktop) with smooth state management, category indexing, and dynamic user-restricted authorization.

---

## 📖 Table of Contents
1. [🌟 Key Features](#-key-features)
2. [🛠️ Tech Stack](#️-tech-stack)
3. [📂 System Architecture](#-system-architecture)
4. [🗄️ Firestore Database Schema](#%EF%B8%8F-firestore-database-schema)
5. [🚀 Quickstart & Installation](#-quickstart--installation)
6. [📱 Platform Configuration](#-platform-configuration)
7. [📈 Future Roadmap](#-future-roadmap)
8. [🤝 Contribution](#-contribution)
9. [📄 License](#-license)

---

## 🌟 Key Features

### 🔐 Secure Identity Management
*   **Google OAuth Sign-In:** One-tap authenticated access using your secure Google Account.
*   **Guest Access (Anonymous):** Sandbox experience via Firebase Anonymous Authentication.
*   **State-Preserved Logout:** Complete application-level state reset and session teardown on sign-out.

### 📦 Dynamic Product Management
*   **Granular Fields:** Track name, dynamic category association, stock quantity, unit pricing, structural metadata (color, size), and creation timestamps.
*   **Automatic Sorting:** Dynamic query parsing leveraging Firestore native server timestamps (`createdAt`).
*   **Form Validation:** Built-in form state validation preventing empty payloads or structural schema mismatches.

### 🗂️ Flexible Category Registry
*   **Dynamic Custom Categories:** Add and register inventory categories dynamically.
*   **Standardized Measurement Units:** Enforce strict unit tracking (e.g., `Kg`, `Liter`, `Pcs`, `Pack`).
*   **Image Association:** Attach optional static image URLs to categories for visually enriched UI presentation.

---

## 🛠️ Tech Stack

### Frontend & App Framework
*   ![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-for-the-badge&logo=flutter&logoColor=white) — Cross-platform application runtime.
*   ![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-for-the-badge&logo=dart&logoColor=white) — Clean, type-safe programming language.

### Backend-as-a-Service (BaaS)
*   ![Firebase Auth](https://img.shields.io/badge/Firebase_Auth-FFCA28?style=flat-for-the-badge&logo=firebase&logoColor=black) — Handles OAuth credentials and anonymous session tokens.
*   ![Firestore](https://img.shields.io/badge/Cloud_Firestore-FFCA28?style=flat-for-the-badge&logo=firebase&logoColor=black) — High-performance, real-time Document-NoSQL Database.

---

## 📂 System Architecture

The project structure keeps cross-platform and environment settings organized at the root level, maintaining a clean decoupling of database configuration from view screens.

```text
medi/
├── .firebaserc                 # Firebase target configurations
├── firebase.json               # Cloud service deployments & rewrite rules
├── firestore.rules             # Database access and validation rules
├── firestore.indexes.json      # Single-field and composite indexing configurations
├── pubspec.yaml                # Package management & assets directory
├── lib/
│   ├── main.dart               # App initialization & Routing Gateway
│   ├── login_page.dart         # Authentication viewport & OAuth Handler
│   ├── addproduct.dart         # Document creation form for Inventory Items
│   └── addcategory.dart        # Category & Unit of Measurement register
├── android/                    # Android-specific platform bindings
├── ios/                        # iOS-specific platform bindings
├── web/                        # Web target assets & index injection
└── test/                       # Unit and widget test suites
```

---

## 🗄️ Firestore Database Schema

The system relies on structured collection trees mapped on Firebase Cloud Firestore. Here is how your database layout is stored:

### `products` Collection
```json
{
  "name": "Organic Apples",
  "category": "Fruits",
  "quantity": 120,
  "price": 2.49,
  "color": "Red",
  "size": "Medium",
  "createdAt": "Timestamp(2023-10-27T10:00:00Z)",
  "userId": "auth_user_uid_12345"
}
```

### `type` Document (Category Registry)
Stored inside the root-level routing layout under sub-collections:
```json
{
  "name": "Groceries",
  "unit": "Kg",
  "imageUrl": "https://example.com/assets/groceries.png"
}
```

---

## 🚀 Quickstart & Installation

### Prerequisites
*   [Flutter SDK](https://docs.flutter.dev/get-started/install) (`^3.7.0` recommended)
*   [Dart SDK](https://dart.dev/get-started)
*   An active [Firebase Project](https://console.firebase.google.com/)

### Step 1: Clone the Repository
```bash
git clone https://github.com/Alok345/medi.git
cd medi
```

### Step 2: Set up Firebase
1. Navigate to the **Firebase Console**.
2. Register your Application (Android, iOS, or Web targets).
3. Download the specific target configuration metadata files:
   * **Android:** Place `google-services.json` inside `/android/app/`
   * **iOS:** Place `GoogleService-Info.plist` inside `/ios/Runner/`
4. Enable **Google Sign-In** & **Anonymous Sign-In** inside the Firebase Authentication Dashboard.
5. Create a Cloud Firestore instance and deploy the project's security rules:

```bash
# Set up Firebase CLI locally
npm install -g firebase-tools
firebase login
firebase deploy --only firestore
```

### Step 3: Fetch Dependencies
Execute the native pub command to resolve package trees:
```bash
flutter pub get
```

### Step 4: Run the Application
Start the dev server and launch on your active emulator or connected hardware device:
```bash
# Automatically detects available simulators
flutter run
```

---

## 📱 Platform Configuration

### Android Setup
Ensure your `/android/app/build.gradle` has the Google Services plugin registered correctly:

```gradle
apply plugin: 'com.android.application'
apply plugin: 'com.google.gms.google-services' // Add Google Services
```

### iOS Setup
Include the `CFBundleURLTypes` array in your `/ios/Runner/Info.plist` configuration to enable Google Sign-In redirects:

```xml
<key>CFBundleURLTypes</key>
<array>
    <dict>
        <key>CFBundleTypeRole</key>
        <string>Editor</string>
        <key>CFBundleURLSchemes</key>
        <array>
            <!-- REVERSE_CLIENT_ID from GoogleService-Info.plist -->
            <string>com.googleusercontent.apps.your-unique-id</string>
        </array>
    </dict>
</array>
```

---

## 📈 Future Roadmap

- [ ] **Data Representation:** Interactive graphs for real-time stock dynamics and historical valuation changes.
- [ ] **Media Assets Platform:** Seamless image uploads and hosting on Google Cloud Storage.
- [ ] **Platform Search & Filtering:** Quick searching with filtering based on dynamic categories or stock count thresholds.
- [ ] **User Role Matrix:** Fine-grained authorization tiers (e.g., Owner, Editor, Viewer).

---

## 🤝 Contribution

Contributions are welcome! Please follow these simple steps to contribute:

1. **Fork** the repository.
2. Create a feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add some AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a **Pull Request**.

---

## 📄 License

Distributed under the MIT License. See [LICENSE](LICENSE) for more details.

---

## 👤 Author

Developed with ❤️ by **Alok Kumar**  
*   **GitHub:** [@Alok345](https://github.com/Alok345)  
*   **Email:** akumar.panday31@gmail.com