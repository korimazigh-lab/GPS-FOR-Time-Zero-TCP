# GPS FOR Time Zero — TCP

This repository builds a test Android APK from the supplied Capacitor project.

## Upload the source archive once

The GitHub Actions workflow is already configured. Add the archive to the **repository root** with this exact filename:

`gps-for-time-zero-tcp-source.zip`

In GitHub, choose **Add file → Upload files**, select the ZIP, and commit it to `main`. The archive should be uploaded as a ZIP file; do not extract it first.

## Get the APK

Uploading the ZIP starts **Actions → Build GPS FOR Time Zero APK** automatically. When the run succeeds:

1. Open the completed workflow run.
2. Find **Artifacts** at the bottom.
3. Download `GPS-FOR-Time-Zero-TCP-debug-APK`.
4. Extract the downloaded artifact ZIP; it contains `app-debug.apk`.

You can also run the workflow manually from the Actions tab after the archive has been uploaded.

## Important

- The repository is public, so uploaded project source files are public.
- A Floot development token was cleared from the project bundle before packaging.
- The workflow builds a **debug APK**; it is not a Play Store release build.
- A successful Android build does not prove the TCP link works on every phone. Test the app with the phone hotspot and MaxSea, and confirm that MaxSea sees the NMEA sentences before relying on it at sea.
- Keep the original UDP project archive separately as a backup.
