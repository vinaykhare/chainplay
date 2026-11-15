# ChainPlay — Chain the Activities & Play it

**ChainPlay is an Android app for turning a routine into a guided, timed sequence of activities — and playing it.**

A *chain* is an ordered list of activities. Each activity has a name, an optional image (local file or web link), and a timer. Play the chain and ChainPlay walks you through it one activity at a time, counting down, speaking the next step aloud, and moving on automatically. You can also hand a step to the background: schedule it, put the phone down, and get a notification when the timer is done.

It is built for routines that are easy to *describe* but hard to *follow*: a workout, a cooking sequence, a study block, a daily pill schedule, a stretching or physiotherapy routine.

---

## Quick start

1. Install and open ChainPlay.
2. On first boot, choose whether to add the three **sample chains** (Workout, Diet Routine, Medicine Routine) — they are marked with a **Sample** badge and can be swiped away at any time. Pick dark or light theme and whether spoken guidance is on, then tap **"Let's Chain & Play!"**.
3. Tap the round play button on a chain to play it.
4. Long-press that same button (or tap the alarm icon) to schedule a chain to start later on its own.

---

## What a chain is made of

| Piece | What it does |
|---|---|
| **Chain** | The whole routine, identified by its **name**. Names are unique (≤ 35 characters) and are the chain's identity across the app; renaming goes through a single path so history follows along. |
| **Activity** | One step in the routine: a title, a duration, and an optional image or animated GIF. |
| **Rest between activities** | A gap the app inserts itself between two activities; you can give it a duration, or leave it at zero to skip. |
| **Start / End** | Every chain opens with a *Start* step and closes with a *Finish* step; the last screen offers **Restart this Chain**, **Start it a Little Later**, or **Done**. |

Activities with a **timer** complete on their own. Activities with **zero duration** stay open until you say they are done, which is how a "check the oven every few minutes" style step behaves.

---

## The home screen

The home screen lists every chain as a tile and has three filters at the top — **All Chains**, **Running Chains**, **Favorite Chains** — plus a **`?`** button.

| On a chain tile | Action |
|---|---|
| Tap the round **play / stop** button | Play the chain, or stop it if it is running in the background |
| **Long-press** that button (or tap the small alarm) | Schedule the chain to start at a chosen time |
| Tap the **share** icon | Send the chain as a `.json` file |
| Tap the **heart** icon | Add to favorites |
| **Swipe right** | Delete the chain (asks for confirmation) |
| Tap anywhere else on the tile | Open the chain — or jump straight into its running execution if it is currently active |

The **`?`** button opens a short "Chain Controls" sheet explaining exactly these six gestures. Until a chain has been played or scheduled at least once, its play button also carries a small alarm badge as an in-context hint.

A tile in the middle of an execution shows its live status instead of its activity count — *Scheduled*, *Paused*, or *Running in background* — along with the activity it is on and the time it started.

The app bar at the bottom holds **search** (filters by chain name *or* activity name), **create chain**, and the menu drawer (**Create Your Own Chain**, **Upload a Chain**, **Settings**).

---

## Playing a chain

**Interactively.** Every step opens a full-screen "play" screen with the activity's image, its title, and a countdown. Tap the countdown to force-complete the step early. Pause and resume with the button at the bottom. The screen keeps the display awake while a timer runs, and speaks the activity aloud plus a spoken 3‑2‑1 and a beep just before a step ends (both controlled by the **Guided Voice** setting).

**In the background.** From a play screen choose **"Go Back & Notify when done"** to close ChainPlay and get a notification when the step finishes. Tapping the notification returns you to the chain and continues it. Chains can also be scheduled up front, so the routine starts on its own at the time you chose.

Leaving a play screen **pauses** the chain rather than losing it. The chain status screen then offers:

- **Play the Chain, in Background** — hand the current step to a notification,
- **Refresh, for the latest status** — pull the current status if the timer already elapsed while you were away,
- **Play the Chain, Interactively** — pick up where you left off,
- **Stop** — abandon the run (with confirmation) and return to the chain page.

When the chain finishes, the run is recorded in the chain's **execution history**, and you can restart the chain, start it again a little later, or mark it done.

---

## Creating and editing a chain

The **Add Chain** screen is deliberately chat-shaped: you name the chain, then add activities one after another, like sending messages.

- The **chain name is required** and must be unique.
- Type an activity title in the bottom bar and submit — it is appended to the end of the chain.
- The gear in the bottom bar reveals **duration** and **image** fields for the next activity, so you can add a step with its timer and picture in one go.
- **Drag** activities to reorder them.
- Tap an activity to **edit** it; the delete icon removes it.
- Tap the **gap between two activities** to give that rest a duration.
- **Bulk update**: set the duration for every timed activity in the chain at once.
- **Images**: choose a file from the phone (jpg, png, gif, webp, svg and more) or a web image. For a web image, the **Google Images** button opens a search; long-press the image in the browser, choose *Copy image address*, come back and tap the **paste** button beside the URL field. Alternatively **share** the link from the browser or Photos straight to ChainPlay and the field is filled in for you.
- An activity with no image shows the ChainPlay logo, which is also the fallback when a web image fails to load.

