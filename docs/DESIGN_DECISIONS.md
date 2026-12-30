# Engineering Design Decisions

## 1. Purpose

This document records important engineering decisions made during the development of WINGMAN.

It exists to preserve the reasoning behind the design, explain why particular approaches were selected and make future changes easier to evaluate.

Decisions recorded here should reflect actual project choices. Proposed decisions must be clearly distinguished from confirmed implementation details.

## 2. Decision Status

Each decision will use one of the following statuses:

- **Proposed:** An approach currently under consideration.
- **Accepted:** An approach selected for development.
- **Implemented:** The decision has been reflected in the actual system.
- **Superseded:** A newer decision has replaced it.
- **Rejected:** The approach was considered but not selected.

## 3. Design Decision Records

### ADR-001: Separate Cinematography Intelligence from Flight Safety

**Status:** Accepted

**Context:**

WINGMAN needs intelligent subject tracking, camera movement and cinematic planning. These functions may use AI and computer vision, which can produce uncertain or incorrect outputs.

Aircraft stability and safety require predictable, validated behaviour.

**Decision:**

Maintain a strict separation between cinematography intelligence and aircraft safety systems.

The AI cinematography layer may request high-level actions through a validated interface, but it must not bypass flight-controller safety mechanisms.

**Alternatives considered:**

- Allowing the AI system to directly control all aircraft behaviour.
- Combining cinematography and flight-control logic into one decision-making component.

**Reasoning:**

Separating these responsibilities limits the consequences of AI errors and makes testing and fault isolation easier.

**Consequences:**

- A clearly defined interface is required between the AI system and aircraft systems.
- Flight safety must remain functional when AI features fail.
- Integration testing must verify that unsafe requests are rejected.

---

### ADR-002: Develop One Integrated Aircraft

**Status:** Accepted

**Context:**

WINGMAN is intended to be a capable autonomous companion and cinematography drone.

Developing multiple independent aircraft would increase mechanical, electronic and software complexity.

**Decision:**

The initial project will focus on one integrated aircraft rather than a swarm or a collection of separate prototypes.

**Alternatives considered:**

- Developing multiple smaller drones.
- Building separate aircraft for individual features.
- Designing a general-purpose multi-aircraft platform.

**Reasoning:**

A single aircraft allows development effort to be concentrated on perception, interaction, cinematography, hardware integration and reliable autonomous operation.

**Consequences:**

- The design must balance computing capability, endurance, payload and aircraft size.
- Features must be prioritised according to available resources.
- Swarm functionality is outside the initial project scope.

---

### ADR-003: Use an Established Flight-Control Architecture

**Status:** Accepted

**Context:**

WINGMAN requires autonomous aircraft behaviour alongside AI-driven interaction and cinematography.

Developing a complete flight controller from scratch would introduce significant engineering and validation work unrelated to the project's main differentiating capabilities.

**Decision:**

Evaluate established flight-control hardware and software architectures for the aircraft.

The final selection will be based on compatibility, documentation, reliability, integration requirements and project constraints.

**Alternatives considered:**

- Developing a flight controller entirely from scratch.
- Using an established flight-control architecture and building WINGMAN's higher-level intelligence around it.

**Reasoning:**

Using a validated flight-control foundation allows development effort to focus on the companion-drone intelligence while retaining a separate aircraft-control layer.

**Consequences:**

- The selected flight controller must expose a suitable interface.
- Compatibility with onboard computing and sensors must be verified.
- Safety-related configuration and testing remain necessary.

---

### ADR-004: Keep Privacy in the Initial Architecture

**Status:** Accepted

**Context:**

The intended system may use cameras, microphones and user recognition.

Adding privacy controls only after these systems are developed could result in unnecessary data collection and difficult architectural changes.

**Decision:**

Privacy requirements will be considered during the design of perception, recognition, recording and data-storage systems.

**Alternatives considered:**

- Adding privacy controls after the main functionality is complete.
- Including data minimisation, consent and user control in the initial design.

**Reasoning:**

Privacy decisions affect data flows, storage requirements, system interfaces and user interaction.

**Consequences:**

- Recognition must be consent-based.
- Personal data should not be retained unnecessarily.
- Recording and recognition need clear user controls.

---

### ADR-005: Validate Hardware Before Finalising Specifications

**Status:** Accepted

**Context:**

Aircraft components must work together within constraints involving weight, power consumption, thermal performance, cost and physical dimensions.

Selecting components based only on advertised specifications could result in an unsuitable design.

**Decision:**

Component selection and final hardware specifications will be based on compatibility checks, datasheets, calculations and practical validation.

**Alternatives considered:**

- Selecting components primarily on price or advertised performance.
- Evaluating components against the requirements of the complete aircraft.

**Reasoning:**

A component that performs well individually may still be unsuitable for the integrated aircraft.

**Consequences:**

- The bill of materials will be updated as selections are verified.
- Weight and power budgets must be maintained.
- Major component choices must be documented.

---

## 4. Future Decision Records

Additional records should be created when important choices are made concerning:

- Aircraft configuration and propulsion.
- Flight-controller selection.
- Onboard computing platform.
- Camera and sensor selection.
- Communication architecture.
- Battery and power-distribution design.
- Recognition and tracking methods.
- Voice-processing architecture.
- Cinematography planning.
- Data storage and security.
- Simulation and development tools.
- Manufacturing and material selection.

## 5. Decision Review

A decision should be reviewed when:

- New test results contradict its assumptions.
- Hardware or software constraints change.
- A safety or privacy concern is discovered.
- A better-supported alternative becomes available.
- Integration reveals unexpected limitations.

When a decision is replaced, preserve the original record and mark it as superseded. Document the new decision separately.

## 6. Current Status

The decisions in this document establish the initial engineering direction of WINGMAN.

They do not imply that hardware components, software frameworks or final aircraft specifications have already been selected or implemented.
