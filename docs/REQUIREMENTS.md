# WINGMAN — System Requirements

## 1. Purpose

This document defines the functional and non-functional requirements for WINGMAN.

Requirements will guide software development, aircraft design, component selection, integration and testing.

Each requirement should be verifiable through inspection, analysis, demonstration or testing.

Requirements may be revised as technical constraints and prototype results become available.

## 2. Requirement Classification

- Functional: What the system must do.
- Performance: How well a function must operate.
- Hardware: Physical and electrical requirements.
- Safety: Conditions necessary for safe operation.
- Privacy: Requirements governing user data and recording.
- Maintainability: Requirements supporting future development.

## 3. Functional Requirements

### 3.1 Visual Perception

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| VIS-001 | The system shall process camera frames. | High | Demonstration |
| VIS-002 | The system shall detect people in supported camera input. | High | Testing |
| VIS-003 | The system shall report detection confidence. | High | Inspection |
| VIS-004 | The system shall support object detection experiments. | Medium | Testing |
| VIS-005 | The system shall report perception processing performance. | High | Measurement |

### 3.2 User Recognition

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| REC-001 | The system shall support voluntary user enrollment. | High | Demonstration |
| REC-002 | The system shall distinguish recognition from ordinary person detection. | High | Testing |
| REC-003 | The system shall account for uncertain recognition results. | High | Testing |
| REC-004 | The system shall support deletion of enrolled user data. | High | Inspection |

### 3.3 Subject Tracking

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| TRK-001 | The system shall maintain a subject track across successive frames. | High | Testing |
| TRK-002 | The system shall maintain a track identifier. | High | Inspection |
| TRK-003 | The system shall report tracking confidence or status. | High | Testing |
| TRK-004 | The system shall identify temporary tracking loss. | High | Testing |
| TRK-005 | The system shall avoid silently treating a different person as the selected subject. | High | Testing |

### 3.4 Voice Interaction

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| VOI-001 | The system shall accept supported voice commands. | High | Demonstration |
| VOI-002 | The system shall convert recognised commands into structured tasks. | High | Testing |
| VOI-003 | The system shall identify unsupported or uncertain commands. | High | Testing |
| VOI-004 | The system shall provide feedback on accepted commands. | Medium | Demonstration |

### 3.5 Cinematography

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| CIN-001 | The system shall evaluate subject position within a camera frame. | High | Testing |
| CIN-002 | The system shall analyse framing and composition. | High | Demonstration |
| CIN-003 | The system shall identify potential framing problems. | Medium | Testing |
| CIN-004 | The system shall support configurable composition preferences. | Medium | Demonstration |
| CIN-005 | The system shall evaluate recording quality using measurable criteria. | Medium | Testing |

### 3.6 Diagnostics

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| DIA-001 | The system shall report subsystem status. | High | Inspection |
| DIA-002 | The system shall measure processing performance. | High | Testing |
| DIA-003 | The system shall record relevant diagnostic events. | Medium | Inspection |
| DIA-004 | The system shall identify unavailable or failed software components. | High | Testing |

## 4. Aircraft and Hardware Requirements

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| HW-001 | The aircraft shall have an original documented mechanical design. | High | Design review |
| HW-002 | The design shall include a component-level mass estimate. | High | Analysis |
| HW-003 | The electrical architecture shall account for voltage and current requirements. | High | Analysis |
| HW-004 | The onboard computing architecture shall be documented. | High | Inspection |
| HW-005 | The design shall account for heat dissipation and component accessibility. | Medium | Analysis |
| HW-006 | The aircraft shall include a documented sensor and electronics layout. | High | Inspection |
| HW-007 | The system shall use a validated flight-control architecture. | High | Design review |
| HW-008 | The design shall include a documented power budget. | High | Analysis |

## 5. Safety Requirements

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| SAF-001 | Experimental AI features shall not bypass validated flight-safety mechanisms. | Critical | Design review |
| SAF-002 | The aircraft shall provide an appropriate manual override mechanism. | Critical | Inspection and testing |
| SAF-003 | Communication failures shall have defined handling behaviour. | Critical | Controlled testing |
| SAF-004 | Uncertain perception results shall not be treated as reliable aircraft-state information. | Critical | Analysis |
| SAF-005 | Testing shall follow applicable aviation regulations and operating limitations. | Critical | Review |

## 6. Privacy Requirements

| ID | Requirement | Priority | Verification |
|---|---|---|---|
| PRI-001 | User enrollment shall require consent. | High | Demonstration |
| PRI-002 | Enrolled biometric information shall be protected. | High | Inspection |
| PRI-003 | Users shall be able to remove their enrollment data. | High | Demonstration |
| PRI-004 | Recording behaviour shall be clearly indicated. | High | Demonstration |
| PRI-005 | Unnecessary personal data collection shall be avoided. | High | Review |

## 7. Non-Functional Requirements

### Performance

- Perception processing should be evaluated in frames per second.
- Processing latency should be measured.
- Detection and tracking reliability should be quantified.
- Memory and computing resource consumption should be monitored.

### Reliability

- Subsystem failures should be identifiable.
- Uncertain states should be explicitly represented.
- Software components should be testable independently.
- Integration failures should not silently produce misleading system status.

### Maintainability

- Modules should have clearly defined responsibilities.
- Configuration should be separated from implementation where practical.
- Dependencies should be documented.
- Important design decisions should be recorded.

### Portability

- Software should be developed with consideration for eventual embedded deployment.
- Hardware-specific dependencies should be isolated behind suitable interfaces.

## 8. Performance Targets

Numerical targets will be established after baseline experiments and hardware evaluation.

The following measurements are planned:

| Measurement | Unit |
|---|---|
| Detection performance | Precision and recall |
| Tracking reliability | ID switches and tracking duration |
| Processing speed | FPS |
| End-to-end latency | Milliseconds |
| Recognition performance | False acceptance and rejection rates |
| Voice recognition | Command accuracy |
| Power consumption | Watts |
| Aircraft mass | Grams |
| Flight-system reliability | Documented test outcomes |

No performance target should be presented as achieved without supporting evidence.

## 9. Requirement Management

Requirements will be reviewed as the project develops.

Changes should be documented with their reasoning and effects on related subsystems.

Each requirement should eventually have a corresponding implementation reference and verification result.

---

**Document:** System Requirements  
**Project:** WINGMAN  
**Status:** Initial requirements definition
