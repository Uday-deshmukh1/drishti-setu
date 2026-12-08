# Drishti Setu

A Flutter and Python prototype for crowd monitoring and volunteer-assisted incident coordination during the Pandharpur Wari pilgrimage.

**Project context:** Varithon · Team Vortex.

## The problem

Large gatherings create two connected coordination challenges: spotting concentrated crowds and connecting a reported incident with nearby volunteers. Drishti Setu explores a shared workflow combining crowd observations, location-based SOS reports and a volunteer dashboard.

## Components and current status

| Component | Present in the repository |
| --- | --- |
| Flutter application | Role/language selection, pilgrim and staff screens, camera preview and dashboards |
| Python camera worker | YOLOv8 person detection and DBSCAN hotspot clustering |
| FastAPI service | Status, hotspots, SOS alerts, volunteer locations and assignment routes |
| Storage | In-memory alert and volunteer collections |
| On-device detection | Placeholder service; `detect()` currently returns an empty list |

**Integration boundary:** running the camera worker and API in separate terminals does not share their Python memory. The API imports a stats object but does not start the camera worker. Live camera-to-dashboard statistics require an explicit shared-process integration or inter-process storage/transport.

## Tech stack

- **App:** Flutter, Dart, HTTP, Geolocator, Flutter Map, text-to-speech and chart/camera packages.
- **API:** Python, FastAPI, Uvicorn and Pydantic.
- **Computer vision:** Ultralytics YOLOv8, OpenCV, NumPy and scikit-learn DBSCAN.

## Run locally

Clone the repository:

```sh
git clone https://github.com/Uday-deshmukh1/drishti-setu.git
cd drishti-setu
```

### Backend API

Create and activate a Python virtual environment, then:

```sh
cd backend
python -m pip install -r requirements.txt
uvicorn main_api:app --reload --port 8000
```

Open `http://localhost:8000/docs` for the API explorer.

### Standalone camera demonstration

From `backend/` with the environment active:

```sh
python camera_worker.py
```

Webcam 0 is the default. Pass a video path or RTSP URL as an argument to use another source. The detector loads `yolov8n.pt`; the first run may need network access to obtain the weights. Press **q** to exit the camera window.

This demonstrates detection independently; it does not automatically update the separately running API.

### Flutter application

Use Flutter with a Dart SDK compatible with `^3.12.0`, as declared in `pubspec.yaml`. From the repository root:

```sh
flutter pub get
flutter run
```

[lib/api_service.dart](lib/api_service.dart) currently targets `http://10.0.2.2:8000` for an Android emulator. Configure a reachable backend URL for another target. A physical device requires deliberate network exposure of the development API and the relevant camera/location permissions.

## Repository guide

| Path | Responsibility |
| --- | --- |
| [lib/](lib/) | Flutter screens and services |
| [backend/main_api.py](backend/main_api.py) | HTTP routes and in-memory stores |
| [backend/camera_worker.py](backend/camera_worker.py) | Capture loop and local statistics |
| [backend/detector.py](backend/detector.py) | Person detections |
| [backend/clustering.py](backend/clustering.py) | Hotspot grouping |
| [backend/README.md](backend/README.md) | Backend setup and endpoint reference |
| [assets/labels.txt](assets/labels.txt) | Detection labels |
| [test/](test/) | Flutter test directory |

## Engineering focus and next steps

The key challenge is connecting vision output, asynchronous mobile requests and volunteer updates without confusing independent processes with shared state.

Next steps are camera/API integration, durable storage, staff authentication, completion of mobile inference and end-to-end testing. The current repository is a development prototype, not an operational emergency-response system.

## License

See [LICENSE](LICENSE).
