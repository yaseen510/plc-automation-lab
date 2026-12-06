# Lesson 07 – TON (On-Delay) Timer in CODESYS

## 1. Objective

The objective of this exercise is to understand the TON (On-Delay Timer) function block in CODESYS using Structured Text (ST).

A simulated diesel generator fuel delay is used to demonstrate how a PLC introduces a time delay before activating an output.

## 2. Development Environment

 Parameter  Details 
------
 PLC Software  CODESYS V3.5 SP22 Patch 2 
 Programming Language  Structured Text (ST) 
 Target Device  CODESYS Control Win V3 x64 
 Execution  PLC Simulation 
 Application  Generator fuel delay 

## 3. Introduction to TON

TON stands for On-Delay Timer.

It delays the activation of its output after the input becomes TRUE.

### TON Parameters

 Parameter  Description 
------
 IN  Timer enable input 
 PT  Preset time 
 ET  Elapsed time 
 Q  Timer output 

## 4. Variable Declaration

```pascal
PROGRAM PLC_PRG
VAR
    StartCommand  BOOL;
    FuelSolenoid  BOOL;
    FuelDelayTimer  TON;
END_VAR
```

## 5. Program Implementation

```pascal
FuelDelayTimer(
    IN = StartCommand,
    PT = T#5S
);

FuelSolenoid = FuelDelayTimer.Q;
```

## 6. Logic Explanation

- When `StartCommand` becomes TRUE, the TON timer starts counting.
- The preset time is configured as 5 seconds.
- The elapsed time is available through `FuelDelayTimer.ET`.
- When the preset time is reached, `FuelDelayTimer.Q` becomes TRUE.
- The `FuelSolenoid` output follows the timer's Q output.
- When `StartCommand` becomes FALSE, the timer resets and the output becomes FALSE.

## 7. Simulation and Testing

The program was tested in the CODESYS Control Win V3 x64 simulation environment.

 Test Condition  Expected Timer Behaviour 
------
 StartCommand = FALSE  Timer reset, output FALSE 
 StartCommand becomes TRUE  Timer starts counting 
 2 seconds elapsed  Output remains FALSE 
 5 seconds elapsed  Timer Q becomes TRUE 
 StartCommand becomes FALSE  Timer resets, output becomes FALSE 

The simulation confirmed the expected On-Delay Timer behaviour.

## 8. Industrial Application

TON timers are commonly used in generator control systems for

- Fuel priming delays
- Engine starting sequences
- Cranking duration supervision
- Warm-up delays
- Breaker closing timeouts

These are examples of applications; each requires appropriate control logic and validation.

## 9. Learning Outcomes

- Understanding the TON function block.
- Configuring timer inputs and preset time.
- Monitoring elapsed time and timer output.
- Using timer outputs in Structured Text programs.
- Applying time delays to generator-related control logic.

## 10. Safety Note

This is an educational PLC simulation exercise. The program is not a complete generator control or protection system and must not be deployed directly on an actual generator without appropriate engineering design and validation.

---

Project 07_TON_Timer  
Repository plc-automation-lab  
Category PLC Fundamentals