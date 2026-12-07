# Lesson 10 – Edge Detection Using R_TRIG in CODESYS

## 1. Objective

The objective of this exercise is to understand rising-edge detection using the R_TRIG function block in CODESYS Structured Text (ST).

A simulated diesel generator start push button is used to demonstrate how a PLC detects the transition of a Boolean signal from FALSE to TRUE.

## 2. Development Environment

| Parameter | Details |
|---|---|
| PLC Software | CODESYS V3.5 SP22 Patch 2 |
| Programming Language | Structured Text (ST) |
| Target Device | CODESYS Control Win V3 x64 |
| Execution | PLC Simulation |
| Application | Generator start command edge detection |

## 3. Introduction to R_TRIG

R_TRIG stands for Rising Edge Detector.

It detects a transition of an input signal from FALSE to TRUE.

When a rising edge is detected, the output Q becomes TRUE for one PLC execution cycle and then automatically returns to FALSE.

### R_TRIG Parameters

| Parameter | Description |
|---|---|
| CLK | Boolean input signal to monitor |
| Q | Rising-edge detection output |

## 4. Variable Declaration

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

## 5. Program Implementation

```pascal
StartPulse(CLK := StartButton);

StartEvent := StartPulse.Q;
```

## 6. Logic Explanation

- The `StartButton` variable represents the generator start push button.
- The R_TRIG function block monitors the input through its `CLK` parameter.
- When `StartButton` changes from FALSE to TRUE, the rising edge is detected.
- The `StartPulse.Q` output becomes TRUE for one PLC execution cycle.
- The `StartEvent` variable follows the function block output.
- During subsequent PLC cycles, the output returns to FALSE even if the start button remains TRUE.
- A new rising edge is detected only after the input returns to FALSE and becomes TRUE again.

## 7. Simulation and Testing

The program was tested using the CODESYS Control Win V3 x64 simulation environment.

| Test | StartButton Condition | Expected Behaviour |
|---|---|---|
| 1 | Initially FALSE | StartEvent remains FALSE |
| 2 | Changes from FALSE to TRUE | StartEvent generates a one-cycle pulse |
| 3 | Remains TRUE | No additional rising-edge pulse |
| 4 | Changes from TRUE to FALSE | No rising-edge pulse |
| 5 | Changes from FALSE to TRUE again | A new rising-edge pulse is generated |

### Diagnostic Verification

A temporary diagnostic counter and latched Boolean variable were used to verify the rising-edge detection.

The counter increased whenever a rising edge was detected, and the latched variable retained the event indication.

This confirmed that the R_TRIG function block was operating correctly.

**Note:** The one-cycle pulse may not be visible in the normal online monitoring window because its duration can be shorter than the monitoring refresh interval.

## 8. Industrial Application

Rising-edge detection is commonly used in industrial automation for:

- Detecting generator start push-button operations.
- Detecting breaker closed feedback transitions.
- Initiating state-machine transitions.
- Detecting momentary operator commands.
- Triggering event counters and sequence operations.

In a generator controller, a detected start event can be used to initiate the starting sequence, such as transitioning from Idle to Fuel Delay.

## 9. Learning Outcomes

After completing this exercise, the following concepts were understood:

- Understanding the R_TRIG function block.
- Detecting FALSE-to-TRUE transitions.
- Understanding one-scan pulse behaviour.
- Distinguishing momentary events from retained Boolean signals.
- Using diagnostic counters and latches to verify short-duration events.
- Applying edge detection to generator control logic.

## 10. Safety Note

This is an educational PLC simulation exercise. The demonstrated logic is not a complete generator control or protection system and must not be deployed directly on an actual generator without appropriate engineering design and validation.

---

**Project:** 10_Edge_Detection  
**Repository:** plc-automation-lab  
**Category:** PLC Fundamentals