# eventalogy-app

Flutter mobile & web application (**Eventalogy Studio**), plus Firebase Hosting & Firestore rules/indexes (`firebase.json`, `.firebaserc`).

## Notes
- Split cleanly from `Eventalogy/eventology_app/`.
- Excludes generated build artifacts (`.dart_tool/`, `build/`).
- `firebase.json` paths point directly to `firestore.rules`, `firestore.indexes.json`, and `build/web`.

## Local Development
```bash
flutter pub get
flutter run -d chrome
```
