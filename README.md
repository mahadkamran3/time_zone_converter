
# Time Zone Converter

A modern Flutter app to convert and compare times between any two world time zones.

## Features
- Convert current system time or a user-selected time between any two IANA time zones
- Modern, colorful, and responsive UI
- Nearly all world time zones included

## Getting Started

### 1. Clone the Repository
```sh
git clone https://github.com/your-username/time_zone_converter.git
```
```sh
cd time_zone_converter
```
### 2. Install Dependencies
Ensure you have [Flutter](https://flutter.dev/docs/get-started/install) installed.
Then run:
```sh
flutter pub get
```

### 3. Run the App
To run on your connected device or emulator:
```sh
flutter run
```
Or for a specific platform (e.g., web):
```sh
flutter run -d chrome
```

## Project Structure
- `lib/main.dart`: Main app logic and UI
- `lib/all_time_zones.dart`: List of all IANA time zones
- `test/`: Widget and unit tests
- Platform folders: `android/`, `ios/`, `web/`, `windows/`, `macos/`, `linux/`

## Security & Safety
- **Sensitive files are ignored by default** via `.gitignore` (see below). Do not commit secrets or credentials.
- **Android:** `key.properties`, `*.keystore`, and `*.jks` are ignored.
- **iOS:** Derived data, ephemeral, and build files are ignored.
- **macOS, Linux, Windows:** Build and ephemeral files are ignored.
- **Dart/Flutter:** `.dart_tool/`, `.pub/`, `/build/`, and other generated files are ignored.
- **VS Code/IDE:** `.idea/`, `*.iml`, and other IDE files are ignored.

## .gitignore Highlights
The following files/folders are ignored and safe to push to GitHub:
- Build outputs and caches
- IDE and tool configs
- OS-specific files (e.g., `.DS_Store`)
- Platform-specific ephemeral/build files
- Sensitive signing keys and credentials

## Contributing
Pull requests are welcome! Please open an issue first to discuss major changes.

## License
This project is licensed under the MIT License.

---
For more Flutter help, see the [official docs](https://docs.flutter.dev/).
