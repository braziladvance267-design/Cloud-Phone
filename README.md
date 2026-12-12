# Cloud Phone

This repository runs a temporary Android 12 (API 31) emulator in GitHub Actions for development and automated testing.

## Run it

1. Open the **Actions** tab.
2. Select **Android 12 emulator**.
3. Select **Run workflow**.
4. Open the job to view the emulator boot and ADB checks.

## What this provides

- A clean Android 12 emulator for each workflow run.
- ADB access inside the workflow job.
- Basic checks for Android version, API level, and device visibility.

## Important limitations

GitHub-hosted runners are temporary CI machines, not persistent interactive cloud phones. The emulator is shut down when the job ends, and local emulator state is not retained between runs.

This workflow does not create persistent hardware identities, spoof device identifiers, or preserve sign-in/verification sessions. Use Android's supported emulator configuration for ordinary app development and testing.

The workflow is intentionally a short smoke test. It is not designed to keep a phone online for six hours or expose ADB/remote-desktop ports to the public internet.
