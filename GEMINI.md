# Repository Guidelines

- The primary branch is `main`. Always commit and push directly to `main`.
- **NEVER** run `./gradlew` or any local Gradle build/test commands in this environment. All builds and releases run via GitHub Actions (`amain2` on push to `main`, `amain` via manual `workflow_dispatch`).
- Do **NOT** modify the `td1:` caption JSON format or `teledrive.folders.json` schema.
