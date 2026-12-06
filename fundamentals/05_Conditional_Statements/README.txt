# Lesson 05 – Conditional Statements in Structured Text

## 1. Objective

The objective of this exercise is to understand conditional statements in Structured Text (ST) programming using CODESYS.

This lesson introduces:
- `IF` statements
- `ELSIF` statements
- `ELSE` statements
- `END_IF`
- Multiple-condition evaluation

An industrial example of diesel generator coolant temperature monitoring is used to demonstrate the logic.

## 2. Development Environment

| Parameter | Details |
|---|---|
| PLC Software | CODESYS V3.5 SP22 Patch 2 |
| Programming Language | Structured Text (ST) |
| Target Device | CODESYS Control Win V3 x64 |
| Execution | PLC Simulation |
| Application | Generator coolant temperature evaluation |

## 3. Variable Declaration

```pascal
PROGRAM PLC_PRG
VAR
    CoolantTemperature : REAL;
    TemperatureStatus : INT;
END_VAR
```

### Variable Description

| Variable | Data Type | Description |
|---|---|---|
| CoolantTemperature | REAL | Simulated generator coolant temperature in °C |
| TemperatureStatus | INT | Stores the result of temperature evaluation |

## 4. Program Implementation

```pascal
IF CoolantTemperature >= 95.0 THEN
    TemperatureStatus := 2;

ELSIF CoolantTemperature >= 90.0 THEN
    TemperatureStatus := 1;

ELSE
    TemperatureStatus := 0;

END_IF;
```

## 5. Logic Explanation

The PLC evaluates the conditions sequentially from top to bottom.

| Condition | Temperature Status | Meaning |
|---|---:|---|
| Temperature below 90°C | 0 | Normal |
| Temperature from 90°C to below 95°C | 1 | High temperature warning |
| Temperature 95°C or above | 2 | High temperature shutdown condition |

The `ELSIF` statement allows additional conditions to be checked when the preceding condition is FALSE.

The `ELSE` statement executes when none of the preceding conditions are TRUE.

**Important:** Conditions are evaluated in order. The highest temperature threshold is checked first to ensure that the shutdown condition is not incorrectly classified as a warning.

## 6. Industrial Application

In a diesel generator control system, coolant temperature is monitored to identify abnormal operating conditions.

This exercise demonstrates how a PLC can classify temperature conditions using conditional statements.

The status output can later be extended to operate alarms, initiate protective actions, and interact with a generator state machine.

## 7. Learning Outcomes

After completing this exercise, the following concepts were understood:

- Use of `IF`, `ELSIF`, and `ELSE` in Structured Text.
- Sequential evaluation of multiple conditions.
- Comparison operators such as `>=`.
- Assigning different status values based on process conditions.
- Application of conditional logic to generator monitoring.

## 8. Safety Note

This is an educational PLC simulation exercise. The demonstrated logic is not a certified generator protection system and must not be used directly for actual generator control or shutdown without appropriate engineering