# 03 — Computer vision on a factory floor

## Context

I built an operator interface for a manufacturing bay with 34 waste containers. Operators needed to know at a glance how full each container was, and to be warned before one overflowed.

## The problem

Fill level was checked by walking the bay. Cameras existed, but nothing turned their video into state the interface could use. The interface also had to run on the plant floor, next to the machines, not in a cloud region.

## Constraints

On-premises deployment. Live RTSP cameras (Reolink TrackMix P760). No cloud inference. The interface had to stay responsive while video was being processed.

## The decision

I put inference inside the application process rather than behind a separate service: OpenCV for frame handling, an ONNX Runtime model running locally, FastAPI for the API, MQTT over Mosquitto for device and sensor messages, and Server-Sent Events to push state to the browser without polling. SQLite in WAL mode for local state. ntfy for alerts. Docker and Podman Compose as three services.

## Why in-process inference

One process to deploy, no network hop between the frame and the model, and no second service to keep alive on a machine nobody administers.

## How it was verified

21 pytest files, including model parity tests that compare the exported ONNX model against the reference implementation, and contract tests for the API.

## What it cost

The model is coupled to the application version: a model change is a redeploy. On a plant machine that is acceptable, because deploys are infrequent and controlled. In a system with frequent model iteration it would not be.

**Stack:** Python · FastAPI · ONNX Runtime · OpenCV · MQTT · SSE · SQLite · Docker · Podman
