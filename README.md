# SpotCheck

**Know which library seats are in use—using computer vision and live updates.**

SpotCheck is a prototype for detecting library-seat occupancy from video. A Python computer-vision process estimates seat states, publishes changes through Redis Streams, and a Node.js API persists them in MariaDB and broadcasts updates to a small React frontend.

## Live Demo

> **Not deployed yet.** The repository contains no live deployment URL. Run the application locally using the instructions below.

The repository includes sample CV input footage at [`cv-service/test_video.mp4`](cv-service/test_video.mp4). It is input footage, not a screen recording of the application.

<details>
<summary>Adding a video, GIF, or application screenshots</summary>

To add a YouTube demo, replace `YOUR_VIDEO_ID` with the ID of your video:

```markdown
[![Watch the SpotCheck demo](https://img.youtube.com/vi/YOUR_VIDEO_ID/0.jpg)](https://www.youtube.com/watch?v=YOUR_VIDEO_ID)
```

For a GIF or screenshot, first add the media file to the repository, then replace the angle-bracketed placeholder with its relative path:

```markdown
![SpotCheck demo walkthrough](<relative-path-to-demo.gif>)
![Seat status view](<relative-path-to-screenshot.png>)
```

</details>

## Contents

- [Project overview](#project-overview)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Architecture and workflow](#architecture-and-workflow)
- [Project structure](#project-structure)
- [Installation and setup](#installation-and-setup)
- [Running the project](#running-the-project)
- [Usage guide](#usage-guide)
- [Screenshots and sample media](#screenshots-and-sample-media)
- [Future enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)
- [Author and contact](#author-and-contact)

## Project overview

Finding an available seat in a busy study space can be inconvenient. SpotCheck explores an automated way to estimate seat availability from video and make changes visible to connected clients.

The current prototype is configured for one camera (`CAM_01`) and five library seats (`A01`–`A05`). It processes a bundled video rather than connecting to a physical camera. The value of the prototype is its end-to-end event flow: visual detections are associated with configured seat regions, filtered over time, stored as state changes, and pushed to the frontend in real time.

## Features

- **Person and chair detection:** Uses the bundled YOLOv8n model through Ultralytics and OpenCV to detect objects in sampled video frames.
- **Seat association:** Assigns detected people to fixed seat regions using a weighted score based on distance, overlap with a detected chair, and whether the person's bottom-center point falls inside the region.
- **Temporal state smoothing:** Requires a person to be detected continuously for 5 seconds before marking a seat `OCCUPIED`; after 3 seconds without detection, an occupied seat becomes `AVAILABLE`.
- **Change-based event publishing:** Publishes seat state changes to the Redis Stream `seat_occupancy_events`.
- **Persistent state and history:** The backend updates a seat and inserts its corresponding history event in a single database transaction.
- **Live frontend updates:** The React app fetches the initial seat list over HTTP and applies subsequent `seat_update` Socket.IO events.
- **Seat-history endpoint:** Provides an HTTP endpoint to retrieve recorded state changes for a seat.
- **Database health endpoint:** Provides a lightweight API check for MariaDB connectivity.
- **Annotated local preview:** The CV process draws seat regions, labels, person boxes, and chair boxes on the video preview.

The camera ID, seat regions, and video path are currently configured in code; this is not yet a multi-camera management interface.

## Tech stack

| Area | Technologies |
| --- | --- |
| Frontend | React 19, Vite, Axios, Socket.IO Client |
| Backend | Node.js, Express 5, Socket.IO |
| Database | MariaDB, Prisma ORM |
| Computer vision / ML | Python, Ultralytics YOLOv8n, OpenCV, NumPy |
| Event transport | Redis Streams (`redis` Python client and Node.js Redis client) |
| Developer tools | npm, Prisma migrations |

<p>
  <img alt="React" src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black">
  <img alt="Vite" src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-runtime-339933?logo=nodedotjs&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white">
  <img alt="MariaDB" src="https://img.shields.io/badge/MariaDB-database-003545?logo=mariadb&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-Streams-DC382D?logo=redis&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-computer%20vision-3776AB?logo=python&logoColor=white">
  <img alt="OpenCV" src="https://img.shields.io/badge/OpenCV-video%20processing-5C3EE8?logo=opencv&logoColor=white">
  <img alt="Ultralytics" src="https://img.shields.io/badge/Ultralytics-YOLOv8n-111F68">
</p>

## Architecture and workflow

```mermaid
flowchart LR
    V["Sample video<br/>cv-service/test_video.mp4"] --> CV["Python CV process<br/>OpenCV + YOLOv8n"]
    CV --> M["Seat mapping<br/>fixed ROIs + weighted score"]
    M --> S["Temporal smoothing<br/>5 s occupy / 3 s release"]
    S --> E["State-change events"]
    E --> R[("Redis Stream<br/>seat_occupancy_events")]
    R --> B["Node.js backend<br/>Redis consumer"]
    B --> DB[("MariaDB<br/>current seats + event history")]
    DB --> API["REST API"]
    B --> WS["Socket.IO<br/>seat_update"]
    API --> UI["React frontend"]
    WS --> UI
```

1. The CV process reads the bundled video and runs object detection every two seconds.
2. Person detections are scored against the configured seat regions, using person-to-seat distance, chair overlap, and region containment.
3. The temporal smoother confirms occupancy or vacancy only after the configured continuous-detection interval.
4. The event generator publishes only state changes to Redis Streams. It records the initial observed state internally, without publishing an initial event.
5. The backend consumer resolves the camera and seat, stores the new state and a history row in one transaction, emits `seat_update`, and acknowledges the Redis message after successful processing.
6. The frontend loads the current seat list from the REST API and updates matching seats when it receives Socket.IO events.

The CV process and backend expect Redis at `localhost:6379`. The backend expects MariaDB connection details through `DATABASE_URL`. The frontend and backend URLs and CORS origin are currently fixed to local development addresses in the source.

## Project structure

```text
.
├── backend/
│   ├── config/
│   │   ├── prisma.js                # Prisma client using the MariaDB adapter
│   │   └── socket.js                # Shared Socket.IO instance
│   ├── controllers/
│   │   └── seatController.js        # Seat list and history handlers
│   ├── prisma/
│   │   ├── migrations/              # Initial MariaDB schema migration
│   │   ├── schema.prisma            # Camera, Seat, and SeatEvent models
│   │   └── seed.js                  # CAM_01 and seats A01–A05
│   ├── routes/
│   │   └── seatRoutes.js            # Seat API routes
│   ├── services/
│   │   └── redisConsumer.js         # Redis consumer and persistence flow
│   ├── package.json
│   └── server.js                    # Express and Socket.IO server
├── cv-service/
│   ├── detector.py                  # YOLO object-detection wrapper
│   ├── main.py                      # Video processing and CV pipeline
│   ├── occupancy_events.py          # State-change event generation
│   ├── redis_stream.py              # Redis Stream producer
│   ├── seat_mapper.py               # Detection-to-seat scoring
│   ├── temporal_smoother.py         # Occupancy/vacancy time thresholds
│   ├── benchmark_fps.py             # Video inference and seat-mapping benchmark
│   ├── benchmark_yolo.py            # CUDA availability probe
│   ├── requirements.txt             # Ultralytics, OpenCV, and NumPy
│   ├── test.jpg                     # Included sample scene image
│   ├── test_video.mp4               # Video consumed by main.py
│   └── yolov8n.pt                   # YOLOv8n model weights
├── database/                        # Present but contains no tracked database files
├── frontend/
│   ├── public/                      # Favicon and icon assets
│   ├── src/
│   │   ├── assets/                  # Frontend assets
│   │   ├── App.jsx                  # Seat list and live update listener
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
└── .gitignore
```

## Installation and setup

### Prerequisites

- Node.js and npm versions compatible with the dependencies in the frontend and backend lockfiles.
- Python 3 and pip, in an environment compatible with Ultralytics and OpenCV.
- A running MariaDB instance.
- A running Redis server reachable at `localhost:6379`.

No Docker Compose configuration is included. Start or provision MariaDB and Redis separately before running the services.

### 1. Clone the repository

```bash
git clone https://github.com/tanu-ved-shakya/spotcheck.git
cd spotcheck
```

### 2. Configure the backend database connection

Create `backend/.env` with a MariaDB connection URL. The following is a template only; replace the placeholders with your local database credentials:

```dotenv
DATABASE_URL="mysql://USER:PASSWORD@localhost:3306/spotcheck"
```

Create the `spotcheck` database in MariaDB before applying the migration. If a password contains URL-reserved characters, URL-encode them in the connection string.

For a reusable, secret-free template, you can create `backend/.env.example`:

```dotenv
DATABASE_URL="mysql://USER:PASSWORD@localhost:3306/spotcheck"
```

Copy that template to `backend/.env` and set your own credentials. The repository does not currently include an `.env.example` file; its `.gitignore` allows `.env.example` templates but ignores populated `.env` files. Do not commit the populated `.env` file.

### 3. Install backend dependencies and prepare the database

```bash
cd backend
npm ci
npx prisma generate
npx prisma migrate deploy
node prisma/seed.js
```

The seed script creates camera `CAM_01` and seats `A01`–`A05`. It is safe to run again for these records: it uses upserts.

### 4. Install computer-vision dependencies

From the repository root:

```bash
cd cv-service
python -m venv .venv
```

Activate the environment:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install the declared requirements and the Redis Python client:

```bash
python -m pip install -r requirements.txt
python -m pip install redis
```

`redis` is imported by `redis_stream.py` but is not currently listed in `requirements.txt`, so install it separately as shown.

## Running the project

Start MariaDB and Redis first. Run each application component in a separate terminal, from the indicated directory.

### Backend

From `backend/`:

```bash
node server.js
```

The API and Socket.IO server listen on `http://localhost:3000`. On startup, the backend also connects to Redis and begins consuming occupancy events.

### Frontend

From `frontend/`:

```bash
npm ci
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). The backend CORS policy currently allows this development origin, so keep the frontend on port `5173`.

### Computer-vision video processor

From `cv-service/`, with its virtual environment activated:

```bash
python main.py
```

The script opens `test_video.mp4`, displays an annotated OpenCV window, and publishes state changes to Redis. Press **Q** in the preview window to stop. The script processes one frame every two seconds; it does not connect to a physical camera.

## Usage guide

1. Start MariaDB and Redis.
2. Configure `backend/.env`, apply the Prisma migration, and seed the camera and seats.
3. Start the backend and confirm its database connection using `http://localhost:3000/api/health`.
4. Start the frontend and open `http://localhost:5173` to see the current seat states.
5. Start `python main.py` from `cv-service/`. Watch the annotated video preview as occupancy events are detected and sent through Redis.
6. Observe the frontend update when the backend persists and broadcasts a seat state change.
7. To inspect recorded changes, request the seat-history endpoint, for example `http://localhost:3000/api/seats/A01/history`.

### HTTP API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/health` | Checks the backend's MariaDB connection |
| `GET` | `/api/seats` | Returns seat IDs, current states, ROIs, and camera IDs |
| `GET` | `/api/seats/:seatId/history` | Returns recorded events for the requested seat ID |

The history endpoint is available through the API; the current frontend does not display history.

## Screenshots and sample media

No application UI screenshots or demo recording are included. The following image is a sample library scene from the repository, not a screenshot of the SpotCheck interface:

![Sample library scene image included with the CV assets; not an application screenshot](cv-service/test.jpg)

The CV preview is rendered live by OpenCV when `python main.py` is running. See the [Live Demo section](#live-demo) for instructions to add a captured walkthrough or interface screenshots.

## Future enhancements

These are possible next steps, not features currently implemented:

- Allow camera/video sources, camera IDs, seat regions, and occupancy thresholds to be configured outside source code.
- Add an interactive interface for defining and calibrating seat regions.
- Build out the frontend with a seat map, occupancy summaries, camera connectivity status, and a history view.
- Make frontend/backend URLs and Redis connection settings environment-configurable for deployment.
- Add automated tests for seat mapping, temporal smoothing, event handling, and API responses.
- Add a deployment guide and container orchestration for the application services.

## Contributing

Contributions are welcome. To propose a change:

1. Fork the repository and create a focused feature or fix branch.
2. Keep changes scoped to the issue and follow the existing patterns in the relevant service.
3. Run the frontend checks for frontend changes:

   ```bash
   cd frontend
   npm run lint
   npm run build
   ```

4. Describe the behavior changed and the checks you ran in your pull request.

There is no repository-wide automated test suite configured at this time.

## License

There is no root-level `LICENSE` file in the repository. `backend/package.json` declares the `ISC` license for the backend package, but that does not establish a project-wide license. Add a root license file before redistributing the repository under a specific license.

## Author and contact

Author contact details are not specified in the repository. Replace these placeholders with the project's preferred contact links:

- **GitHub:** [YOUR_GITHUB_USERNAME](https://github.com/YOUR_GITHUB_USERNAME)
- **LinkedIn:** [YOUR_LINKEDIN_PROFILE](https://www.linkedin.com/in/YOUR_LINKEDIN_PROFILE/)
- **Email:** [your.email@example.com](mailto:your.email@example.com)
