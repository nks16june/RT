# app_folder

A Flutter WebView demo app (`lib/main.dart`) that embeds a `WebView` loading `https://www.google.com`. It is a single client app with **no backend services** — it depends only on outbound internet for the WebView URL.

## Cursor Cloud specific instructions

### Toolchain
- Flutter **3.19.6** (Dart 3.3.4, stable) is installed at `/opt/flutter` and symlinked onto `PATH` via `/usr/local/bin/flutter` and `/usr/local/bin/dart`. No need to reinstall.
- Standard commands (run from repo root): `flutter pub get`, `flutter analyze` (lint, config in `analysis_options.yaml`), `flutter test`, `flutter build web`, `flutter run`.

### Running the app (important caveats)
- This is fundamentally an **Android/iOS** app: it uses `webview_flutter 2.8.0`, which only ships Android + iOS (`wkwebview`) implementations — **no web, Linux, or desktop support**.
- There is **no Android emulator available** on this VM (no `/dev/kvm`) and no Android SDK installed, so the real mobile target cannot be run here.
- The only runnable target on this headless Linux VM is **web**: `flutter run -d web-server --web-port 8080 --web-hostname 0.0.0.0` (or `flutter run -d chrome`). The Flutter app shell renders (app bar titled "WebView Example") and hot restart works, but the **`WebView` body is blank on web** and the console throws `PlatformException(channel-error, ...)` because the plugin has no web implementation. This is expected, not a setup bug. To exercise the actual WebView feature you need a physical Android/iOS device or an emulator on a KVM-capable host.

### Known pre-existing issues (not environment problems)
- `flutter test` **fails**: `test/widget_test.dart` is the default Flutter counter-template test, but `lib/main.dart` was changed to a WebView app (no counter; `MyApp` has no `const` constructor). The test compilation fails on `const MyApp()`. The test toolchain itself works.
- `flutter analyze` exits non-zero: it reports several pre-existing `info` lints in `lib/main.dart` plus one `error` (`const_with_non_const`) originating from the same template test. These are repo code issues, not setup issues.
