Industrial Cooling System | PLC & SCADA

A PLC-based industrial cooling system implemented with OpenPLC Runtime and Ignition Perspective SCADA, demonstrating closed-loop temperature supervision, hysteresis pump switching, alarm lifecycle handling, and multi-protocol telemetry over Modbus TCP and OPC UA.

Overview & Capabilities
Process & Control: Continuous temperature acquisition, adjustable operator setpoint, simulated fault/temperature injection, and hysteresis-driven cooling pump switching to prevent chattering near thresholds.
Supervisory & Alarms: Real-time trend visualization, centralized health/status indicators, high-temperature alarm latching, and explicit operator acknowledgement.
Stack: OpenPLC Runtime · IEC 61131-3 Structured Text · Ignition Gateway & Perspective · Modbus TCP · OPC UA.
End-to-End Signal Flow

OpenPLC Runtime (IEC 61131-3 logic) → Modbus TCP → Ignition Gateway (Modbus driver / tag polling) → OPC UA Server → Ignition Perspective (trends, controls, alarm UI)

Control & Alarm Thresholds
Parameter	Value	Operational Role
Initial Temperature	30°C	Baseline simulated process reading at startup
Initial Setpoint	40°C	Target cooling threshold (adjustable from SCADA)
Pump ON Threshold	Setpoint	Engages cooling pump once temperature reaches setpoint
Pump OFF Threshold	35°C	5°C hysteresis band below initial setpoint to stop cycling
Alarm Activation	50°C	Triggers high-temperature supervisory alarm
Alarm Reset	45°C	Clears alarm condition once temperature drops back into safe band
Repository Layout
Industrial-Cooling-SCADA/
Copy path
PLC_Program/
 Structured Text routines and register mapping
Copy path
Ignition_Project/
 Perspective views, tags, and alarm definitions
Copy path
Documentation/
 Report, architecture, Modbus config, validation notes
Copy path
Screenshots/
 Dashboard trends and alarm states
Copy path
README.md
Copy path
Current Status & Roadmap
Implementation Note: Uses simulated process temperatures and virtual pump feedback to validate PLC logic, tag mapping, and HMI workflows without physical field I/O.
Future Scope: Hardware sensor/actuator integration (e.g., RTD/PT100 and relay/VFD interfaces), PID loop control, historian-backed analytics, and multi-tier alarm shelving/audit trails.

Author: Anadi Shishir (Electronics Engineering) · License: MIT 