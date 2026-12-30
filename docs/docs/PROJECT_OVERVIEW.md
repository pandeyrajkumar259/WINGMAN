
# WINGMAN — Project Overview

## 1. Project Summary

WINGMAN is an AI-powered companion drone being developed as an independent engineering project.

The objective is to design an aerial platform that combines intelligent visual perception, human-drone interaction, cinematic assistance and autonomous aviation.

The aircraft is intended to function as more than a remotely operated camera. It should be able to understand a selected task, maintain awareness of its operator and surroundings, and assist with recording useful footage.

The project combines software development, computer vision, embedded systems, electronics and mechanical engineering.

## 2. Problem and Motivation

Operating a camera drone while simultaneously participating in an activity can be inconvenient. Conventional operation often requires the user to manage the aircraft and camera independently.

WINGMAN explores a more natural interaction model in which the operator can communicate their intended task while the system handles appropriate perception and camera-assistance functions.

The central engineering challenge is integrating these capabilities into a compact aerial platform without compromising reliability, usability or aviation safety.

## 3. Project Objectives

The primary objectives are:

- Develop a computer-vision system capable of detecting and tracking people.
- Explore recognition of an enrolled operator with explicit consent.
- Implement a voice-command interface for defined user tasks.
- Develop an intelligent cinematography system for analysing camera composition.
- Explore environmental perception and spatial awareness.
- Design an original aircraft structure and component layout.
- Integrate suitable onboard computing, sensors and communication systems.
- Evaluate the complete system through documented testing.

## 4. Functional Subsystems

### 4.1 Visual Perception

Responsible for processing camera input and extracting useful visual information.

Proposed capabilities:
- Person detection.
- Object detection.
- Scene analysis.
- Detection confidence estimation.

### 4.2 User Recognition

Responsible for associating an enrolled, consenting user with a detected subject.

Recognition must account for uncertainty and should not assume that every detected person is the intended operator.

### 4.3 Subject Tracking

Responsible for maintaining the identity and visual position of a selected subject across successive frames.

The system should monitor tracking confidence and handle temporary loss of visual information.

### 4.4 Voice Interaction

Responsible for converting spoken commands into structured tasks.

The initial implementation will focus on a defined command vocabulary before considering more flexible language interpretation.

### 4.5 Cinematic Intelligence

Responsible for analysing camera composition and providing intelligent recording assistance.

Areas of investigation include:
- Subject positioning.
- Framing and headroom.
- Rule-of-thirds composition.
- Camera stability assessment.
- Motion-aware framing.
- Recording quality evaluation.

### 4.6 Diagnostics

Responsible for monitoring software and system performance.

Relevant information includes processing rate, latency, confidence values, subsystem status and diagnostic events.

### 4.7 Aircraft and Embedded Systems

Responsible for the physical platform, onboard computing, sensors, electronics and integration with validated aircraft systems.

Safety-critical flight functions must remain appropriately separated from experimental AI application features.

## 5. System-Level Design Principles

WINGMAN will follow these principles:

1. Modular architecture: Each major subsystem should have a clearly defined responsibility.
2. Measurability: Important performance claims should be supported by recorded tests.
3. Resource awareness: Computing, power, mass and thermal constraints must influence design decisions.
4. Fault awareness: Uncertain perception or subsystem failures must be handled explicitly.
5. Safety separation: Experimental intelligence must not bypass validated flight-safety mechanisms.
6. Privacy: Recognition and recording must respect consent and data protection.
7. Maintainability: Hardware and software should be documented sufficiently for future modification.

## 6. Development Constraints

The project must account for:

- Limited initial development hardware.
- Aircraft mass and payload constraints.
- Battery capacity and power consumption.
- Onboard computing performance.
- Camera and sensor requirements.
- Component availability and cost.
- Thermal management.
- Communication reliability.
- Applicable aviation regulations.

Hardware selections will be made after the system requirements and engineering trade-offs have been evaluated.

## 7. Validation Strategy

Subsystems will be evaluated individually before physical integration.

Software testing will examine detection, tracking, recognition, command interpretation and cinematography performance.

Hardware validation will address component compatibility, system integration, power behaviour and aircraft-level reliability.

Testing results and known limitations will be documented rather than replaced with assumed performance claims.

## 8. Project Scope

The primary deliverable is an original intelligent companion drone with documented software, mechanical and electronics development.

The current project focuses on a single aircraft.

Swarm coordination, multi-aircraft operation and other aerospace platforms are outside the initial scope and may be considered as separate future projects.

## 9. Current Status

**Stage:** Initial planning and design.

The project architecture and subsystem objectives are being established. Detailed requirements, component selections, CAD models and implementations remain subject to development and validation.

## 10. Success Criteria

WINGMAN will be evaluated on:

- Completion and originality of the aircraft design.
- Demonstrated software functionality.
- Reliability of perception and tracking.
- Quality of human-drone interaction.
- Measured cinematography performance.
- Hardware and software integration.
- Documented engineering decisions.
- Evidence of controlled and validated aircraft operation.

---

**Document:** Project Overview  
**Project:** WINGMAN  
**Status:** Initial design
