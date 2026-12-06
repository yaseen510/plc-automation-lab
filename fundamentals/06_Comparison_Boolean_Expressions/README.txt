# Lesson 06 – Comparison and Boolean Expressions

## 1. Objective

The objective of this exercise is to understand how comparison operators and Boolean expressions can be combined in Structured Text (ST) programming.

A diesel generator readiness evaluation is used as an industrial example. The PLC evaluates engine speed, coolant temperature, and lubricating oil pressure to determine whether the generator satisfies the defined readiness conditions.

## 2. Development Environment

| Parameter | Details |
|---|---|
| PLC Software | CODESYS V3.5 SP22 Patch 2 |
| Programming Language | Structured Text (ST) |
| Target Device | CODESYS Control Win V3 x64 |
| Execution | PLC Simulation |
| Application | Generator readiness evaluation |

## 3. Variable Declaration

```pascal
PROGRAM PLC_PRG
VAR
    EngineSpeed : REAL;
    CoolantTemperature : REAL;
    LubeOilPressure : REAL;
    GeneratorReady : BOOL;
END_VAR
```

### Variable Description

| Variable | Data Type | Description |
|---|---|---|
| EngineSpeed | REAL | Simulated engine speed in RPM |
| CoolantTemperature | REAL | Simulated coolant temperature in °C |
| LubeOilPressure | REAL | Simulated lubricating oil pressure in bar |
| GeneratorReady | BOOL | Indicates whether all defined readiness conditions are satisfied |

## 4. Program Implementation

```pascal
GeneratorReady := (EngineSpeed >= 1500.0)
                  AND (CoolantTemperature < 90.0)
                  AND (LubeOilPressure > 2.0);
```

## 5. Logic Explanation

The program uses comparison operators to evaluate each operating parameter.

| Expression | Meaning |
|---|---|
| EngineSpeed >= 1500.0 | Engine speed is at least 1500 RPM |
| CoolantTemperature < 90.0 | Coolant temperature is below 90°C |
| LubeOilPressure > 2.0 | Lubricating oil pressure is above 2 bar |

The `AND` operator combines all three conditions.

The `GeneratorReady` output becomes TRUE only when all three conditions are TRUE. If any one condition is FALSE, the output becomes FALSE.

## 6. Simulation and Testing

The program was tested using different combinations of generator operating parameters.

| Test | Engine Speed (RPM) | Coolant Temperature (°C) | Oil Pressure (bar) | Expected Output |
|---|---:|---:|---:|---|
| 1 | 1500 | 85 | 3.0 | TRUE |
| 2 | 1400 | 85 | 3.0 | FALSE |
| 3 | 1500 | 92 | 3.0 | FALSE |
| 4 | 1500 | 85 | 1.5 | FALSE |

The simulation results confirmed that the generator readiness output responds correctly to the defined conditions.

## 7. Industrial Application

In a diesel generator controller, several operating parameters must be evaluated before permitting certain operations.

This exercise demonstrates how multiple process conditions can be combined to create a readiness permissive.

The same principle can later be extended to include additional conditions such as engine running feedback, shutdown fault status, emergency stop circuit status, and generator voltage and frequency.

## 8. Learning Outcomes

After completing this exercise, the following concepts were understood:

- Use of comparison operators in Structured Text.
- Evaluation of REAL-valued process parameters.
- Combining multiple comparisons using the `AND` operator.
- Generating a Boolean output from several operating conditions.
- Applying comparison and Boolean expressions to generator readiness logic.

## 9. Safety Note

This is an educational PLC simulation exercise. The readiness logic is illustrative and is not a complete generator protection or safety system. Actual generator control requires appropriate engineering design, validation, protection coordination, and independent safety arrangements.

---

**Project:** 06_Comparison_Boolean_Expressions  
**Repository:** plc-automation-lab  
**Category:** PLC Fundamentals