
# WINGMAN — System Architecture

## 1. Purpose

This document describes the proposed software and hardware architecture of WINGMAN.

The architecture separates visual perception, user interaction, cinematography, diagnostics and aircraft systems into distinct subsystems.

The objective is to make the system modular, testable and suitable for eventual onboard integration.

This is an initial architecture. Interfaces and hardware allocations will be refined as implementation and component selection progress.

## 2. Architectural Overview

WINGMAN is divided into five major layers:

1. Input and sensing.
2. Perception and interpretation.
3. Task management and decision-making.
4. Application and aircraft interfaces.
5. Monitoring and diagnostics.

The AI application layer and flight-safety layer have separate responsibilities.

## 3. High-Level Data Flow

```text
                  HUMAN OPERATOR
                        |
              Voice / User Interface
                        |
                        v
               INTERACTION LAYER
                        |
                Command Interpreter
                        |
                        v
+------------------------------------------+
|              WINGMAN CORE                |
|                                          |
|  Task Manager / State Manager / Events   |
+------------------------------------------+
             |                    |
             v                    v
      PERCEPTION ENGINE     CINEMATIC ENGINE
             |                    |
       Camera Input          Composition
       Detection             Analysis
       Recognition           Shot Evaluation
       Tracking              Recording Logic
             |                    |
             +---------+----------+
                       |
                       v
                TASK OUTPUTS
                       |
             Validated Interface
                       |
                       v
              AIRCRAFT SYSTEMS
                       |
             Independent Safety
             and Flight Control

       DIAGNOSTICS MONITOR ALL LAYERS
```

## 4. Input and Sensing Layer

This layer receives information from the physical environment and operator.

Potential inputs include:

- Camera frames.
- Microphone audio.
- Aircraft telemetry.
- Position and navigation information.
- Inertial sensor measurements.
- Battery and power information.

Each input should have a documented format, timestamp and validity status where applicable.

## 5. Perception Engine

The perception engine processes visual information and generates structured observations.

### 5.1 Detection

Identifies objects and people within camera frames.

Possible outputs:

- Detection class.
- Bounding-box coordinates.
- Confidence score.
- Frame identifier.

### 5.2 Recognition

Associates a detected person with an enrolled user when the available evidence is sufficient.

Recognition results must include uncertainty information.

### 5.3 Tracking

Maintains subject identity and position across successive frames.

Tracking should be treated separately from recognition because a visual track can persist without repeatedly performing identity recognition.

### 5.4 Environmental Understanding

Explores scene classification, object awareness and spatial information.

Perception outputs are observations, not guaranteed measurements of aircraft position or obstacle distance.

## 6. Interaction Layer

The interaction layer receives user commands and provides system feedback.

Its responsibilities include:

- Speech-to-text processing.
- Command classification.
- Parameter extraction.
- Task validation.
- User confirmation where necessary.
- Feedback generation.

Commands should be converted into structured internal representations rather than passed directly to aircraft systems.

## 7. Cinematic Intelligence Engine

This subsystem evaluates camera imagery and recording objectives.

Its responsibilities include:

- Subject position analysis.
- Composition evaluation.
- Framing assessment.
- Motion-aware visual analysis.
- Recording quality evaluation.
- Camera-assistance recommendations.

The engine should consider the selected subject, recording objective and current visual context.

Cinematic decisions must remain subordinate to aircraft safety constraints.

## 8. WINGMAN Core

The core coordinates software subsystems.

Its responsibilities include:

- Task lifecycle management.
- System-state management.
- Event handling.
- Module coordination.
- Configuration management.
- Error reporting.

Subsystems should communicate through documented interfaces with clearly defined input and output formats.

## 9. Aircraft Interface and Safety Separation

Aircraft systems must remain separated from experimental application intelligence.

The proposed integration includes:

- A validated flight-control system.
- An independent safety and override mechanism.
- Documented communication interfaces.
- Aircraft-state monitoring.
- Defined handling of unavailable or invalid data.

The intelligence layer may generate high-level application requests, but must not directly bypass flight-controller safety constraints.

The flight system remains responsible for validated aircraft control and its own safety behaviour.

## 10. Hardware Architecture

The physical system is expected to include:

- An original aircraft structure.
- Camera and sensing hardware.
- Onboard computing.
- Communication hardware.
- Power distribution and monitoring.
- A validated flight-control system.
- Appropriate mechanical mounting and protection.

Final hardware allocation will depend on mass, power, thermal, computing and cost analysis.

## 11. Software Deployment

The software architecture should support development and testing outside the aircraft.

Initial development can use recorded camera input and stationary camera experiments.

Later integration will evaluate which functions need onboard execution and which can operate through other supported computing resources.

Time-critical perception and safety-related functions must not depend on unreliable external connectivity.

## 12. Diagnostics and Observability

The diagnostics subsystem should monitor:

- Module availability.
- Processing rate.
- Processing latency.
- Input validity.
- Detection and tracking confidence.
- Communication status.
- Relevant system events.

Diagnostic records should use timestamps and consistent severity levels.

## 13. Failure Handling

The system should explicitly handle:

- Camera input loss.
- Tracking failure.
- Uncertain recognition.
- Unsupported voice commands.
- Processing overload.
- Communication interruptions.
- Invalid or unavailable telemetry.

A failed subsystem should report its state rather than silently returning misleading results.

## 14. Architecture Evolution

The architecture will be refined as actual implementation decisions are made.

Changes to major subsystem boundaries, communication interfaces or safety separation should be documented in `DESIGN_DECISIONS.md`.

---

**Document:** System Architecture  
**Project:** WINGMAN  
**Status:** Proposed architecture
