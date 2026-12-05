# Lesson 03 – Structured Text Variables and Boolean Logic

## Environment
- IDE: CODESYS V3.5 SP22 Patch 2
- Programming language: Structured Text (ST)
- Target: CODESYS Control Win V3
- Testing: Local PLC runtime simulation

## Objective
Learn basic Structured Text programming, variable declaration, Boolean assignments and conditional logic.

## Variables

| Variable | Data type | Description |
|---|---|---|
| StartButton | BOOL | Simulated generator start command |
| EngineRunning | BOOL | Engine running feedback |
| CoolantTemperature | REAL | Coolant temperature |
| GeneratorFrequency | REAL | Generator frequency |
| FuelSolenoid | BOOL | Simulated fuel solenoid command |

## Program – Conditional Logic

```pascal
IF StartButton = TRUE THEN
    FuelSolenoid := TRUE;
ELSE
    FuelSolenoid := FALSE;
END_IF;
```

## Simplified Boolean Assignment

The same behaviour can be achieved using:

```pascal
FuelSolenoid := StartButton;
```

## Simulation Test Results

| Test | StartButton | FuelSolenoid | Result |
|---|---|---|---|
| 1 | FALSE | FALSE | PASS |
| 2 | TRUE | TRUE | PASS |
| 3 | TRUE → FALSE | TRUE → FALSE | PASS |

## Concepts Learned
1. PLC variable declaration using VAR and END_VAR.
2. BOOL and REAL data types.
3. Assignment operator `:=`.
4. IF, THEN, ELSE and END_IF.
5. Direct Boolean assignment.
6. Online monitoring and simulation testing.

## Learning Outcome

Successfully implemented and tested a basic Boolean control program using the CODESYS local runtime.

**Note:** This is an educational simulation exercise and is not intended for direct control of physical generator equipment.