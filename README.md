# blibsram Karoo 2 Extension

This extension enables control of a Karoo device using the bonus buttons available on SRAM Force and RED groupsets.

> [!NOTE]
> This extension is designed exclusively for the Karoo 2.
> Newer Karoo models should support native integration and not require this workaround.

## Features

- Map SRAM bonus buttons to:
  - Top-right button (page forward)
  - Top-left button (page back)

  
## How can I install the app?

1. Pair your SRAM AXS groupset as a sensor on the Karoo 2.
2. Download the `blibsram` APK file from the latest [release page](https://github.com/DaAlbrecht/blib-sram/releases).
3. Install via `adb install <path to apk>`.
4. Grant the log-reading permission once (the extension reads the ANT radio log; without this it silently does nothing):

   ```
   adb shell pm grant io.hammerhead.blibsram android.permission.READ_LOGS
   ```

5. Start a ride to test. The extension only listens while a ride is running (recording or paused), so button presses do nothing from the home screen.

## Building

The Karoo SDK (`karoo-ext`) is hosted on GitHub Packages, which requires authentication even for public packages. Set `GITHUB_USERNAME` and `GITHUB_TOKEN` (a token with `read:packages`) in your environment, then run `./gradlew assembleDebug`.

Releases are built by GitHub Actions: pushing a tag such as `v1.1` builds a signed APK and attaches it to a GitHub release. The version name comes from the tag (`v1.1` → `1.1`) and the version code from the workflow run number, so nothing needs bumping by hand. The build fails if the signing secrets below are missing.

| Secret | Contents |
|---|---|
| `KEYSTORE_BASE64` | The release keystore file, base64-encoded |
| `SIGNING_STORE_PASSWORD` | Keystore password |
| `SIGNING_KEY_ALIAS` | Key alias |
| `SIGNING_KEY_PASSWORD` | Key password |

Keep the keystore safe and use the same key for every release: Android only installs an update over an existing install when both are signed with the same key.
