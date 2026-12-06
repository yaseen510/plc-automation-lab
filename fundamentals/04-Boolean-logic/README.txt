# Lesson 04 – Boolean Logic and Generator Start Permission

## 1. Development Environment

- IDE: CODESYS V3.5 SP22 Patch 2
- Programming Language: Structured Text (ST)
- PLC Runtime: CODESYS Control Win V3 x64
- Testing Method: Local PLC simulation

## 2. Objective

Understand Boolean operators and implement a basic generator start-permissive logic using AND and NOT operators.

## 3. Boolean Operators

### AND
The AND operator returns TRUE only when all conditions are TRUE.

### OR
The OR operator returns TRUE when at least one condition is TRUE.

### NOT
The NOT operator reverses the Boolean state. TRUE becomes FALSE and FALSE becomes TRUE.

## 4. Variable Declaration

| Variable | Data Type | Description |
|---|---|---|
| StartButton | BOOL | Operator start command |
| EmergencyStopHealthy | BOOL | Emergency-stop circuit healthy status |
| ShutdownFault | BOOL | Shutdown fault indication |
| StartPermission | BOOL | Calculated start permission |

## 5. Structured Text Program

```pascal
PROGRAM PLC_PRG
VAR
    StartButton : BOOL;
    EmergencyStopHealthy : BOOL;
    ShutdownFault : BOOL;
    StartPermission : BOOL;
END_VAR
```

### Implementation

```pascal
StartPermission := StartButton
                   AND EmergencyStopHealthy
                   AND NOT ShutdownFault;
```

## 6. Logic Explanation

Start permission is granted only when:

1. The operator has pressed START.
2. The emergency-stop circuit is healthy.
3. No shutdown fault is active.

If any of these conditions is not satisfied, StartPermission becomes FALSE.

## 7. Simulation Test Results

| Test | StartButton | EmergencyStopHealthy | ShutdownFault | Expected Result |
|---|---|---|---|---|
| 1 | TRUE | TRUE | FALSE | TRUE |
| 2 | TRUE | FALSE | FALSE | FALSE |
| 3 | TRUE | TRUE | TRUE | FALSE |

All three test cases were successfully verified in CODESYS simulation.

## 8. Concepts Learned

- Boolean data type (BOOL)
- AND operator
- OR operator
- NOT operator
- Combining multiple conditions
- Generator start-permissive logic
- Online monitoring and simulation testing

## 9. Learning Outcome

Successfully implemented and tested a basic generator start-permissive logic using Structured Text.

**Safety note:** This is an educational simulation. It is not a certified safety circuit or a complete generator protection system.