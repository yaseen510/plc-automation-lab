# Lesson 09 – TP (Pulse Timer) in CODESYS

## 1. Objective

The objective of this exercise is to understand the TP (Pulse Timer) function block in CODESYS using Structured Text (ST).

A simulated diesel generator pre-lubrication pump is used as an industrial example to demonstrate how a PLC generates an output pulse for a fixed duration.

## 2. Development Environment

| Parameter | Details |
|---|---|
| PLC Software | CODESYS V3.5 SP22 Patch 2 |
| Programming Language | Structured Text (ST) |
| Target Device | CODESYS Control Win V3 x64 |
| Execution | PLC Simulation |
| Application | Generator pre-lubrication pump pulse |

## 3. Introduction to TP

TP stands for Pulse Timer.

It generates an output pulse of a fixed duration when its input receives a rising edge (FALSE to TRUE transition).

Once triggered, the output remains TRUE for the configured preset time. The pulse completes even if the input becomes FALSE before the preset time expires.

### TP Parameters

| Parameter | Description |
|---|---|
| IN | Timer trigger input |
| PT | Preset pulse duration |
| ET | Elapsed time |
| Q | Timer output |

## 4. Variable Declaration

```pascal
PROGRAM PLC_PRG
VAR
    StartCommand : BOOL;
    PreLubePump : BOOL;
    PreLubeTimer : TP;
END_VAR
```

### Variable Description

| Variable | Data Type | Description |
|---|---|---|
| StartCommand | BOOL | Simulated generator start request |
| PreLubePump | BOOL | Represents the pre-lubrication pump output |
| PreLubeTimer | TP | Pulse timer function block |

## 5. Program Implementation

```pascal
PreLubeTimer(
    IN := StartCommand,
    PT := T#3S
);

PreLubePump := PreLubeTimer.Q;
```

## 6. Logic Explanation

- When `StartCommand` changes from FALSE to TRUE, the TP timer is triggered.
- The preset pulse duration is configured as 3 seconds.
- The timer output Q becomes TRUE immediately.
- `PreLubePump` follows the timer Q output.
- The output remains TRUE for the complete 3-second pulse.
- After 3 seconds, Q becomes FALSE and the pump output switches OFF.
- Keeping `StartCommand` TRUE does not retrigger the pulse. A new rising edge is required after the timer is ready to accept another trigger.

## 7. Simulation and Testing

The program was tested using the CODESYS Control Win V3 x64 simulation environment.

| Test | Input Condition | Expected Behaviour |
|---|---|---|
| 1 | StartCommand = FALSE | PreLubePump remains OFF |
| 2 | StartCommand changes to TRUE | PreLubePump switches ON immediately |
| 3 | 1 second elapsed | PreLubePump remains ON |
| 4 | 3 seconds elapsed | PreLubePump switches OFF |
| 5 | StartCommand remains TRUE | No new pulse is generated |

The simulation confirmed the expected Pulse Timer behaviour.

## 8. Industrial Application

TP timers can be used in industrial automation for applications such as:

- Generating fixed-duration control pulses.
- Operating solenoid valves for a defined period.
- Triggering short-duration auxiliary operations.
- Generating timed signals for control sequences.

In generator automation, a pulse timer can demonstrate fixed-duration auxiliary control. Actual pre-lubrication pump operation must follow the engine manufacturer's requirements and appropriate feedback and protection logic.

## 9. TON, TOF and TP Comparison

| Feature | TON | TOF | TP |
|---|---|---|---|
| Full Name | On-Delay Timer | Off-Delay Timer | Pulse Timer |
| Input becomes TRUE | Output delayed | Output immediately ON | Output immediately ON on rising edge |
| Input becomes FALSE | Output immediately OFF | Output delayed OFF | Pulse continues until preset time expires |
| Main Function | Delayed activation | Delayed deactivation | Fixed-duration pulse |

## 10. Learning Outcomes

After completing this exercise, the following concepts were understood:

- Understanding the TP function block.
- Configuring a fixed-duration pulse.
- Understanding rising-edge triggering.
- Monitoring elapsed time and timer output.
- Understanding the differences between TON, TOF and TP.
- Applying pulse timing to an industrial automation example.

## 11. Safety Note

This is an educational PLC simulation exercise. The demonstrated logic is not a complete generator control or protection system and must not be deployed directly on an actual generator without appropriate engineering design and validation.

---

**Project:** 09_TP_Pulse_Timer  
**Repository:** plc-automation-lab  
**Category:** PLC Fundamentals