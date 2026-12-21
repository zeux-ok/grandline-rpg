# Grand Line RPG (Minecraft 1.20.1, Forge 47.3.12)

This repository was assembled from the Phase 1–5 generator scripts.

## Building Without a PC (GitHub Actions)
1. Create a new GitHub repository and upload all files from this zip.
2. Push to `main` or `develop` — `.github/workflows/ci.yml` runs `./gradlew build --no-daemon --stacktrace` on Ubuntu with Java 17 and uploads `build/libs/*.jar` as a build artifact.

## Notes
- Phase 5's source script was truncated mid-file at `GeckoLibHookSpec.java` in the chat export, so verify/complete `src/main/java/com/grandlinerpg/client/anim/GeckoLibHookSpec.java` and any remaining Phase 5 client packet handlers before running a full release build.
- Ensure you have a Gradle Wrapper (`gradlew`, `gradlew.bat`, and `gradle/wrapper/gradle-wrapper.jar`) if building locally.
