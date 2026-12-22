# Lesson 12 – Function Blocks in CODESYS

## Overview

This exercise introduces Function Blocks (FBs) in IEC 61131-3 Structured Text programming using CODESYS.

A custom Function Block named `FB_MotorControl` was developed to demonstrate reusable motor control logic with retained internal state.

The same Function Block was instantiated twice to control two independent motors.

## Development Environment

- PLC Software: CODESYS V3.5 SP22 Patch 2
- Programming Language: Structured Text (ST)
- Target Runtime: CODESYS Control Win V3 x64
- Project: 12_Function_Blocks

## 1. Function Block Interface

The Function Block was created with two inputs and one output.

| Variable | Type | Description |
|---|---|---|
| StartCommand | BOOL | Motor start command |
| StopCommand | BOOL | Motor stop command |
| MotorRunning | BOOL | Motor running status |

## 2. Function Block Implementation

```pascal
IF StopCommand THEN
    MotorRunning := FALSE;

ELSIF StartCommand THEN
    MotorRunning := TRUE;

END_IF
```

### Operating Principle

- When StartCommand becomes TRUE, MotorRunning becomes TRUE.
- When StartCommand is released, MotorRunning retains its previous state.
- When StopCommand becomes TRUE, MotorRunning becomes FALSE.
- StopCommand has priority over StartCommand.

## 3. Function Block Instance

A Function Block instance was declared in the main PLC program:

```pascal
Motor1 : FB_MotorControl;
```

The Function Block was called using:

```pascal
Motor1(
    StartCommand := StartButton,
    StopCommand := StopButton
);

MotorStatus := Motor1.MotorRunning;
```

## 4. Multiple Function Block Instances

Two independent instances of the same Function Block were created.

```pascal
Motor1 : FB_MotorControl;
Motor2 : FB_MotorControl;
```

Motor 1 represents a cooling water pump, while Motor 2 represents a radiator cooling fan.

Each instance maintains its own independent operating state.

## 5. Testing and Verification

### Single Motor Control

| Test | Input Condition | Expected Result | Status |
|---|---|---|---|
| 1 | Start FALSE, Stop FALSE initially | Motor OFF | PASS |
| 2 | Start TRUE, Stop FALSE | Motor ON | PASS |
| 3 | Both commands FALSE after starting | Motor remains ON | PASS |
| 4 | Start FALSE, Stop TRUE | Motor OFF | PASS |

### Dual Motor Control

| Test | Operation | Expected Result | Status |
|---|---|---|---|
| 1 | Start Motor 1 | Motor 1 ON, Motor 2 OFF | PASS |
| 2 | Start Motor 2 | Both motors ON | PASS |
| 3 | Stop Motor 1 | Motor 1 OFF, Motor 2 ON | PASS |
| 4 | Stop Motor 2 | Both motors OFF | PASS |

All tests were performed successfully in the CODESYS simulation environment.

## 6. Screenshots

### Single Motor Control

![Single motor control](screenshots/single-motor-control.png)

### Dual Motor Control

![Dual motor control](screenshots/dual-motor-control.png)

## 7. Learning Outcomes

This exercise demonstrates:

- Creating custom Function Blocks.
- Defining VAR_INPUT and VAR_OUTPUT interfaces.
- Implementing latching logic.
- Calling Function Blocks from the main program.
- Creating multiple instances of a Function Block.
- Understanding independent instance memory.
- Reusing program logic in modular PLC applications.

## 8. Industrial Application

Function Blocks are useful for developing reusable modules in industrial automation systems.

The same approach can be applied to:

- Diesel generator auxiliary motor control.
- Cooling water pump control.
- Radiator fan control.
- Fuel transfer pump control.
- Breaker operation logic.
- Alarm and protection modules.

**Note:** This is an educational PLC simulation. The motor logic is not a safety-certified motor starter or protection system. Real equipment requires appropriate electrical interlocks, overload protection, emergency stopping and safety engineering.