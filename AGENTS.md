# AGENTS.md

ChainPlay — single-app Flutter project (package name `chain_activities`, app id `com.promaxbiz.chain_activities`). Chains of timed activities that can be played interactively or in the background via local notifications. Android is the only real target (`/web`, `/windows`, `/ios`, `/linux`, `/macos` are gitignored or stale).

## Commands

```
flutter pub get
flutter analyze            # must stay "No issues found!"
flutter test               # widget_test.dart + db_migration_test.dart
flutter run
flutter build apk --release
```

- Tests run with no device: `test/db_migration_test.dart` uses `sqflite_common_ffi` (in-memory SQLite). `test/widget_test.dart` subclasses `ChainList` to fake `loaded`/`configUpdated`, because the real `initialize()` needs sqflite/MobileAds/notification plugins that don't exist in a widget test — follow that pattern for new widget tests instead of calling `initialize()`.
- Release signing reads `android/key.properties` (gitignored). Without it, `flutter build apk --release` fails on `signingConfigs.release`.
- Toolchain: Flutter stable 3.47.x / Dart SDK in `pubspec.lock` (`>=3.13.0`). Version comes from `android/local.properties` (`flutter.versionCode`/`flutter.versionName`), falling back to 1 / 1.0 — bump **`version:` in `pubspec.yaml`** for store releases, it's the README-recorded source of truth (`1.0.0+20`).

## Architecture

- Entry: `main.dart` → Firebase init + Crashlytics → `MultiProvider` with a single `ChainList` (`lib/models/chain_list.dart`, ~2k lines) → `ChainActivities` root widget (`lib/chain_activities.dart`) holding `MaterialApp`, named routes, and the `KeyHelper.navigatorKey`.
- **`ChainList` is the monolith**: all domain logic, DB persistence, notification scheduling, ad loading, and shared-file intake live there. Screens/widgets are thin and get state via `Provider.of<ChainList>`. Add new logic here rather than creating parallel service classes.
- Boot flow: `MaterialApp.home` FutureBuilder → `ChainList.initialize()` → `LoadScreen` → `Redirect` (`lib/widgets/redirect.dart`) → `FirstBootScreen` (tutorial) / `ViewChain` (shared `.json` intent) / `PlayChain` (notification tap) / `ChainListScreen`. `FirstBootScreen` has an "Add sample chains to start" switch (setting key `addSampleChainsOnBootSettingKey`, default on); the samples are only imported when the user confirms with "Let's Chain & Play!".
- Home-screen help: there is no coach-mark tour (it was removed for drift and `GlobalKey` fragility). The controls are explained by `lib/widgets/home_controls_help.dart`, opened from the `?` button pinned outside the scrolling `All / Running / Favorite` filter row, plus one in-context hint (an alarm badge on the chain play button until the chain is first scheduled or played). Sample chains are recognised by title (`isSampleChain` in `constants.dart`) and shown with a "Sample" badge — no extra column or reserved id. Sample chains are offered in exactly one place: the first-boot switch (the drawer has no "Add Sample Chains" entry).
- Screens each expose `static String routename`, and all must be registered in `chain_activities.dart`'s `routes` map.
- File layout convention: `lib/screens/`, `lib/widgets/`, `lib/models/`, `lib/helpers/` (one-off statics: `KeyHelper`, `CommonLogic`, `CommonUi`, `ContentTransformer`, `ThemeFactory`, `NotificationHelper`).

## Database

