# 📝 Notes App — Android Application

A simple, clean, and fully functional **Notes Application** for Android, built with **Kotlin** and **Material Design** components. Create, view, and delete personal notes with a smooth and intuitive user interface.

---

## 📱 Screenshots

> *(Add your app screenshots here)*

---

## ✨ Features

- ➕ **Add Notes** — Tap the floating action button to create a new note with a title and content
- 📋 **View Notes** — All notes are displayed as beautiful cards in a scrollable list
- 🗑️ **Delete Notes** — Remove any note with a confirmation dialog to prevent accidental deletion
- 🔰 **Sample Notes on Launch** — Pre-loaded notes so the app doesn't look empty on first open
- ✅ **Input Validation** — Prevents saving a note without a title

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **Kotlin** | Primary programming language |
| **XML Layouts** | UI design (screens, buttons, cards) |
| **Android Studio** | IDE for development & testing |
| **RecyclerView** | Efficient scrollable list of notes |
| **CardView** | Styled note cards with rounded corners & shadow |
| **Material Design** | FloatingActionButton, TextInputLayout, Toolbar |
| **AlertDialog** | Add note popup & delete confirmation |
| **CoordinatorLayout** | Root layout managing scrolling behavior |
| **Gradle** | Build automation & dependency management |

---

## 📋 Requirements

### Hardware
- Computer/Laptop with minimum **8 GB RAM** (16 GB recommended for emulator)
- Minimum **10 GB free disk space**
- Android phone (API 24+) with USB cable for device testing

### Software
- **OS:** Windows 10/11, macOS, or Linux
- **Android Studio:** Electric Eel (2022.1) or later
- **JDK:** Version 11 or higher
- **Android SDK:** API Level 24 – 34

---

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/NotesApp.git
   ```

2. **Open in Android Studio**
   - Launch Android Studio
   - Select **Open an Existing Project**
   - Navigate to the cloned folder

3. **Build & Run**
   - Connect an Android device via USB (with USB Debugging enabled), or launch an emulator
   - Click **Run ▶** in Android Studio

> Minimum SDK: **API 24 (Android 7.0 Nougat)**  
> Target SDK: **API 34 (Android 14)**

---

## 📁 Project Structure

```
NotesApp/
└── app/
    └── src/main/
        ├── java/com/example/notesapp/
        │   ├── MainActivity.kt       ← Main screen logic
        │   ├── NoteAdapter.kt        ← RecyclerView Adapter
        │   └── Note.kt               ← Data model class
        └── res/
            ├── layout/
            │   ├── activity_main.xml      ← Main screen layout
            │   ├── item_note.xml          ← Single note card layout
            │   └── dialog_add_note.xml    ← Add note popup layout
            └── values/
                └── themes.xml             ← App theme and colors
```

---

## ⚙️ How It Works

1. App opens → `MainActivity` loads and displays notes via `RecyclerView`
2. User taps **+** (FAB) → `AlertDialog` popup appears with **Title** and **Content** fields
3. User taps **Save** → Note is added to the top of the list
4. User taps **Delete** on a note → Confirmation dialog appears; note is removed if confirmed

---

## ⚠️ Current Limitations

- Notes are stored **in memory only** — they are lost when the app is closed (no database yet)
- No **search or filter** functionality in this version
- No **note editing** — notes can only be added or deleted

---

## 🔮 Future Enhancements

- [ ] **Room Database** — Persist notes across app sessions
- [ ] **Edit Notes** — Tap a note to modify its title or content
- [ ] **Search Bar** — Find notes quickly by keyword
- [ ] **Note Categories** — Organize notes into Work, Personal, Study, etc.
- [ ] **Color-coded Notes** — Assign background colors for visual distinction
- [ ] **Share Notes** — Share via WhatsApp, Email, and more
- [ ] **Reminders** — Set date/time alerts on specific notes
- [ ] **Dark Mode** — Theme support for low-light environments
- [ ] **Cloud Sync** — Sync notes across devices using Firebase Firestore

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- [Google Android Developer Documentation](https://developer.android.com/)
- [Material Design Guidelines](https://material.io/)
- Android open-source community

---

> Built as part of an Android Application Development course project — Academic Year 2025–2026
