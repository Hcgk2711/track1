# ANAVANDI AI — Pan-India Offline Camera Bus-Board Reader & Smart Commute Co-Pilot

**Track:** Smart Living  
**Round 2 & Final Stack:** Flutter + Python / On-Device ML (`LiteRT` `.tflite` / `YOLOv8n` / `ML Kit` / `Tesseract` / `SQLite`)  
**Early Concept Pilot (Dataset #1 — Kerala KSRTC):** https://track1-pearl.vercel.app (SQLite Explorer: https://track1-pearl.vercel.app/database.html)

> **Note for Evaluators:** This repository currently holds the **early pre-Cup offline web/SQLite data & UX pilot (`v1.3.0`)** built to validate GTFS/RTI ingestion (`JSON/GTFS -> build_database.py -> SQLite -> sql.js`) and GPS stop alerts. During **Round 2 (Dec 16–20)** and the **Grand Finale (Dec 26–27, Bengaluru)**, we will build the **native Flutter + Python on-device AI Android application** detailed below.

---

## 1. The Problem & Who Has It
Millions of daily public-bus commuters, students, elderly citizens, and out-of-state travelers across India face three everyday failures at bus stands and inside moving buses:
1. **Unreadable Regional Bus Boards:** At busy bus stands, state and private buses display destination boards only in local scripts (Kannada, Malayalam, Tamil, Hindi, Marathi, etc.) and depart in 15–30 seconds. Anyone who cannot read the local script—or elderly users with low vision—misses the right bus or boards the wrong one.
2. **Broken Offline & Multi-Leg Discovery:** Highway stretches, rural corridors, and crowded terminals have patchy 4G/5G. Existing map apps fail offline, don't support spoken regional dialects/aliases, and leave riders guessing intermediate stops, multi-bus transfers, and stage fares.
3. **Missed Stops & Fare Confusion:** Tired students and commuters frequently fall asleep on evening buses, struggle to verify conductor thermal stage-fare tickets, or miss stops in the dark when cellular data drops.

---

## 2. What ANAVANDI AI Does
ANAVANDI AI turns any Android smartphone into a **100% offline, multilingual smart-transit co-pilot** that works from boarding to alighting:
- **Zoom-Crop Bus-Board Scanner (10–15m Range):** Point the phone camera at an approaching bus—a lightweight on-device detector (`YOLOv8n` `.tflite`) finds and crops the destination board automatically, reads Kannada/Malayalam/Hindi/English text offline, matches it against the local SQLite database, and speaks aloud: *"Bus 500D to Silk Board / Majestic · ~₹25 · Board now."*
- **Offline Voice & Multi-Leg Transfer AI:** Speak messy natural queries (*"Go from Kochi Airport to Alappuzha"* or local landmark aliases) offline; on-device voice intent + 2-hop transfer graph stitches multi-bus connections with exact boarding stops, stage fares, and peak-hour ETA prediction.
- **Zero-Tap Auto-Boarding & Pocket Stop-Wake Alerts:** Uses IMU motion detection to distinguish walking vs. riding inside a bus—auto-starting trip tracking, sleeping GPS until near your stop (battery & heat cool), and firing unmistakable haptic + voice alerts at `1 km`, `500 m`, and `Next Stop`.
- **Conductor Paper Ticket & Fare Verifier:** Snap a thermal bus ticket in 1 second to cross-check the printed stage fare against the offline SQLite `fare_stages` matrix—preventing overcharging for out-of-state travelers.
- **Pluggable City & State Packs (Architecture):** Uses a standardized `GTFS/RTI -> build_database.py -> SQLite` pack format so any Indian city or state RTC (**Bengaluru BMTC, Karnataka KSRTC, Kerala KSRTC, Mumbai BEST, Chennai MTC**) works seamlessly offline from the same app.

---

## 3. What the Phone Does (Camera, Voice, Sensors & On-Device AI)
- **Camera (`CameraX` + `YOLOv8n` `.tflite` + `ML Kit` / `Tesseract`):** Auto-crops distant bus boards (`10–15m`), extracts Kannada/Malayalam/Hindi/English text on-device, and verifies conductor paper tickets with zero cloud uploads.
- **Voice (`Microphone` + `sherpa_onnx` / `Vosk` + `TTS`):** Offline speech-to-intent search and large-text spoken turn-by-turn bus directions for low-literacy and elderly commuters.
- **Sensors (`GPS` + `Accelerometer/Gyro IMU` + `Haptics`):** Detects walking vs. moving-bus state (`1D-CNN` `.tflite`) for zero-tap boarding, gates high-accuracy GPS polling to save battery/thermals, and fires haptic destination alarms.
- **On-Device AI & Storage (`Python LiteRT` + `SQLite`):** Quantized fuzzy route-board ranker, peak-hour ETA regressor, and pre-indexed SQLite city packs built from GTFS/RTI schedules (`build_database.py` -> `anavandi.db`).

---

## 4. What We Have Done So Far (Early Pilot) vs. Round 2 Build Plan

### Early Validation Already Demonstrated (This Repo / `track1-pearl.vercel.app`)
To prove the data pipeline before building native on-device ML, we validated **Pilot Pack #1 (Central Kerala)** covering **31 stops, 32 routes, 129 route-stop links, 49 fare stage pairs, 43 aliases, and 25 hierarchical entities** (`v1.3.0`), featuring:
- English / Malayalam / Hindi onboarding & large-text (`Aa`) accessibility mode
- GPS *"Where am I?"* nearby stop finder with walking estimates
- Stage-based fare estimation and live Journey Mode destination alerts
- Working `JSON/GTFS -> build_database.py -> SQLite -> sql.js` client-side SQL pipeline (`database.html`)

### What We Will Build During Round 2 (Dec 16–20) & Final (Dec 26–27 in Bengaluru on iQOO 16)
1. **Native Flutter + Python/ML Android App** built cleanly for the Cup with real on-device ML.
2. **Bengaluru BMTC / Karnataka KSRTC Pack #2 + Zoom-Crop Multi-Script Bus-Board OCR:** `YOLOv8n` `.tflite` board cropper + **Kannada, Malayalam, Hindi & English** offline OCR (`ML Kit` + `Tesseract`) + Python fuzzy route ranker—ready to demo live on Bengaluru buses at the Finale.
3. **Multi-Leg Transfer Graph + ETA Regressor:** Solves indirect multi-bus journeys offline across any loaded city SQLite pack (`3,000+` stops scale).
4. **Zero-Tap IMU Auto-Boarding & Ticket Fare Verifier:** Bus-motion `1D-CNN` + adaptive GPS gating for minimal HackTracker battery/heat, plus instant conductor paper-ticket fare checking against `fare_stages`.
5. **Finale Stretch (Dec 26–27):** Optional **Offline P2P "Bus Approaching" BLE Beacon** (`Nearby Connections`) so riders on a bus passively alert waiting commuters at upcoming stops without bus-company GPS hardware.

---

## 5. Early Pilot Files in This Repo
- `index.html`, `app.js`, `style.css`, `sw.js`, `manifest.json` — Offline-first PWA pilot UI & Journey Tracker
- `build_database.py`, `extract_gtfs.py` — Python GTFS/JSON-to-SQLite pack builder
- `database.html`, `evaluate.html`, `debug.html` — In-browser SQLite WASM explorer & diagnostics
- `ARCHITECTURE.md` — Pilot architecture notes
