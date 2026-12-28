Industrial Cooling System | PLC & SCADA

PLC-based cooling control and monitoring built with OpenPLC Runtime (IEC 61131-3 Structured Text) and Ignition Perspective SCADA, using Modbus TCP and OPC UA for telemetry, hysteresis pump switching, trends, and alarm acknowledgement.

Architecture

OpenPLC Runtime → (Modbus TCP) → Ignition Gateway → (OPC UA) → Ignition Perspective

Key Parameters
Parameter	Value
Initial / Setpoint	30°C / 40°C
Pump ON / OFF	Setpoint / 35°C
Alarm ON / Reset	50°C / 45°C
Repo Layout

PLC_Program/, Ignition_Project/, Documentation/ (report, architecture, Modbus config, testing), Screenshots/, README.md

Scope & Status

Simulated temperature and virtual pump state (no physical I/O yet). Planned next steps: real sensors/actuators, PID control, historian analytics, and expanded alarm workflows.

Author: Anadi Shishir (Electronics Engineering) · License: MIT