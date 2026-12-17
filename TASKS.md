# TASKS

Fork of macedonga/visor, branch `slohmaier` (based on `main` at d5d5230).

- [ ] Add the Meta client tokens (`VISOR_META_HW_TOKEN`, `VISOR_META_AR_TOKEN`, `VISOR_META_FRL_TOKEN`) to `local.properties`; without them Meta login ends with code 190. The values are in the official release APK's dex; extracting them is a terms-of-use grey area, decide before doing it.
- [ ] Install on the S25. The debug build is signed with the Android Debug key (`00a1c2dd…`), so it cannot install over the release-signed Visor 3.5.1 (cert `f601c7fe…`) — uninstall first, then set up again.
- [ ] Use the camera killswitch fix: settings, Meta AI, under "Use the camera" → "Assistant camera fix" (taken from upstream PR #180, commits 36469ed, 23ad1b0, c42a8c1).
- [ ] Test image questions on the Ray-Ban Meta Gen 2: "Hey Meta, beschreibe was vor mir ist".
- [ ] Consider a own release keystore so future self-builds install over each other.

Toolchain on the Mac: JDK 21 at `/opt/homebrew/opt/openjdk@21`, SDK at `/opt/homebrew/share/android-commandlinetools` with platform `android-37.0` and build-tools `37.0.0`. Build: `JAVA_HOME=/opt/homebrew/opt/openjdk@21 ./gradlew :app:assembleDebug`.
