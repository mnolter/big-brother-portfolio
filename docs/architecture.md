# Architecture

Big Brother was designed as a local-first surveillance console where the backend owns camera access and computer vision, while the frontend focuses on operator workflows and real-time visualization.

## Goals

- Keep camera and AI processing local.
- Preserve a clear boundary between video stream, detection metadata and historical events.
- Avoid coupling the first MVP to desktop packaging.
- Prepare the system for a future Windows shell without changing the core backend/frontend contracts.

## Backend Responsibilities

- Discover and manage local camera sources.
- Start and stop streams cleanly.
- Normalize frames for detection modules.
- Run motion detection and optional AI detectors.
- Publish active detections and historical events.
- Expose health, settings, cameras, events and biometric APIs.

## Frontend Responsibilities

- Provide a professional operator console.
- Render MJPEG streams and metadata overlays.
- Persist layout preferences locally.
- Support event review workflows.
- Offer safe configuration surfaces for detection modules.
- Keep biometric enrollment separate from general settings.

## Conceptual Structure

```text
backend/
  app/
    api/          # HTTP and WebSocket endpoints
    cameras/      # Camera sources, discovery and registry
    core/         # Event bus, config and logging
    pipeline/     # Frame processing and detection modules
    services/     # Settings and biometric persistence

frontend/
  src/
    api/          # API clients
    app/          # Application shell and navigation
    components/   # Product modules and UI surfaces
    hooks/        # Event stream and state helpers
    types/        # Shared frontend contracts
```

## Event Model

The system distinguishes between:

- `activeDetections`: short-lived objects drawn over the live video.
- `events`: historical records displayed in the event manager.

This avoids sticky bounding boxes and prevents high-frequency detections from flooding the event history.

## AI Modularity

AI capability is modeled as a set of independent modules:

- Motion detector: always available, no model required.
- General object detector: local YOLO-compatible path.
- Critical object detector: specialized model path for high-risk objects.
- Face recognizer: opt-in biometric module with local persistent embeddings.

Each module can expose status, thresholds, cooldowns and inference cadence independently.

