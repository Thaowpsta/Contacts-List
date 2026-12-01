# Contacts List App (DEPI - Assignment 18)

A modern, lightweight Flutter application for managing contacts locally with persistent storage and reactive state management. Developed as Assignment 18 for the Digital Egypt Pioneers Initiative (DEPI).

---

## 📱 Features

- **View Contacts:** Browse your list of saved contacts with alphabetical avatar initials and phone numbers.
- **Add Contact:** Easily add new contacts with Name, Phone Number, and Email.
- **Edit Contact:** Update existing contact details seamlessly.
- **Delete Contact:** Swipe-to-delete functionality using `Dismissible` widgets.
- **Local Persistence:** Data is stored securely on-device using **Hive**.
- **Reactive State Management:** Built using the **Provider** pattern for robust and efficient UI updates.

---

## 🛠️ Tech Stack & Dependencies

- **Framework:** [Flutter](https://flutter.dev) (Dart SDK `>=3.4.3 <4.0.0`)
- **State Management:** [`provider`](https://pub.dev/packages/provider) (`^6.x`)
- **Local Database:** [`hive` & `hive_flutter`](https://pub.dev/packages/hive) (`^2.2.3`)
- **Code Generation:** `build_runner` & `hive_generator` for Hive type adapters.

---

## 📂 Project Architecture

```tree
lib/
├── data/
│   ├── contact_database.dart       # Hive database operations (CRUD)
│   └── models/
│       ├── contact_model.dart      # Hive data model & annotations
│       └── contact_model.g.dart    # Generated Hive TypeAdapter
├── pages/
│   ├── edit_contact.dart           # Add / Edit contact screen
│   └── home.dart                   # Main contact list & deletion screen
├── providers/
│   └── contact_provider.dart       # ChangeNotifier managing app state
└── main.dart                       # App entry point, Hive initialization & Provider setup
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have Flutter installed on your machine.
- [Flutter Installation Guide](https://docs.flutter.dev/get-started/install)

### Installation & Running

1. Clone the repository or open the project folder in **Android Studio** or **VS Code**.
2. Install dependencies:
   ```bash
   flutter pub get
   ```
3. (Optional) If modifying Hive models, run build_runner to regenerate adapters:
   ```bash
   flutter pub run build_runner build --delete-conflicting-outputs
   ```
4. Run the app on an emulator or connected device:
   ```bash
   flutter run
   ```

---

## 👤 Author
Developed as part of the **DEPI** training program.
