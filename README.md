# Big Brother

**Local-first intelligent surveillance console for Windows.**

Big Brother is a desktop-oriented web application prototype for operating local cameras, reviewing security events, configuring detection modules and exploring on-device AI workflows. The project was designed as a professional MVP with a FastAPI vision backend, a React/TypeScript control console and a roadmap toward a packaged Windows desktop app.

This public branch is a recruiter-friendly portfolio version. It intentionally contains product documentation, architecture notes and synthetic screenshots, not the private implementation source code.

## Product Highlights

- Local camera console with multi-view layouts.
- FastAPI backend prepared for camera capture, MJPEG streaming and WebSocket events.
- React + TypeScript frontend optimized for daily security operations.
- Configurable detection modules: motion, person/object detection, critical object detection and biometric recognition.
- Event manager with filters, review states and high-priority alert handling.
- Region-of-interest configuration for fine-tuning detection zones.
- Local-only biometric module concept with persistent embeddings and no cloud dependency.
- Windows-first roadmap with Tauri shell and Python sidecar.

## Screenshots

### Operational Home

![Operational home](assets/screenshots/home-dashboard.svg)

### Multi-Camera Live View

![Multi-camera live view](assets/screenshots/live-cameras.svg)

### Event Manager

![Event manager](assets/screenshots/event-manager.svg)

### Biometric Module

![Biometric module](assets/screenshots/biometrics.svg)

## Architecture Overview

```mermaid
flowchart LR
  Camera["USB / future RTSP cameras"] --> Backend["FastAPI Vision Backend"]
  Backend --> Pipeline["Frame Pipeline"]
  Pipeline --> Motion["Motion Detection"]
  Pipeline --> AI["Local AI Engines"]
  Pipeline --> Events["Event Bus"]
  Events --> WS["WebSocket Metadata"]
  Backend --> MJPEG["MJPEG Stream"]
  WS --> Frontend["React Operations Console"]
  MJPEG --> Frontend
  Frontend --> Operator["Security Operator"]
  Settings["Local Settings"] --> Backend
  Faces["Local SQLite Biometrics"] --> Backend
```

## Tech Stack

| Area | Technologies |
| --- | --- |
| Backend | Python, FastAPI, OpenCV, NumPy, Pydantic |
| Streaming | MJPEG for video, WebSocket for events |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| AI path | Ultralytics YOLO, OpenVINO-ready architecture, optional biometric module |
| Persistence | Local JSON settings and SQLite for biometric metadata |
| Desktop roadmap | Tauri v2 with Python sidecar |

## Modules

| Module | Purpose |
| --- | --- |
| Home | Operational overview, system status and quick access to core workflows. |
| Cameras | Multi-camera visualization with saved layouts, focus mode and live overlays. |
| Events | Searchable event history with severity/type/camera filters and review states. |
| Configuration | Detection presets, ROI tuning, module toggles and local AI settings. |
| Recordings | UI-ready module for future local recording playback. |
| Biometrics | Opt-in person registry and live recognition workflow using local data only. |

## Detection Strategy

The product separates real-time overlays from historical events:

- Active detections are short-lived visual states rendered over the video feed.
- Events are durable records shown in the event manager.
- Motion detection includes persistence, cooldown and minimum-area controls to avoid noisy alert storms.
- Object detection can run at a lower inference rate to preserve CPU.
- Critical detections can use a specialized model path without blocking the general detector.

## Privacy and Responsible AI

The intended product design is local-first:

- No cloud processing required.
- No default recording.
- Biometric recognition is opt-in and separated from general configuration.
- Original face photos are not stored by default.
- No age, gender, emotion, race, ethnicity or other sensitive attribute inference.
- Sensitive operational data is excluded from this public branch.

## What This Public Branch Shows

- Product thinking and user workflow.
- UI/UX direction for a professional operations console.
- Modular architecture for camera, AI and event systems.
- Security-conscious handling of biometric and surveillance features.
- Roadmap and implementation structure without exposing private code.

## Roadmap

- Package as a Windows desktop app with Tauri.
- Add RTSP/ONVIF camera support.
- Add configurable local recording and playback.
- Improve critical object detection with specialized models.
- Add OpenVINO acceleration for Intel hardware.
- Expand behavior analysis with pose and temporal reasoning.
- Add deployment-grade audit trails and operator permissions.

## Repository Note

This branch is intentionally documentation-only. Full source code can be discussed privately in a technical interview or shared under a suitable access agreement.

