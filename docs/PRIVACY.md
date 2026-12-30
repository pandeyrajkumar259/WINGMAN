
# Privacy and Data Handling

## 1. Purpose

WINGMAN is intended to use cameras, microphones, onboard sensors and user interaction to understand its environment and assist with autonomous cinematography.

These capabilities can collect information about the enrolled user, nearby people and surrounding locations. Privacy must therefore be considered during system design, not added as an afterthought.

This document defines the initial privacy principles and planned data-handling requirements. It does not claim that these protections have already been implemented.

## 2. Core Privacy Principles

WINGMAN will follow these principles:

- **Consent first:** User recognition and enrollment must require the person's informed consent.
- **Data minimisation:** Collect only the information required for a defined function.
- **Local processing where practical:** Prefer onboard processing when it can meet the system's performance and reliability requirements.
- **Limited retention:** Do not retain recordings or personal data longer than necessary.
- **Controlled access:** Personal data must not be openly accessible to unrelated software or users.
- **Transparency:** Users should be able to understand what information is collected and why.
- **User control:** Users should have a defined way to disable recognition and request deletion of their enrolled data.

## 3. Camera and Video Data

The camera system may capture the enrolled user, other people and the surrounding environment.

The planned approach is:

- Use camera data for perception, subject tracking and cinematography.
- Avoid continuous recording when recording is not required.
- Keep temporary perception frames in memory where practical rather than saving them permanently.
- Make intentional recording distinguishable from ordinary live camera processing.
- Avoid capturing or retaining footage unrelated to the requested task.
- Provide a way to stop recording and disable camera-dependent features.
- Do not publish or transmit footage without appropriate authorisation.

The presence of a camera must not be treated as permission to record everyone within its field of view.

## 4. User Recognition and Biometric Data

User recognition may use facial or other visual features to distinguish an enrolled user from other people.

This introduces additional privacy and security risks.

The planned requirements are:

- Enrollment must be voluntary and require explicit consent.
- Recognition must not be enabled for an individual who has not enrolled.
- Raw facial images should not be stored by default when a less intrusive representation is sufficient.
- If biometric templates or feature representations are used, they must be protected against unauthorised access.
- Recognition data must not be treated as a substitute for reliable flight-safety decisions.
- Users must be able to disable recognition and request deletion of their enrollment data.
- Recognition should be treated as uncertain: a failed or ambiguous match must not be interpreted as proof of identity.

WINGMAN must not attempt to identify arbitrary bystanders.

## 5. Audio and Voice Data

Voice interaction may require microphone input and speech processing.

The planned approach is:

- Process audio only when voice interaction is enabled or otherwise required by an explicitly activated function.
- Avoid retaining raw audio by default.
- Store only the minimum information required for diagnostics or user-requested functionality.
- Do not use recorded voices to identify people unless a separately justified, consent-based feature is introduced.
- Make microphone-dependent functionality controllable by the user.

## 6. Data Storage and Security

Any stored personal data must be protected against accidental exposure, unauthorised access and misuse.

Potential stored information may include:

- User enrollment data or biometric templates.
- User-configured preferences.
- User-requested video or audio recordings.
- Diagnostic information that could contain personal or location-related data.

Before implementing persistent storage, the project must define:

- What information is stored.
- Why it is necessary.
- Where it is stored.
- Which components can access it.
- How it is protected.
- When it is deleted.

Credentials, encryption keys and other secrets must not be committed to the public GitHub repository.

## 7. Retention and Deletion

Personal data should have a defined retention period based on its purpose.

The intended design is:

- Temporary perception data should be discarded when no longer required.
- User recordings should remain under the user's control.
- Enrollment data should be removable without requiring unrelated project data to be deleted.
- Diagnostic logs should avoid unnecessary personal information.
- Deletion procedures should cover copies and backups where applicable.

Exact retention periods and deletion mechanisms will be defined before persistent personal-data storage is introduced.

## 8. Bystanders and Public Environments

WINGMAN may operate in places where people other than the enrolled user are visible or audible.

The system must be designed to avoid unnecessary collection or retention of bystander information.

It must not:

- Enrol bystanders without their consent.
- Attempt to identify people who have not enrolled.
- Record or distribute footage in ways that disregard applicable permissions or restrictions.
- Treat public visibility as automatic permission for unrestricted recording.

Operational procedures must account for the environment in which the aircraft is being used.

## 9. Diagnostic Logs and Telemetry

Diagnostic information is important for debugging, reliability analysis and performance evaluation.

However, logs should focus on technical information such as:

- Sensor status.
- System health.
- Processing errors.
- Component communication status.
- Flight-system status where available.
- Performance measurements.

Logs should not unnecessarily contain raw camera frames, audio, biometric information, credentials or other personal data.

## 10. Privacy Threats

The following risks must be considered during development:

| ID | Risk | Planned Mitigation |
|---|---|---|
| PRI-001 | Unauthorised access to stored user data | Access controls and protected storage |
| PRI-002 | Accidental exposure of recordings | User-controlled recording and restricted access |
| PRI-003 | Misuse of biometric information | Consent-based enrollment and data minimisation |
| PRI-004 | Unnecessary bystander data collection | Minimise capture and avoid identification |
| PRI-005 | Personal information appearing in logs | Data filtering and limited diagnostic logging |
| PRI-006 | Exposure of credentials in source code | Environment-based secrets and repository exclusions |
| PRI-007 | Data remaining after a deletion request | Defined deletion procedures covering relevant copies |
| PRI-008 | Unauthorised transmission of personal data | Restrict network access and document data flows |

## 11. Future Implementation Requirements

Before privacy-sensitive features are deployed, WINGMAN should have:

- A documented data-flow diagram.
- Defined enrollment and consent procedures.
- A clear recording-state indicator.
- Secure storage for any retained personal information.
- User-accessible controls for recognition and recording.
- Documented deletion procedures.
- Tests for unauthorised access and unintended data retention.
- A review of applicable privacy, data-protection and aviation requirements.

Applicable Indian laws and any relevant requirements in other operating jurisdictions must be assessed before real-world deployment or public distribution. This document does not establish legal compliance.

## 12. Current Status

This is an initial privacy design document.

No biometric enrollment system, recording pipeline, persistent personal-data storage or privacy-control interface has been implemented at this stage.

Privacy requirements will be refined alongside the actual software, hardware and data-flow architecture.
