# Brain Master – Flutter starter project

A colorful 2D brain puzzle game starter for Android and iOS.

## Included
- 30 hand-written levels: easy, medium and hard
- Number, logic and memory-themed questions
- Level selection and sequential unlocking during the current app session
- Correct-answer scoring, hints and explanations
- Responsive Material 3 Flutter interface
- No external packages and no advertising SDK

## Requirements
- Flutter SDK (stable channel)
- Android Studio for Android builds
- macOS + Xcode for iOS builds/signing (iOS builds cannot be produced on Windows)

## Run
1. Install Flutter and verify it:
   `flutter doctor`
2. Open this folder in VS Code or Android Studio.
3. Run:
   `flutter pub get`
   `flutter run`

## Build Android
For a Play Store bundle:
`flutter build appbundle --release`

For an APK for testing:
`flutter build apk --release`

## Build iOS
On a Mac with Xcode:
`flutter build ios --release`
Then open `ios/Runner.xcworkspace` in Xcode, configure your Apple Developer Team and Bundle Identifier, and archive/upload through Xcode.

## Important current limitations
- Progress is kept in memory only and resets when the app is fully closed.
- This starter has no accounts, online leaderboard, analytics, cloud sync or ads.
- The hint button currently marks the hint as used; question-specific hint text is a planned improvement.
- The 30 levels are fixed sample content. Review every question and answer before publishing.
- App Store / Play Store publishing, developer registrations and testing may involve fees.
- Because children are included in the audience, do not add general-purpose ads until you have a suitable age, consent, privacy and child-safety compliance plan.

## Suggested next engineering tasks
1. Add local progress persistence.
2. Add a proper hint field to each puzzle.
3. Add accessibility, localization and sound settings.
4. Add automated tests for level answers and progression.
5. Review privacy and child-directed app requirements before analytics or ads.
