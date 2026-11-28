# 05 — Developing for a robot you can only borrow

## Context

A warehouse needed a humanoid robot to pick items and carry them to a basket. The robot was a Unitree G1.

Its navigation stack was owned by another team: ROS 2 Jazzy with Nav2, locomotion, sensors, safety. None of that was part of this application.

The robot itself was available for a few hours, a few times a month.

## The problem

You cannot build an application against hardware that is not there.

Waiting for access turns a six-week job into a six-month one, and the robot team is blocked on you the moment you need something from them.

## The decision

Three things, in this order.

First, a port with four adapters: `sim`, `mock`, `http` and `sdk`. The same service runs against a simulated robot with no configuration, against a mock, against an HTTP gateway and against the vendor SDK.

```mermaid
flowchart TB
    C[Application core] --> P[Robot gateway port]
    P --> S[sim]
    P --> M[mock]
    P --> H[http]
    P --> D[sdk]
    C --> O[Order scheduler<br/>priority, aging, battery]
```

Second, a MuJoCo simulation of the G1's locomotion running locally on the workstation's RTX GPU, so the pickup flows could be exercised with something that moves like the real machine instead of a static stub.

Third, a contract and a test double for the ROS 2 sidecar. The navigation side belonged to the robot team, so instead of integrating, the boundary was written down and a double was deployed that behaves like the real sidecar. When the real node lands, the application does not change.

## Why it is built this way

The bottleneck was never code. It was access.

Each of the three pieces removes a different kind of waiting: the adapters remove the dependency on hardware, the simulation removes the dependency on the real kinematics, and the contract removes the dependency on the other team's schedule.

## What the application does

It shows the warehouse plan with the robot live, using UWB anchors (Sewio) for position and to delimit the pickup zone. Inside the zone the robot identifies the pallet and the item by QR code, MBOM or material reference.

Orders are scheduled with priority and aging so nothing starves, with a battery policy that sends the robot to the charger below 25 % and resumes it at 80 %, and closest-pick as the tie-break.

Python, FastAPI, Pydantic 2, WebSockets, 43 endpoints, 51 test files.

## What it cost

A simulator is not a robot. MuJoCo gets the kinematics right and the friction, latency and failure modes wrong, so the first real sessions always break assumptions the simulation never questioned.

And the contract work is invisible: nobody thanks you for a test double, but the day the real node arrives it is the difference between a day of work and a month.

The handover was honest about where it stopped. The contract and the double for the ROS 2 sidecar were built and deployed; the ROS 2 node itself was not yet written, because that side belonged to the robot team.

**Stack:** Python · FastAPI · ROS 2 · Nav2 · UWB · MuJoCo · WebSockets · Pydantic
