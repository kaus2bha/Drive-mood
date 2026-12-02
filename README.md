# Drive Mood - A Driver Safety & Fleet Monitoring System

A real-time computer vision system that detects driver drowsiness at the edge and streams safety incidents to a centralised fleet management backend.

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![OpenCV](https://img.shields.io/badge/OpenCV-4.x-green.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-teal.svg)
![MediaPipe](https://img.shields.io/badge/MediaPipe-FaceMesh-orange.svg)

---

## Overview

Commercial fleet accidents are frequently caused by micro-sleeps and driver fatigue. This project implements a two-tier **Driver Monitoring System (DMS)**:

1. **In-Vehicle Edge Monitor:** Runs locally on a dashboard-mounted camera (Laptop, Raspberry Pi, or Jetson) to track 468 facial landmarks at 30 FPS and compute the **Eye Aspect Ratio (EAR)** in real time.
2. **Fleet Management Backend:** A lightweight FastAPI server that ingests JSON alert payloads over HTTP/4G and logs incidents to a database for fleet-wide monitoring.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Vehicle ["In-Vehicle Edge Device"]
        CAM[Dashboard / IR Camera] --> CV[OpenCV Video Capture]
        CV --> MP[MediaPipe Face Mesh]
        MP --> EAR[EAR Calculator & Frame Counter]
        EAR -->|EAR < 0.25 for 35+ frames| ALARM[Local Audio / Visual Alert]
        EAR -->|Async Thread + Cooldown| HTTP[HTTP POST Client]
    end

    subgraph Cloud ["Fleet Backend Server"]
        HTTP -->|JSON Payload over 4G/Wi-Fi| API[FastAPI Ingestion API]
        API --> DB[(SQLite / PostgreSQL)]
        DB --> DASH[Fleet Analytics Dashboard]
    end
```

### How Detection Works
Instead of triggering on normal blinks, the system measures the **Eye Aspect Ratio (EAR)** using 6 landmarks per eye:

$$\text{EAR} = \frac{\Vert{}p_2 - p_6\Vert{} + \Vert{}p_3 - p_5\Vert{}}{2 \Vert{}p_1 - p_4\Vert{}}$$

* **Eyes Open:** EAR stays relatively constant (~0.28 – 0.35).
* **Eyes Closed:** EAR drops below `0.25`.
* **Alert Trigger:** If EAR remains below the threshold for `35` consecutive frames (~1.2 seconds at 30 FPS), a drowsiness event is triggered and dispatched asynchronously so network latency never blocks the camera feed.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Computer Vision** | OpenCV, MediaPipe Face Mesh, NumPy |
| **Backend API** | FastAPI, Uvicorn, Pydantic |
| **Database** | SQLite (upgradeable to PostgreSQL) |
| **Networking** | Python `requests` + `threading` |

---

## Project Structure

```text
drive_mood/
├── edge/                        # Runs inside the vehicle
│   ├── detector.py              # EAR (eyes), MAR (yawn), and Head Pose math
│   ├── alarm.py                 # Non-blocking audio alert handler
│   ├── sync_client.py           # Sends alerts + local SQLite offline queue
│   └── main.py                  # OpenCV camera loop tying it together
├── backend/                     # Runs on the cloud server
│   ├── server.py                # FastAPI endpoints
│   ├── database.py              # SQLite / PostgreSQL models & queries
│   └── schemas.py               # Pydantic validation models
├── dashboard/                   # Fleet manager UI
│   └── app.py                   # Streamlit live monitoring dashboard
├── assets/
│   └── alarm.wav                # In-cabin alert sound
├── .env.example                 # Template for VEHICLE_ID, API_URL, thresholds
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Getting Started

### 1. Clone the Repository
```bash
git clone [https://github.com/](https://github.com/)<your-username>/drive-mood.git
cd drive-mood
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```
*(Dependencies: `opencv-python`, `mediapipe`, `numpy`, `requests`, `fastapi`, `uvicorn`)*

### 3. Run the System
Start the **Fleet Backend** in Terminal 1:
```bash
uvicorn fleet_server:app --reload
```

Start the **Edge Monitor** in Terminal 2:
```bash
python edge_monitor.py
```
Press `q` in the video window to exit.

---

## API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/alerts` | Logs a new drowsiness or distraction event from a vehicle |
| `GET` | `/api/alerts` | Retrieves the latest 50 fleet safety incidents |

**Sample Payload (`POST /api/alerts`):**
```json
{
  "driver_id": "DRV-104",
  "vehicle_id": "MH-31-AB-1234",
  "event_type": "DROWSINESS",
  "ear_score": 0.184,
  "timestamp": "2026-12-02 19:15:00"
}
```

---

## Roadmap

- [ ] Real-time EAR-based drowsiness detection
- [ ] Asynchronous alert dispatch with cooldown
- [ ] FastAPI + SQLite incident logging backend
- [ ] Head-pose estimation (`cv2.solvePnP`) for phone/distraction detection
- [ ] Local audio alarm (`pygame.mixer`) for in-cabin alerts
- [ ] Offline SQLite queue for highway network dropouts
- [ ] Live Streamlit fleet monitoring dashboard
---

## Author

##### Kaustubh Mali

##### Computer Science Graduate | AI Engineering & LLM Applications

##### LinkedIn: https://www.linkedin.com/in/kaustubhmali30
