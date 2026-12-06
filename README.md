# VOİD-N Android

Native Kotlin Android shell for `https://101kitap.site.je/`, using Android WebView.

## Included
- Android 6.0+ (minSdk 23), target SDK 35
- Dark branded splash/theme and vector launcher icon
- JavaScript + DOM storage, cookies, saved WebView state
- Web file picker for system-selected photos and documents
- DownloadManager downloads with notification visibility
- HTTPS-only navigation and strict first-party host allowlist
- External `tel:`, `mailto:`, `sms:`, WhatsApp and other external links handed to Android
- Pull-to-refresh, progress indicator, offline/error screen and retry
- Back navigation and orientation changes
- GitHub Actions APK/AAB build workflow

## Build locally
Open this directory in Android Studio (Ladybug or newer), allow Gradle sync, then:
- Debug APK: `./gradlew assembleDebug`
- Release APK: `./gradlew assembleRelease`
- AAB: `./gradlew bundleRelease`

The Gradle wrapper JAR is intentionally not included in this archive. Android Studio can generate it, or run `gradle wrapper` with Gradle installed. GitHub Actions uses Gradle setup and does not depend on a committed wrapper JAR. Release signing properties are read from `local.properties` when present.

## GitHub Actions
Push this project to GitHub. The workflow `.github/workflows/android.yml` builds a debug APK and uploads it as an Actions artifact. It also builds a release APK and AAB unsigned unless signing secrets are configured.

To sign release outputs, add repository secrets:
- `ANDROID_KEYSTORE_BASE64`: base64-encoded JKS/PKCS12 keystore
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

The workflow decodes the keystore and signs APK/AAB when all four secrets are present. Never commit a keystore or passwords.

## Site-dependent limitations
This app hosts the existing website; it cannot add features the website/backend does not implement. Web Push notifications are not guaranteed by Android System WebView and require a compatible website push service plus native Firebase Cloud Messaging integration for reliable app notifications. The current project requests runtime notification permission on Android 13+ only as a platform permission; this alone does not create push delivery.

The supplied site could not be inspected from this build environment, so real account login, upload/download flows, responsive layout and domain redirects must be acceptance-tested against the live site on a device. HTTPS certificate errors are always rejected.

## Security notes
- Only the exact host `101kitap.site.je` is trusted for in-WebView navigation.
- No JavaScript bridge is exposed.
- Third-party HTTPS pages are opened externally.
- Mixed content, file URL access and content access are disabled.
- Downloads are restricted to HTTPS and use Android DownloadManager.
