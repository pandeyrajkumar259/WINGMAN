# Testing and Validation Strategy

## 1. Purpose

WINGMAN combines software, computer vision, embedded electronics, mechanical components and an aircraft flight system.

Testing must establish that individual components work correctly and that the complete system behaves reliably under expected operating conditions.

This document defines the initial testing and validation strategy. It does not claim that any tests have already been performed.

## 2. Testing Principles

The testing process will follow these principles:

- Test individual components before integrating them.
- Validate safety-critical behaviour independently of cinematography features.
- Reproduce failures wherever possible instead of relying only on successful demonstrations.
- Record test conditions, software versions and hardware configurations.
- Use measurable acceptance criteria rather than subjective impressions.
- Repeat tests to identify inconsistent behaviour.
- Progress from simulation and bench testing to controlled physical testing.
- Never use an unvalidated AI feature as a substitute for established flight-control mechanisms.

## 3. Software Testing

Software components will be tested independently before being integrated into the main system.

### 3.1 Unit Testing

Unit tests will cover individual functions and modules.

Potential test areas include:

- Input validation.
- Sensor-data processing.
- Object-detection outputs.
- Recognition confidence handling.
- Subject-tracking calculations.
- Voice-command parsing.
- Cinematic framing calculations.
- System-state transitions.
- Error handling and recovery.

Each module should have tests for normal inputs, invalid inputs and boundary conditions.

### 3.2 Integration Testing

Integration tests will examine communication between subsystems.

Examples include:

- Camera input to visual perception.
- Perception output to subject tracking.
- Voice commands to the interaction layer.
- Tracking information to cinematic planning.
- Cinematic requests to the aircraft interface.
- Diagnostics across software and hardware components.

Integration testing must verify that failures in one subsystem do not silently produce unsafe behaviour elsewhere.

### 3.3 Performance Testing

Performance testing will evaluate:

- Processing latency.
- Frame-processing rate.
- Memory consumption.
- CPU and accelerator utilisation.
- Thermal behaviour.
- Communication latency.
- Resource usage during simultaneous tasks.

Performance targets will be established after selecting the onboard computing hardware and obtaining initial baseline measurements.

## 4. Computer Vision Testing

Computer-vision performance must be evaluated under different environmental conditions.

Testing should include:

- Different lighting conditions.
- Subject movement at different speeds.
- Partial subject occlusion.
- Background clutter.
- Different camera angles.
- Motion blur.
- Changes in subject distance.
- Multiple people in the camera view.

Recognition and tracking must be evaluated separately.

A recognition failure must not automatically cause the system to select another person as the intended user.

The system should be able to report uncertainty and enter a safe fallback state when visual information is insufficient.

## 5. Voice Interaction Testing

Voice interaction should be evaluated for:

- Correct command interpretation.
- Incorrect or incomplete commands.
- Background noise.
- Different speaking distances.
- Delayed responses.
- Repeated commands.
- Conflicting commands.
- Commands that request unsupported behaviour.

Commands must be validated before execution.

A misunderstood command must not result in an unintended aircraft movement.

## 6. Cinematography Testing

The cinematography system should be evaluated independently from aircraft stability and safety.

Testing areas include:

- Subject positioning within the frame.
- Subject visibility during movement.
- Camera orientation.
- Framing consistency.
- Smoothness of camera movement.
- Shot-transition behaviour.
- Tracking continuity.
- Response to changing subject direction.

Cinematic quality should be assessed using both measurable properties and recorded visual results.

A visually attractive shot must never take priority over safe aircraft operation.

## 7. Electronics and Hardware Testing

Hardware testing will begin with individual components and gradually move towards complete subsystem integration.

Potential test areas include:

- Power-distribution stability.
- Voltage and current measurements.
- Connector integrity.
- Sensor communication.
- Camera operation.
- Onboard computer stability.
- Thermal performance.
- Electrical noise and interference.
- Battery monitoring.
- Motor and actuator response.

Electrical tests should be performed using appropriate equipment and within component ratings.

Components must be checked for abnormal heating, unstable operation and unexpected power consumption.

## 8. Mechanical and Structural Testing

The mechanical system must be evaluated for:

- Structural integrity.
- Component mounting.
- Vibration.
- Fastener retention.
- Propulsion-system mounting.
- Camera mounting stability.
- Cable routing and strain relief.
- Thermal and environmental exposure.

Mechanical testing should progress from individual parts to assembled structures.

Any structural modification must be followed by appropriate inspection and validation.

## 9. Aircraft and Flight-System Testing

Aircraft testing requires a staged approach.

The proposed progression is:

1. Review the aircraft design and identify hazards.
2. Validate electrical and mechanical subsystems on the bench.
3. Test software interfaces using simulated aircraft data.
4. Verify sensor readings and flight-system communication.
5. Validate safety behaviour and manual intervention mechanisms.
6. Conduct controlled tests in an appropriate environment.
7. Expand the operating envelope only after previous tests pass.

Flight-control behaviour must be validated independently of the AI cinematography system.

Testing must account for:

- Loss of communication.
- Low battery conditions.
- Invalid or unavailable sensor data.
- Computing-system failure.
- Unexpected system resets.
- Loss of subject tracking.
- Manual override.
- Abnormal aircraft behaviour.

No autonomous flight test should be conducted until the aircraft, operating environment and applicable regulatory requirements have been reviewed.

## 10. Simulation and Bench Testing

Simulation and bench testing will be used to identify problems before physical flight testing.

Simulation may be used for:

- Aircraft-state testing.
- Sensor-data replay.
- Software-interface validation.
- Navigation and tracking scenarios.
- Failure-condition testing.
- Cinematography behaviour.
- Performance evaluation.

Bench testing will be used to validate real hardware without requiring flight.

Simulation results must not be treated as proof that the physical aircraft is safe.

## 11. System-Level Testing

After individual subsystems pass their initial tests, integrated testing will evaluate the complete WINGMAN system.

The following interactions require particular attention:

- Camera perception while other computing tasks are running.
- Subject tracking during changing environmental conditions.
- Voice commands during active tracking.
- Cinematic planning under processing constraints.
- Diagnostics during communication interruptions.
- Safe behaviour when perception or AI components become unavailable.

The system must preserve aircraft safety even when the cinematography or interaction systems fail.

## 12. Test Records

Important tests should be documented with:

- Test ID.
- Test objective.
- Hardware configuration.
- Software version or commit.
- Test environment.
- Procedure.
- Expected result.
- Actual result.
- Pass or fail status.
- Observed issues.
- Corrective actions.

A failed test should remain documented even after the issue is fixed.

## 13. Acceptance Criteria

Each subsystem must have defined acceptance criteria before being considered validated.

Acceptance criteria should be based on:

- Functional correctness.
- Reliability.
- Performance.
- Safety requirements.
- Repeatability.
- Environmental conditions.
- Known limitations.

Numerical performance targets will be added once baseline measurements and hardware specifications are available.

## 14. Current Status

This document defines the proposed testing strategy.

No physical aircraft tests, flight tests or system-level validation have been completed at this stage.

Test procedures and measurable acceptance criteria will be added as the design and implementation progress.
