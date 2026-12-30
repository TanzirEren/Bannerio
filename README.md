# Bannerio (droid.bannerio.wofmod)
1. Upload ALL files (including the hidden `.github` folder) to a GitHub repo.
2. Settings > Secrets and variables > Actions: add KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_PASSWORD, KEY_ALIAS.
3. Actions > Build signed APK > Run workflow. Download the `Bannerio-apk` artifact.
Requires Android 10+. UI and templates: app/src/main/assets/index.html
