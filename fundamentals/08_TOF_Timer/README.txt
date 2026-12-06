# Lesson 08 – TOF (Off-Delay) Timer in CODESYS

## 1. Objective

The objective of this exercise is to understand the TOF (Off-Delay Timer) function block in CODESYS using Structured Text (ST).

A simulated diesel generator cooling fan run-on circuit is used to demonstrate how a PLC can keep an output active for a specified period after its input becomes FALSE.

## 2. Development Environment

| Parameter | Details |
|---|---|
| PLC Software | CODESYS V3.5 SP22 Patch 2 |
| Programming Language | Structured Text (ST) |
| Target Device | CODESYS Control Win V3 x64 |
| Execution | PLC Simulation |
| Application | Generator cooling fan off-delay |

## 3. Introduction to TOF

TOF stands for Off-Delay Timer.

It switches its output ON immediately when the input becomes TRUE. When the input becomes FALSE, the output remains TRUE for the configured preset time before switching OFF.

### TOF Parameters

| Parameter | Description |
|---|---|
| IN | Timer enable input |
| PT | Preset time |
| ET | Elapsed time |
| Q | Timer output |

## 4. Variable Declaration

```pascal
PROGRAM PLC_PRG
VAR
    FanCommand : BOOL;
    CoolingFan : BOOL;
    FanOffDelayTimer : TOF;
END_VAR
```

### Variable Description

| Variable | Data Type | Description |
|---|---|---|
| FanCommand | BOOL | Simulated cooling fan control command |
| CoolingFan | BOOL | Represents the cooling fan output |
| FanOffDelayTimer | TOF | Off-delay timer function block |

## 5. Program Implementation

```pascal
FanOffDelayTimer(
    IN := FanCommand,
    PT := T#10S
);

CoolingFan := FanOffDelayTimer.Q;
```

## 6. Logic Explanation

- When `FanCommand` becomes TRUE, the TOF output Q becomes TRUE immediately.
- When `FanCommand` becomes FALSE, the off-delay timing starts.
- The preset time is configured as 10 seconds.
- During the delay, `FanOffDelayTimer.Q` remains TRUE.
- After 10 seconds, Q becomes FALSE.
- The `CoolingFan` output follows the timer Q output.

## 7. Simulation and Testing

The program was tested using the CODESYS Control Win V3 x64 simulation environment.

| Test | Input Condition | Expected Behaviour |
|---|---|---|
| 1 | FanCommand = FALSE initially | CoolingFan remains OFF |
| 2 | FanCommand = TRUE | CoolingFan switches ON immediately |
| 3 | FanCommand changes from TRUE to FALSE | CoolingFan remains ON during the delay |
| 4 | 10 seconds elapsed after input becomes FALSE | CoolingFan switches OFF |

The simulation confirmed the expected Off-Delay Timer behaviour.

## 8. Industrial Application

TOF timers can be used in industrial automation for applications such as:

- Cooling fan run-on after a control signal switches OFF.
- Ventilation system run-on delays.
- Delayed deactivation of auxiliary equipment.
- Maintaining an output for a specified period after a control condition disappears.

In generator control systems, a cooling fan may continue operating after a shutdown command to provide additional cooling. Actual cooling requirements must be determined by the equipment manufacturer's recommendations and engineering design.

## 9. Learning Outcomes

After completing this exercise, the following concepts were understood:

- Understanding