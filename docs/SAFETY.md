# WINGMAN — Safety Engineering

## 1. Purpose

This document establishes the initial safety principles for WINGMAN.

WINGMAN combines experimental artificial intelligence with an aerial platform. Its design must account for the possibility of software errors, sensor failures, communication interruptions and unexpected environmental conditions.

Safety must take priority over tracking performance, cinematography and convenience.

This document is an initial safety framework, not a certification or proof that the aircraft is safe to operate.

## 2. Fundamental Safety Principles

The following principles guide the project:

1. Flight safety takes priority over application-level intelligence.
2. Experimental AI must not bypass validated flight-control safeguards.
3. Manual intervention must remain available.
4. Uncertain sensor information must not be treated as reliable information.
5. Failures should be detected and reported.
6. Testing must progress from controlled environments to more demanding conditions only when justified.
7. Aircraft operation must comply with applicable regulations and restrictions.

## 3. Separation of Safety-Critical Systems

WINGMAN will distinguish between:

### Application Intelligence

Includes:

- Person detection.
- User recognition.
- Subject tracking.
- Voice interaction.
- Cinematography decisions.
- Environmental perception experiments.

### Aircraft Safety and Flight Systems

Includes:

- Validated flight-control functions.
- Aircraft-state monitoring.
- Manual override.
- Safety-related monitoring.
- Defined failure responses.

Experimental application software must not directly override the aircraft's validated safety mechanisms.

## 4. Initial Hazard Register

The following table identifies hazards requiring further engineering assessment.

| ID | Hazard | Potential consequence | Design consideration |
|---|---|---|---|
| HAZ-001 | Loss of visual subject tracking | Incorrect subject association | Explicit tracking-loss state |
| HAZ-002 | Incorrect user recognition | Wrong person selected | Confidence checks and confirmation |
| HAZ-003 | Camera failure | Loss of visual information | Input validity monitoring |
| HAZ-004 | Communication interruption | Loss of operator connection | Defined aircraft-level response |
| HAZ-005 | Battery or power abnormality | System malfunction | Independent power monitoring |
| HAZ-006 | Computing overload | Delayed or unavailable application functions | Resource monitoring |
| HAZ-007 | Invalid sensor information | Incorrect environmental interpretation | Sensor validity checks |
| HAZ-008 | AI software malfunction | Unintended application behaviour | Isolation and fault reporting |
| HAZ-009 | Mechanical failure | Loss of aircraft integrity | Structural inspection and validation |
| HAZ-010 | Unexpected operating environment | Increased operational risk | Defined operating limitations |

This is an initial hazard list. Severity, likelihood and risk acceptability must be evaluated through a documented assessment before aircraft operation.

## 5. Perception Uncertainty

Computer-vision outputs are estimates and can be incorrect.

The system must account for:

- False detections.
- Missed detections.
- Recognition uncertainty.
- Temporary occlusion.
- Tracking identity changes.
- Poor lighting.
- Motion blur.
- Camera obstruction.

Uncertain perception results must not be treated as verified aircraft-state information.

## 6. Manual Intervention

The aircraft design must preserve an appropriate means of operator intervention.

Manual intervention must remain independent of experimental voice and vision features.

The final override implementation and operating procedures will be selected as part of the validated aircraft-system design.

## 7. Communication and Computing Failures

The system must account for:

- Loss of application communication.
- Loss of operator communication.
- Unavailable computing resources.
- Software crashes.
- Invalid telemetry.
- Processing delays.

Aircraft-level failure handling must be defined and validated independently of experimental application behaviour.

## 8. Testing Philosophy

Testing must be conducted progressively.

### Software Testing

- Recorded-video perception experiments.
- Tracking reliability tests.
- Voice-command tests.
- Software failure and recovery tests.
- Performance and resource measurements.

### Stationary Hardware Testing

- Electronics integration checks.
- Power-system verification.
- Sensor availability checks.
- Thermal and computing observations.
- Diagnostic verification.

### Aircraft-Level Validation

Physical aircraft testing must follow applicable regulations, approved design constraints and suitable supervision.

No autonomous operation should be attempted merely because an individual software subsystem performs successfully in isolation.

## 9. Privacy-Related Safety

The aircraft's camera and recognition capabilities introduce privacy considerations.

The design must include:

- Consent-based enrollment.
- Clear recording indication.
- Appropriate access controls.
- Avoidance of unnecessary biometric data collection.
- Data deletion provisions.

## 10. Regulatory Considerations

Aircraft design and operation must account for applicable aviation requirements, including relevant Indian DGCA regulations and restrictions.

The project must not assume that a particular aircraft mass or autonomous capability automatically makes an operation legally permissible.

Applicable operating permissions and restrictions must be checked before physical testing.

## 11. Future Safety Documentation

As development progresses, this document should be expanded with:

- Formal hazard analysis.
- Risk assessments.
- Verification records.
- Aircraft operating limitations.
- Inspection records.
- Failure-response documentation.
- Test results.

---

**Document:** Safety Engineering  
**Project:** WINGMAN  
**Status:** Initial safety framework