- Raw `sqflite`, single DB `chainactivities.db`, helpers in `lib/helpers/db_helper.dart`.
- Schema, version and upgrades live in `lib/helpers/db_schema.dart` (`sqlInitScript`, `sqfLiteDBVersion`, `dbMigrations`, `getMigrationSteps`). `DBHelper.database()` wires `onCreate`/`onUpgrade`; `DBHelper.upgradeSchema` runs the registered steps and then `repairActivitySpecifications` (rewrites legacy `specifications` values that are bare JSON strings, which used to crash `fetchActivities()`).
- Schema changes: bump `sqfLiteDBVersion`, append a `DbMigration` with the same version using additive SQL, keep `sqlInitScript`'s `CREATE TABLE`s in sync so fresh and migrated installs converge, and add a case to `test/db_migration_test.dart`. Never edit historical steps.
- Tables: `chain`, `activity`, `chain_activity` (definition), `chain_execution`, `chain_activity_execution` (history), `settings`. `chain.title` is the primary key and the app-wide identity of a chain; renaming goes through `ChainList.renameChain`.
- `DBHelper.insert` uses `ConflictAlgorithm.replace`, which is a delete+insert in SQLite — watch foreign keys when adding DELETE CASCADE/foreign-key enforcement.

## Platform quirks

- Notifications: `flutter_local_notifications` + `timezone` (`latest_10y`). `local_notification_service.dart` rewrites timezone `Asia/Calcutta` → `Asia/Kolkata`. Notification payload keys are the `payLoad*` constants in `constants.dart`; taps are routed to `PlayChain` through `KeyHelper.navigatorKey`.
- Sharing is import-only: Android registers `SEND`/`VIEW` for `application/json` in `AndroidManifest.xml`; handled by `receive_sharing_intent` in `ChainList.receiveIntent`. Export uses `share_plus`. `SEND` for `text/plain` is also registered so a link shared from another app becomes an activity image link (`ChainList.sharedLink` → `AddChainScreen`). `image/*` is deliberately **not** registered: a shared photo file would be read as a chain `.json` by `receiveIntent` and fail.
- `receive_sharing_intent` resolves to 1.9.0, which dropped the text API (`getInitialText`/`getTextStream` were removed), so shared text is read through the app's own MethodChannel `promaxbiz.com/shared_text` (`MainActivity.kt`, `ChainList._readSharedTextFromAndroid`). Don't call the removed text methods.
- Image picker in `add_chain_screen.dart` offers a Google Images web search (`url_launcher`) instead of the old Pixabay picker. **The clipboard is never read on return from the browser**: on Android 12+ (confirmed on 17) `Clipboard.getData` right after the app resumes silently returns null, so auto-fill can't work. Instead the user either shares the link into the app, or taps the paste (`Icons.content_paste`) button next to the URL field, which is the one clipboard read the user explicitly asks for. `AppResumeClipboard` now only documents this and offers `snapshot`/`waitForReturn`; do not reintroduce a post-resume read.
- Ads: real AdMob IDs are live in `lib/helpers/ad_state.dart` (iOS branch uses Google test IDs so iOS ads always fail). Test IDs are commented out there — restore them if you need to exercise ad flows without polluting revenue.
- `analysis_options.yaml` excludes `build/`, `android/`, `web/`, `windows/` (local uncommitted change at time of writing).

## Conventions

- Constants (DB ints, setting keys, repeat types, asset paths, notification payload field names) go in `lib/helpers/constants.dart`; asset paths must also be declared under `flutter: assets:` in `pubspec.yaml`.
- Theme is a hand-rolled `ThemeFactory.getTheme(context, darkTheme|lightTheme)` string switch, not a themed `ThemeData` subclass. Settings are `settings` table rows keyed by constants (`DARK THEME`, `GUIDED VOICE`, …) with string values `"TRUE"`/`"FALSE"`. `ChainList.setSetting` **used to insert new keys with an empty value** (`newSetting.value = newSetting.value`, a self-assignment) instead of the value passed in; that is fixed, but new settings should still be seeded in `db_schema.dart` (fresh install + migration) so they show up before they are first written.
- Some files top with `// ignore_for_file: avoid_print`; `print` is used for diagnostics in `chain_list.dart`.
- `uuid` for new IDs; timestamps stored as `millisecondsSinceEpoch` ints in DB, ISO strings in chain `.json` exchange files.
- Commented-out code is deliberately kept throughout (ads/tutorial scaffolding); don't mass-delete it in refactors.