Saving is one gesture (the back arrow saves and leaves), and a chain left with no name or no activities is not saved — that is how you discard a draft.

> **Why the extra paste button?** Android (12+, including 17) refuses clipboard reads made by an app the moment it comes back to the foreground, so ChainPlay cannot read what you copied in the browser on its own. The paste button is a read you asked for, which Android always allows.

---

## Sharing chains

Chains travel as a plain **`.json`** file. Sharing is one-way and review-first:

- **Share** any chain as a file with WhatsApp, email, Drive, or anything else that accepts files.
- **Receive** one by sharing the `.json` file *to* ChainPlay, or by using **Upload a Chain** on the home screen. Either way you get a preview of the chain and choose **Save this Chain** or **Discard**. A chain whose name is already taken is renamed rather than overwriting yours.
- Activity images stored on the sender's phone cannot travel, so a shared chain drops local file images (downloading it warns you first). Web image links and their animations travel intact.
- A file that is not a ChainPlay chain gets a plain explanation instead of an error.

---

## Settings

| Setting | Effect |
|---|---|
| **Guided Voice** | Spoken activity names, spoken 3‑2‑1 countdown, and the completion beep. Turn it off for silent use. |
| **Dark Theme** | Switches between the dark and the default light theme. |
| **Add Sample Chains at Start** | Whether the first boot offers the sample chains. |
| **Reset App to Factory Settings** | Erases chains, history and settings (asks for confirmation). |

Settings, chains, definitions and execution history are stored locally in SQLite; there is no account and nothing to sign in to.

---

## What ChainPlay is not

Worth knowing before you appraise it:

- **Android only.** The project targets Android; the other platform folders are not maintained.
- **Chains do not repeat by themselves.** Every run is a fresh execution you start (by hand or on a schedule); there is no "every day at 7am" rule.
- **No cloud or sync.** Sharing is by file. Nothing leaves the device except the images you point it at and the ads.
- **No deep customisation.** One theme pair, one voice setting, no per-activity sounds or colours.
- **Timing is by local notifications**, so a step scheduled in the background is as reliable as the OS's alarms — and needs notification permission (and exact-alarm permission where the OS requires it).
- **Screens work in both orientations**, portrait and landscape.

---

## Feature summary

1. Create chains of timed activities with a chat-like editor; name, duration and image per activity.
2. ChainPlay ships with **three sample chains** (Workout, Diet Routine, Medicine Routine), imported only when you opt in.
3. Play a chain **interactively**, with images, countdowns and spoken guidance.
4. Pause and resume at any point; a paused chain waits on the home screen.
5. Hand a step to the **background** and get notified when it is done.
6. **Schedule** a chain to start at a chosen time.
7. **Force-complete** any timed step by tapping its countdown.
8. Set **rest gaps** between activities, and **bulk-update** durations.
9. See each chain's **execution history**.
10. **Search** by chain or activity name; filter by **Running** and **Favorite**.
11. **Share and receive** chains as `.json`; share an image link *into* ChainPlay.
12. **Dark theme** and **Guided Voice** on/off.
13. A single **`?` help sheet** plus an in-context hint, so the controls are discoverable.
14. **Crash reporting** via Firebase Crashlytics, with ads funding the app.

---

## For developers

See [`AGENTS.md`](AGENTS.md) for architecture, database migrations, platform quirks and the build/test commands.

```
flutter pub get
flutter analyze     # must stay "No issues found!"
flutter test        # DB migration + widget tests, no device needed
flutter run
flutter build apk --release   # needs android/key.properties
```

Stack: Flutter (stable 3.47.x), Provider for state, raw `sqflite`, `flutter_local_notifications` + `timezone` for background timing, `flutter_tts` for guidance, `file_picker` / `share_plus` / `receive_sharing_intent` for files and sharing, Google Mobile Ads for banners and interstitials, Firebase for crash reporting.

The whole domain lives in one `ChainList` model (`lib/models/chain_list.dart`); screens are thin and read it through `Provider`. The database schema and every migration step live in `lib/helpers/db_schema.dart`, with `test/db_migration_test.dart` covering upgrades. Release version comes from `version:` in `pubspec.yaml` (currently `1.0.0+20`).

---

## Release notes

**1.0** — first store release.
- **Schedule a chain** to start at a chosen time.
- **Landscape** support throughout the play screens and the first-boot screen.
- Upgraded to the latest Flutter and compatible dependencies.
- Fixed crashes caused by duplicate keys.
- **Bulk update** of durations for all activities in a chain.
- Onboarding reworked: a first-boot preferences screen (including the sample-chain opt-in), a **`?` Chain Controls sheet** and an in-context alarm hint replace the old coach-mark tour.
- **Image links** can be pasted with one tap, or **shared into ChainPlay** from a browser or Photos.
- **Sample** badge on the bundled chains.

## Keywords

Chain, activity, sequence, timer, countdown, schedule, routine, workout, habit, interval, reminder, stopwatch, Android
