<p align="center">
  <img src="assets/logo.png" width="96" alt="CSI Sense logo"/>
</p>

<h1 align="center">CSI Sense</h1>

<p align="center">
The mobile app for a Wi-Fi sensing project: it shows whether someone is in a room, roughly where, and what they are doing, using only Wi-Fi signals (no camera, nothing worn).
</p>

---

## Screenshots

<p align="center">
  <img src="assets/screens/03_live_dark.png" width="200" alt="Live screen: presence at 5.1 m, squats, high confidence, timeline of the last 10 minutes"/>
  <img src="assets/screens/05_empty_room.png" width="200" alt="Live screen: no one detected, activity not shown"/>
  <img src="assets/screens/06_stale.png" width="200" alt="Live screen: no new window for 44 s, last result greyed"/>
  <img src="assets/screens/08_history.png" width="200" alt="History: saved windows, newest first"/>
</p>
<p align="center">
  <img src="assets/screens/04_live_light.png" width="200" alt="Live screen in light mode"/>
  <img src="assets/screens/11_settings.png" width="200" alt="Settings: server address, test connection, connection details"/>
</p>

These are rendered by the app's own widget tests, using example results in the exact format the model server returns. They are not photos of a live session.

---

## What the app does

The app connects to the project's model server and shows what it reports:

- **Live**
  - **Presence:** "No one detected", or the trained zone, e.g. "Presence at 3.9m".
  - **Activity:** Standing, Squats or Walking.
  - **Confidence:** shown as High / Medium / Low instead of a percentage.
  - **Freshness:** an "updated X s ago" line.
  - **Timeline:** every result from the last 10 minutes.
- **History:** every result the app received, saved once and kept for 7 days. You can replay them step by step.
- **Settings:** server address, a **Test connection** button (shows round trip and which endpoints the server offers), connection details, dark mode, clear history.

Each situation looks different on screen, so you always know what you're looking at:

| State | What you see |
|---|---|
| No server set | A prompt to add the address in Settings |
| Server up, nothing classified yet | "Server is up, no window classified yet" |
| Live | Current result + "updated X s ago" |
| Stale | Last result greyed out + "No new window for X s. Capture or model may be stopped." |
| Can't reach server | The reason + **Retry** |

**The app never makes up results.** If the server or the capture pipeline stops, it says so. It does not fill the screen with guesses, and it saves only results it actually received.

## What it can and can't tell you

The system uses one Wi-Fi link (router → ESP32 receiver), one antenna and signal **amplitude** only. That puts limits on any honest reading:

- **No direction or position.** Telling where something is needs several antennas and phase information.
- **No exact distance.** "2.7 / 3.9 / 5.1 m" are positions the model was **trained on in one room**. They aren't measured distances.
- **Same room only.** Models like this lose most of their accuracy in a new room unless they're retrained there. The paper this design follows reports near-chance results when a model is moved between its two test setups.
- **Still people are hard to detect.** Wi-Fi amplitude reacts mostly to movement.
- **Confidence is the model's raw score, not calibrated.** The High / Medium / Low cut-offs (85% / 60%) are provisional.

---

## How it fits the whole system

```mermaid
flowchart LR
  R[Wi-Fi router] -- packets --> E[ESP32 receiver<br/>CSI firmware]
  E -- USB serial, 52×400 frame --> P[Capture script<br/>import.py]
  P -- POST image --> S[Model server<br/>FastAPI + EfficientNetV2-S]
  A[CSI Sense app] -- GET /latest/presence<br/>GET /latest/activity --> S
```

### Related repositories

