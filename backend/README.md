# Drishti Setu Backend

Python services for a crowd-monitoring and volunteer-coordination prototype. See the [project overview](../README.md) for the Flutter application and overall scope.

## Responsibilities

- Detect people in a camera stream with YOLOv8.
- Group detection centres into hotspots with DBSCAN.
- Expose status, SOS and volunteer-assignment HTTP endpoints.
- Store alerts and volunteer locations in memory for the demo.

## Setup

From `backend/`, create and activate a Python virtual environment, then:

```sh
python -m pip install -r requirements.txt
uvicorn main_api:app --reload --port 8000
```

Open `http://localhost:8000/docs`.

## Standalone camera demonstration

In the same environment:

```sh
python camera_worker.py
```

The default source is webcam 0. A video file, camera index or RTSP URL can be supplied as an argument. The detector loads `yolov8n.pt`, which may require an initial download. Press **q** to close the preview.

## Important integration detail

The camera worker updates a thread-safe `SharedStats` instance in its own process. The API imports `camera_worker.stats` but does not start `run_worker()`.

Starting the camera and API as separate commands creates separate memory spaces. That setup demonstrates the two components independently; it does **not** deliver live camera statistics to the API. A shared-process worker lifecycle or an explicit IPC/database/message transport is needed to connect them.

## Endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/status` | Counts from local camera stats and unresolved alerts |
| GET | `/hotspots` | Hotspots from local camera stats |
| POST | `/sos` | Record location, issue type and language |
| GET | `/alerts/active` | Recent unresolved alerts within 30 minutes |
| POST | `/volunteer/location` | Update a volunteer position |
| GET | `/volunteers/active` | Volunteers updated within five minutes |
| POST | `/volunteer/assign` | Associate a volunteer with an alert |

## Source guide

| File | Responsibility |
| --- | --- |
| [main_api.py](main_api.py) | Routes, request models and in-memory records |
| [camera_worker.py](camera_worker.py) | Capture loop, preview and shared statistics |
| [detector.py](detector.py) | YOLO model loading and person detection |
| [clustering.py](clustering.py) | DBSCAN hotspot computation |
| [requirements.txt](requirements.txt) | Python dependencies |

## Development boundaries

Records reset when the API process restarts. Authentication, durable storage and a completed camera-to-API integration are not implemented here. The wildcard CORS configuration is for development and needs review before deployment.

Next checks should cover request validation, alert expiry, volunteer assignment and worker lifecycle behaviour.
