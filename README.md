# WINGMAN

**An AI-powered autonomous companion drone.**

WINGMAN is a personal engineering project to design and build an intelligent drone that can understand its operator, track a selected subject, and assist with capturing video.

The idea is to go beyond a conventional camera drone. I want to combine computer vision, embedded computing, mechanical design and autonomous aviation into one working system.

The long-term goal is a drone that can act as an intelligent cameraman: understand simple instructions, maintain awareness of its subject, make sensible camera-framing decisions and operate within clearly defined safety constraints.

This repository is where I document the design, development, experiments and engineering decisions behind it.

---

## What I am building

The project is organised around these main capabilities:

| Subsystem | Intended functionality |
|---|---|
| Perception | Detect people and understand visual surroundings |
| Recognition | Recognise an enrolled user with their consent |
| Tracking | Maintain a track of a selected subject |
| Voice | Interpret a defined set of voice commands |
| Cinematography | Evaluate framing and make camera suggestions |
| Diagnostics | Monitor system status and performance |
| Core | Coordinate software modules and manage system state |
| Hardware | Original aircraft design, electronics and sensor integration |
| Firmware | Embedded-system development and integration |

These are development objectives. They should not be interpreted as completed features.

## Engineering approach

I intend to develop and validate the software components before integrating them into the physical aircraft.

The main areas of work are:

- Computer vision and object detection.
- Subject tracking and identity association.
- Speech recognition and command interpretation.
- Camera composition and visual analysis.
- Embedded computing and sensor integration.
- Mechanical design and CAD.
- Aircraft systems integration and testing.

Technology choices will be made based on actual performance, hardware limitations, power consumption, weight and cost.

## Planned development

1. Define system requirements and architecture.
2. Develop the original aircraft design and component layout.
3. Prototype the computer-vision and tracking systems.
4. Develop voice interaction and cinematography logic.
5. Design the electronics and embedded architecture.
6. Integrate and test the complete system.
7. Validate the aircraft through controlled testing.

The exact implementation and development order may change as engineering constraints become clearer.

## Repository structure

- `docs/` — Requirements, architecture, safety and engineering documentation.
- `software/` — Perception, tracking, recognition, voice and other software modules.
- `dashboard/` — User interface and system monitoring.
- `hardware/` — CAD, electronics and mechanical design.
- `firmware/` — Embedded software.
- `tests/` — Software and integration tests.
- `benchmarks/` — Performance measurements.
- `media/` — Original sketches, build photographs and demonstrations.
- `releases/` — Release notes and milestones.
- `bom.csv` — Bill of materials.

## Safety and privacy

The aircraft's safety systems must remain independent of experimental AI features.

The design will account for manual override, communication failures, operating limitations and controlled testing.

User recognition and recording will be designed around consent and privacy. Recognition confidence must be evaluated rather than assumed.

## Current status

**Stage: Initial design and planning.**

The aircraft has not yet been built. Hardware specifications, component selections and performance targets will be established through the design process.

This repository will be updated as actual work is completed.

## Licensing

Software is intended to be released under the MIT License.

Hardware design files will have separately specified licensing terms.

---

**Project:** WINGMAN  
**Focus:** AI · Computer Vision · Robotics · Embedded Systems · Aerospace