| Repository | What it is for |
|---|---|
| **CSI Sense** (this repo) | The mobile app. It shows the model server's latest presence and activity results, keeps a history and replays it. |
| [**irocobble/CSI_collection**](https://github.com/irocobble/CSI_collection) | The **sensing side**. It has three parts, listed below. |
| [**CoderSam14/ECS-2**](https://github.com/CoderSam14/ECS-2) | The **models**. Training and evaluation of the two EfficientNetV2-S classifiers, and the FastAPI server (`api.py`) that serves `/predict/*` and the `/latest/*` endpoints this app reads. |
| [**Shanmuk4622/ECS-2-…-website-part-**](https://github.com/Shanmuk4622/ECS-2-Human-Presence-and-Activity-Detection-website-part-) | The project website, with 3D views of the antenna and enclosure. |

**CSI_collection, in more detail.** It is the source of every result the app shows. Its three parts:
- **ESP-IDF firmware** for the ESP32 (`one1.c`), which captures CSI.
- **Python capture script** (`import.py`), which turns each block of 400 packets into a 52 × 400 image and sends it to the model server.
- **Hardware design files**: a custom dual-receiver PCB in KiCad and the biquad antenna parts.

**My contributions to CSI_collection** (open pull requests):
- [#1 Capture robustness](https://github.com/irocobble/CSI_collection/pull/1)
  - Restarts no longer overwrite saved frames, and the raw data is saved alongside each image.
  - The model gets each frame before the Supabase upload, so a slow upload doesn't hold results up.
  - When the model falls behind, the newest frame is sent instead of a backlog.
  - Adds tests. Images are unchanged, so the trained models see the same input.
- [#2 README matches the code](https://github.com/irocobble/CSI_collection/pull/2): corrects how the signal pipeline is described.
- [#3 Link this app](https://github.com/irocobble/CSI_collection/pull/3): explains in that repo how the app connects to the pipeline.

**The pipeline:**
1. The ESP32 records the Wi-Fi channel response as 52 subcarrier values per packet.
2. It sends 400 packets at a time to the PC as one 52 × 400 image.
3. Two EfficientNetV2-S models classify each image: presence (4 classes) and activity (3 classes).
4. The app reads the latest result from each.

---

## Connect the app

1. Start the model server (`api.py` in [CoderSam14/ECS-2](https://github.com/CoderSam14/ECS-2)) and the capture script (`import.py` in [irocobble/CSI_collection](https://github.com/irocobble/CSI_collection)).
2. Put the phone on the same Wi-Fi network as the server PC, or expose the server through an https tunnel such as ngrok.
3. In the app: **Settings → Server address**, e.g. `http://192.168.1.20:5000` → **Test connection** → **Save and connect**.

**What the app expects from the server**

| Endpoint | Response |
|---|---|
| `GET /latest/presence` | `{"class_id": 2, "label": "Presence at 3.9m", "confidence": 0.93, "timestamp": 1765432100.5}`, or `{"message": "No predictions yet"}` |
| `GET /latest/activity` | same shape, e.g. `"label": "Walking"` |
| `GET /latest` *(optional)* | `{"schema": 1, "presence": {…}, "activity": {…}}`. The app uses this automatically if the server offers it, which halves the number of requests. |

**How the app treats results**
- Labels are shown exactly as the server sends them. The one exception: presence class `0` means "no one detected", and activity is then hidden.
- The app polls every 2 s. Each result is saved once, keyed by the server's timestamp.
- A result counts as stale when no new one arrives for about three window lengths (at least 12 s), timed on the phone's clock.
- ngrok's free plan allows 20,000 requests a month. With the two endpoints the app makes about 3,600 requests an hour; with `/latest` about 1,800.

---

## Build and run

Requires the Flutter SDK (developed with Flutter 3.47 / Dart 3.13).

```bash
flutter pub get
flutter run                 # on a connected Android phone or an emulator
flutter analyze
flutter test                # unit and widget tests
flutter test test/screens --update-goldens --run-skipped   # re-render the screenshots
```

**Known issue:** `flutter build apk` fails with Flutter 3.47 because the project's Gradle wrapper (8.12) is older than the required minimum (8.14). Update `android/gradle/wrapper/gradle-wrapper.properties` before building an APK.

## Project structure

```text
lib/
├── main.dart                 # storage setup, providers, polling tied to the saved address
├── app.dart                  # MaterialApp with light and dark themes
└── core/
    ├── config/app_settings.dart      # server address, dark mode (saved on the phone)
    ├── results/                      # reading and storing results
    │   ├── payload_parser.dart       # strict parsing of server responses
    │   ├── results_source.dart       # HTTP; old two endpoints or the combined /latest
    │   ├── results_controller.dart   # polling, de-duplication, live / stale / error
    │   ├── history_store.dart        # saved results (Hive, 7 days, max 5000)
    │   └── confidence.dart, format.dart
    ├── features/live/        # live screen, result readout, timeline
    ├── features/history/     # history list and replay
    ├── features/settings/
    ├── navigation/
    └── theme/tokens.dart     # every colour, light and dark
test/                         # parser, controller, storage, screens, settings
```

---

## Background

The sensing design follows Strohmayer & Kampel, *WiFi CSI-Based Long-Range Through-Wall Human Activity Recognition with the ESP32* (ICVS 2023). It uses an ESP32-S3 with a 2.4 GHz biquad antenna, 52-subcarrier amplitude images of 400 packets, and EfficientNetV2-S. Their dataset: [zenodo.org/records/8021099](https://zenodo.org/records/8021099). Wi-Fi sensing now has its own IEEE standard, [802.11bf](https://standards.ieee.org/ieee/802.11bf/11574/) (2025).

Accuracy figures for this project's own models have not been published yet.

**Privacy.** Wi-Fi sensing needs no camera, but it can still detect people through walls without their knowledge. Use it only where the people being sensed know about it and agree.

## Credits

Mobile app by **Surya Pratik**, part of the ECS-2 project *Human Presence and Activity Detection using Wi-Fi CSI* at VIT-AP. Firmware, hardware, models and website are by the project team (see the repositories above).
