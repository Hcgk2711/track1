# ANAVANDI AI — Pan-India Offline Camera Bus-Board Reader & Smart Commute Co-Pilot

**Track:** Smart Living  
**Core Stack:** Flutter + Python / On-Device ML (`LiteRT` `.tflite` · `YOLOv8n` · `ML Kit` · `Tesseract` · `SQLite`)

---

## 1. The Problem & Who Has It
Millions of daily public-bus commuters, students, elderly citizens, and inter-state travelers across India face three everyday failures at bus stands and inside moving buses:
1. **Unreadable Regional Bus Boards:** At busy bus stands, state and private buses display destination boards only in local scripts (Kannada, Malayalam, Tamil, Hindi, Marathi, etc.) and depart in 15–30 seconds. Anyone who cannot read the local script—or elderly users with low vision—misses the right bus or boards the wrong one.
2. **Broken Offline & Multi-Leg Discovery:** Highway stretches, rural corridors, and crowded terminals have patchy 4G/5G. Existing map apps fail offline, don't support spoken regional dialects/aliases, and leave riders guessing intermediate stops, multi-bus transfers, and stage fares.
3. **Missed Stops & Fare Confusion:** Tired students and commuters frequently fall asleep on evening buses, struggle to verify conductor thermal stage-fare tickets, or miss stops in the dark when cellular data drops.

---

## 2. The Complete Solution: What ANAVANDI AI Does
ANAVANDI AI turns any Android smartphone into a **100% offline, multilingual smart-transit co-pilot** from boarding to alighting:
- **Zoom-Crop Bus-Board Scanner (10–15m Range):** Point the phone camera at an approaching bus—an on-device detector (`YOLOv8n` `.tflite`) finds and crops the destination board automatically, reads Kannada/Malayalam/Hindi/English text offline, matches it against the local SQLite database, and speaks aloud: *"Bus 500D to Silk Board / Majestic · ~₹25 · Board now."*
- **Offline Voice & Multi-Leg Transfer AI:** Speak messy natural queries (*"Go from Kochi Airport to Alappuzha"* or *"Majestic to Electronic City"*) offline; on-device speech recognition + a 2-hop transfer graph stitches multi-bus connections with exact boarding stops, stage fares, and peak-hour ETA prediction.
- **Zero-Tap Auto-Boarding & Pocket Stop-Wake Alerts:** Uses IMU motion detection to distinguish walking vs. riding inside a bus—auto-starting trip tracking, sleeping heavy GPS until near your stop (keeping battery & temperature low), and firing unmistakable haptic + voice alerts at `1 km`, `500 m`, and `Next Stop`.
- **Conductor Paper Ticket & Fare Verifier:** Snap a thermal bus ticket in 1 second to cross-check the printed stage fare against the offline SQLite `fare_stages` matrix—preventing overcharging for out-of-state travelers.
- **Pluggable City & State Packs:** Standardized `GTFS/RTI -> build_database.py -> SQLite` pack architecture so any Indian city or state RTC (**Bengaluru BMTC, Karnataka KSRTC, Kerala KSRTC, Mumbai BEST, Chennai MTC**) runs offline from the same app.

---

## 3. How the Phone Works Under the Hood (Camera, Voice, Sensors & On-Device AI)
- **Camera (`CameraX` + `YOLOv8n` `.tflite` + `ML Kit` / `Tesseract`):** Auto-crops distant bus boards (`10–15m`), extracts Kannada/Malayalam/Hindi/English text on-device, and verifies conductor paper tickets with zero cloud uploads.
- **Voice (`Microphone` + `sherpa_onnx` / `Vosk` + `TTS`):** Offline speech-to-intent search and large-text spoken turn-by-turn bus directions for low-literacy and elderly commuters.
- **Sensors (`GPS` + `Accelerometer/Gyro IMU` + `Haptics`):** Detects walking vs. moving-bus state (`1D-CNN` `.tflite`) for zero-tap boarding, gates high-accuracy GPS polling to save battery/thermals, and fires haptic destination alarms.
- **On-Device AI & Storage (`Python LiteRT` + `SQLite`):** Quantized fuzzy route-board ranker, peak-hour ETA regressor, and pre-indexed SQLite city packs built from GTFS/RTI schedules (`build_database.py` -> `anavandi.db`).

```text
[CameraX 10-15m] ─▶ [YOLOv8n Crop .tflite] ─▶ [Multi-Script OCR] ─▶ [Fuzzy Route Ranker .tflite] ─▶ [Voice/TTS Output]
                                                                               ▲
[Mic Voice]      ─▶ [Offline ASR (sherpa_onnx)] ─▶ [Intent & 2-Hop Transfer] ──┼──▶ [Local SQLite City Packs]
                                                                               ▼
[IMU + GPS]      ─▶ [Bus-Motion 1D-CNN] ────────▶ [Adaptive Geofence Wake-Up] ─▶ [Haptic + Spoken Stop Alert]
```

---

## 4. Implementation Status & Architecture Roadmap
- **Completed Offline Data & Core Pilot (`v1.3.0` in this repo):**
  - Validated the `JSON/GTFS -> build_database.py -> SQLite -> sql.js` pipeline across **31 stops, 32 routes, 129 route-stop links, 49 fare stage pairs, 43 aliases, and 25 place entities** (`Pilot Pack #1`).
  - Built the offline PWA baseline (`index.html`, `app.js`, `database.html`, `evaluate.html`) with English/Malayalam/Hindi UI, Large Text (`Aa`) accessibility, nearby GPS stop finder, and 3-stage Journey Mode alerts.
- **Native Mobile AI Build (Flutter + Python `.tflite`):**
  1. **Native Flutter Android App** with `sqflite` supporting pluggable **Bengaluru BMTC / Karnataka KSRTC** (`Pack #2`) + **Kerala KSRTC** (`Pack #1`), scaling to `3,000+` stops per pack.
  2. **Zoom-Crop Multi-Script Bus-Board Reader:** `YOLOv8n` `.tflite` cropper + Kannada/Malayalam/Hindi/English offline OCR + Python fuzzy route matcher.
  3. **2-Hop Multi-Leg Transfer Graph + ETA Regressor:** Eliminates single-route dead ends across city hubs.
  4. **Zero-Tap IMU Auto-Boarding & Paper Ticket Verifier:** Motion `1D-CNN` for battery-cool adaptive GPS polling and conductor ticket stage-fare validation.
  5. **Peer-to-Peer Bus Beacon (Stretch):** Offline BLE `"Bus Approaching"` beacon (`Nearby Connections`) so onboard riders passively notify waiting commuters at upcoming stops without bus-mounted GPS hardware.

---

## 5. Repository Structure
- `README.md` — Complete ANAVANDI AI concept, architecture, and build plan
- `ARCHITECTURE.md` — Detailed database, routing, and offline capability notes
- `build_database.py`, `extract_gtfs.py` — Python GTFS/JSON-to-SQLite city-pack builders
- `index.html`, `app.js`, `style.css`, `sw.js`, `manifest.json` — Offline-first transit UI & Journey Tracker baseline
- `database.html`, `evaluate.html`, `debug.html` — SQLite WASM query console & evaluation diagnostics
