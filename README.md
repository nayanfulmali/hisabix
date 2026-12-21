# Hisabix Calculator (হিসাবিক্স ক্যালকুলেটর)

Free Android calculator (banner ad at the bottom, AdMob) with scientific functions, history, unit converter,
discount tool, light/dark themes and accent colors. Works offline.

Package: `com.nayanfulmali.hisabix`
UI: `app/src/main/assets/index.html` (WebView shell around it)

## Build the APK
Push to `main` on GitHub -> Actions tab -> "Build APK" -> download the `hisabix-apk` artifact (`hisabix-debug.apk`).

## Store listing
See `store-listing.md` (English + Bengali title, short and full descriptions with search keywords).

## Ads (AdMob)
A banner strip is reserved at the bottom of the screen. It uses Google's TEST ids in
`app/src/main/res/values/ads.xml`. Create an AdMob account, add the app, then replace
`admob_app_id` and `admob_banner_id` with your own ids before publishing.

## Release build for Google Play
1. Create an upload keystore once (keep it safe, never commit it):
   `keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000`
2. GitHub repo -> Settings -> Secrets and variables -> Actions -> add:
   `KEYSTORE_BASE64` (output of `base64 -w0 upload.jks`), `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`.
3. Push; download the `hisabix-aab` artifact and upload the `.aab` in Play Console.
4. Raise `versionCode` in `app/build.gradle` for every new upload.
