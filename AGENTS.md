# AGENTS.md

## Language
- Write everything in the project in English: code, comments, README and docs, commit messages, log and error texts.

## UI texts
- Never hardcode user-facing strings in Compose or Kotlin. Use string resources.
- English is the default in `app/src/main/res/values/strings.xml`, German goes in `app/src/main/res/values-de/strings.xml`. Add both entries for every new string.
- The app follows the system language (including Android's per-app language setting). Do not add an in-app language switcher.
