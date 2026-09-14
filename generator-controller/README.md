\# Generator Controller



An educational generator controller developed in CODESYS using IEC 61131-3 Structured Text.



The project demonstrates industrial control concepts used in diesel generator automation, including engine sequencing, timers, fault handling, and state-machine-based control.



\## Technology



\- CODESYS V3.5

\- IEC 61131-3 Structured Text (ST)

\- State-machine architecture

\- CODESYS simulation



\## Current Generator Sequence



The current implementation contains the following states:



Idle

↓

Fuel Delay

↓

Cranking

↓

Warmup

↓

Engine Ready

↓

Cooldown

↓

Idle



A Fault state is used when a critical condition or start failure occurs.



\## Implemented



\- ENUM-based generator state machine

\- Start command edge detection using `R\_TRIG`

\- Fuel solenoid control

\- Engine cranking sequence

\- Cranking timeout

\- Engine-running feedback

\- Warm-up timer

\- Normal shutdown sequence

\- Emergency-stop handling

\- Fault state

\- Fault reset

\- CODESYS simulation testing



\## Planned Features



\- Generator breaker control

\- Breaker feedback and failure detection

\- Protection management

\- Automatic/manual operating modes

\- Engine shutdown sequence

\- Mains monitoring

\- AMF logic

\- Modbus communication

\- HMI

\- Event and alarm logging

\- SCADA integration



\## Project Structure



```text

generator-controller/

│

├── README.md

│

├── codesys/

│   └── GeneratorStateMachine.project

│

├── docs/

│

├── diagrams/

│

├── screenshots/

│

└── tests/

