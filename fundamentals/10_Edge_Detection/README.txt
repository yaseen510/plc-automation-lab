# Lesson 10 – Edge Detection Using R_TRIG and F_TRIG in CODESYS

## 1. Objective

The objective of this exercise is to understand edge detection using the R_TRIG and F_TRIG function blocks in CODESYS Structured Text (ST).

A simulated diesel generator control application is used to demonstrate how a PLC detects transitions in Boolean signals.

Two types of edge detection are covered:

- R_TRIG – Rising Edge Detection
- F_TRIG – Falling Edge Detection

## 2. Development Environment

| Parameter | Details |
|---|---|
| PLC Software | CODESYS V3.5 SP22 Patch 2 |
| Programming Language | Structured Text (ST) |
| Target Device | CODESYS Control Win V3 x64 |
| Execution | PLC Simulation |
| Application | Generator start command and breaker feedback edge detection |

## 3. Introduction to Edge Detection

Edge detection is used in PLC programming to identify the moment a Boolean signal changes its state.

Unlike normal Boolean logic, which evaluates whether a signal is TRUE or FALSE, edge detection identifies the transition between these states.

There are two types of edge detection:

### 3.1 R_TRIG – Rising Edge Detection

R_TRIG detects a transition from FALSE to TRUE.

When a rising edge is detected, its output Q becomes TRUE for one PLC execution cycle and automatically returns to FALSE in the next cycle.

**Industrial example:** Detecting a generator start push-button operation.

### 3.2 F_TRIG – Falling Edge Detection

F_TRIG detects a transition from TRUE to FALSE.

When a falling edge is detected, its output Q becomes TRUE for one PLC execution cycle and automatically returns to FALSE in the next cycle.

**Industrial example:** Detecting a generator breaker changing from CLOSED to OPEN.

## 4. R_TRIG – Variable Declaration

```pascal
PROGRAM PLC_PRG
VAR
    StartButton : BOOL;
    StartPulse : R_TRIG;
    StartEvent : BOOL;
END_VAR
```

### Variable Description

| Variable | Data Type | Description |
|---|---|---|
| StartButton | BOOL | Simulated generator start push button |
| StartPulse | R_TRIG | Rising-edge detection function block |
| StartEvent | BOOL | Indicates a detected rising edge for one PLC execution cycle |

## 5. R_TRIG – Program Implementation

```pascal
StartPulse(CLK := StartButton);

StartEvent := StartPulse.Q;
```

### Logic Explanation

1. The R_TRIG function block monitors the StartButton input through its CLK parameter.
2. When StartButton changes from FALSE to TRUE, a rising edge is detected.
3. The StartPulse.Q output becomes TRUE for one PLC execution cycle.
4. StartEvent follows the function block output.
5. If StartButton remains TRUE, no additional rising-edge pulse is generated.
6. A new rising edge is detected only after the input returns to FALSE and becomes TRUE again.

## 6. F_TRIG – Variable Declaration

The following declarations can be added to the same PLC_PRG application after completing the R_TRIG exercise.

```pascal
PROGRAM PLC_PRG
VAR
    BreakerClosedFeedback : BOOL;
    BreakerOpenPulse : F_TRIG;
    BreakerOpenEvent : BOOL;
END_VAR
```

### Variable Description

| Variable | Data Type | Description |
|---|---|---|
| BreakerClosedFeedback | BOOL | Simulated generator breaker closed feedback |
| BreakerOpenPulse | F_TRIG | Falling-edge detection function block |
| BreakerOpenEvent | BOOL | Indicates a detected falling edge for one PLC execution cycle |

## 7. F_TRIG – Program Implementation

```pascal
BreakerOpenPulse(CLK := BreakerClosedFeedback);

BreakerOpenEvent := BreakerOpenPulse.Q;
```

### Logic Explanation

1. The F_TRIG function block monitors the BreakerClosedFeedback input.
2. When the feedback changes from TRUE to FALSE, a falling edge is detected.
3. The BreakerOpenPulse.Q output becomes TRUE for one PLC execution cycle.
4. BreakerOpenEvent follows the function block output.
5. If BreakerClosedFeedback remains FALSE, no additional falling-edge pulse is generated.
6. A new falling edge is detected only after the input returns to TRUE and subsequently changes to FALSE.

## 8. Simulation and Testing

Both edge-detection function blocks are tested using the CODESYS Control Win V3 x64 simulation environment.

### R_TRIG Test Cases

| Test | StartButton Condition | Expected Behaviour |
|---|---|---|
| 1 | Initially FALSE | StartEvent remains FALSE |
| 2 | FALSE to TRUE | One-cycle rising-edge pulse |
| 3 | Remains TRUE | No additional pulse |
| 4 | TRUE to FALSE | No rising-edge pulse |
| 5 | FALSE to TRUE again | A new rising-edge pulse |

### F_TRIG Test Cases

| Test | BreakerClosedFeedback Condition | Expected Behaviour |
|---|---|---|
| 1 | Initially TRUE | BreakerOpenEvent remains FALSE |
| 2 | TRUE to FALSE | One-cycle falling-edge pulse |
| 3 | Remains FALSE | No additional pulse |
| 4 | FALSE to TRUE | No falling-edge pulse |
| 5 | TRUE to FALSE again | A new falling-edge pulse |

### Diagnostic Verification

During R_TRIG testing, a temporary diagnostic counter and latched Boolean variable were used to verify the detection of rising edges.

The counter increased whenever a rising edge was detected, while the latched variable retained the event indication.

This confirmed that the R_TRIG function block was operating correctly.

**Note:** The output Q of both R_TRIG and F_TRIG remains TRUE for only one PLC execution cycle. Normal online monitoring may not display these short-duration pulses because the monitoring refresh interval can be longer than the PLC scan cycle.

## 9. R_TRIG vs F_TRIG Comparison

| Feature | R_TRIG | F_TRIG |
|---|---|---|
| Full Name | Rising Edge Detector | Falling Edge Detector |
| Detects transition | FALSE to TRUE | TRUE to FALSE |
| Output Q | TRUE for one PLC cycle | TRUE for one PLC cycle |
| Example | Generator start button press | Breaker closed feedback changing to open |
| Application | Start sequence initiation | Breaker opening event detection |

## 10. Industrial Application

Edge detection is an important part of industrial generator automation.

It can be used for:

- Detecting generator start push-button operations.
- Detecting breaker closing feedback transitions.
- Detecting breaker opening feedback transitions.
- Initiating generator state-machine transitions.
- Detecting momentary operator commands.
- Triggering event counters and sequence operations.

In a generator controller, edge-detection outputs can be used to initiate transitions between operating states such as Idle, Fuel Delay, Cranking, Warm-up and On Load.

## 11. Learning Outcomes

After completing this exercise, the following concepts were understood:

- Understanding rising-edge and falling-edge detection.
- Using R_TRIG and F_TRIG function blocks.
- Detecting FALSE-to-TRUE and TRUE-to-FALSE transitions.
- Understanding one-scan pulse behaviour.
- Distinguishing momentary events from retained Boolean signals.
- Using diagnostic counters and latches to verify short-duration events.
- Applying edge detection to diesel generator control applications.

## 12. Safety Note

This is an educational PLC simulation exercise. The demonstrated logic is not a complete generator control or protection system and must not be deployed directly on an actual generator without appropriate engineering design and validation.

---

**Project:** 10_Edge_Detection  
**Repository:** plc-automation-lab  
**Category:** PLC Fundamentals