# Lesson 11 – Diesel Generator Starting Sequence

## Overview

This project demonstrates a basic diesel generator starting sequence using Structured Text (ST) in CODESYS V3.5 SP22.

The objective is to develop a simulated generator controller that manages the starting process through different operating states.

The exercise introduces:
- State-based control logic.
- Rising-edge detection using `R_TRIG`.
- TON (On-delay) timers.
- Engine-running feedback.
- Cranking timeout and start-failure detection.
- Conditional transitions between operating states.

## Development Environment

- **PLC Software:** CODESYS V3.5 SP22 Patch 2
- **Programming Language:** Structured Text (ST)
- **Target Runtime:** CODESYS Control Win V3 x64
- **Project:** 11_Generator_Starting_Sequence
- **Application:** Simulated diesel generator controller

## Generator Operating States

| State | Description | Operation |
|---|---|---|
| 0 | IDLE | Waiting for start command |
| 10 | FUEL DELAY | Fuel solenoid activated; 5-second delay |
| 20 | CRANKING | Starter motor activated; 5-second crank timeout |
| 30 | ENGINE RUNNING | Successful engine start detected |
| 40 | START FAILURE | Cranking timeout without engine-running feedback |

## Sequence of Operation

### 1. IDLE – State 0

The controller waits for a start command.

An `R_TRIG` function block detects the rising edge of the start button signal. When a new start command is detected, the controller transitions to State 10.

### 2. FUEL DELAY – State 10

The fuel solenoid is activated.

A TON timer (`FuelDelayTimer`) starts with a preset time of 5 seconds. After the timer completes, the controller transitions to State 20.

### 3. CRANKING – State 20

The fuel solenoid remains activated, and the starter motor is switched ON.

A second TON timer (`CrankTimer`) monitors the cranking duration.

Two conditions are monitored:

- If `EngineRunningFeedback` becomes TRUE, the controller transitions to State 30.
- If the cranking timer expires without engine-running feedback, the controller transitions to State 40.

### 4. ENGINE RUNNING – State 30

The controller identifies a successful engine start.

The starter motor is switched OFF because the cranking state is no longer active.

### 5. START FAILURE – State 40

The controller identifies a failed starting attempt when the cranking timer expires without engine-running feedback.

The starter motor is switched OFF.

## Function Blocks and Variables Used

| Variable | Data Type | Purpose |
|---|---|---|
| StartButton | BOOL | Start command input |
| EngineRunningFeedback | BOOL | Simulated engine-running feedback |
| StartPulse | R_TRIG | Detects the rising edge of the start command |
| FuelDelayTimer | TON | Controls the fuel delay |
| CrankTimer | TON | Monitors cranking timeout |
| FuelSolenoid | BOOL | Fuel solenoid output |
| StarterMotor | BOOL | Starter motor output |
| GeneratorState | INT | Stores the current generator state |

## Testing and Verification

The following simulation tests were performed:

| Test | Input / Condition | Expected Result | Status |
|---|---|---|---|
| 1 | StartButton activated | State changes from 0 to 10 | PASS |
| 2 | Fuel delay timer completes | State changes from 10 to 20 | PASS |
| 3 | Engine feedback becomes TRUE during cranking | State changes to 30 | PASS |
| 4 | Engine feedback remains FALSE until crank timeout | State changes to 40 | PASS |
| 5 | Starter output after leaving State 20 | Starter motor switches OFF | PASS |

## Screenshots

### Starting Sequence
![Starting sequence](screenshots/starting-sequence.png)

### Successful Engine Start
![Engine running](screenshots/engine-running.png)

### Failed Starting Attempt
![Start failure](screenshots/start-failure.png)

## Limitations and Future Improvements

This is an educational simulation and not a safety-certified generator controller.

The following improvements are planned:

- Automatic starting retries.
- Cranking and rest intervals.
- Engine warm-up sequence.
- Low lubrication oil pressure and high coolant temperature alarms.
- Generator stopping and cooldown sequence.
- Generator-ready status.
- Automatic and manual operating modes.
- Improved state-machine architecture.

Real generator control requires appropriate independent protection, electrical interlocks, hardware design and safety engineering. This simulation must not be used directly to control an operational generator.

## Learning Outcome

This exercise demonstrates how timers, edge detection, feedback signals and state-based logic can be combined to develop a basic diesel generator starting sequence in an industrial PLC programming environment.