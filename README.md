# Compact Telemetry Protocol (CTP)

CTP is a lightweight, binary application-layer protocol designed for constrained IoT sensors operating over UDP. It is designed to be highly reliable in data parsing and observation, focusing on capturing and documenting network behaviors rather than utilizing connection overhead (such as TCP handshakes) to hide failures. This allows the client (sensor node) to remain highly effcient while pushing complexity (jitter handling, gap detection, logging) to the server.

The project was developed as part of CSE361 — Computer Networking (Fall 2025) by Team 8 at the Faculty of Engineering, Ain Shams University.

## Features

- **Compact Protocol:** An 11-byte bit-packed binary header (including a 2-byte checksum) perfectly suited for IoT devices acting under bandwidth constraints.
- **Stateless Reliability Analysis:** Instead of retransmitting lost packets (no ARQ), CTP relies on the server to report sequence gaps, providing real-time data flow without head-of-line blocking.
- **Jitter Compensation:** The server employs a reordering buffer sorting packets based on custom timestamps (millisecond precision) to restore packet order in unreliable networks. 
- **Configurable Batching:** Supports "Direct Mode" (transmit immediately after sensor reading) or "Batching Mode" (aggregate multiple sensor readings to minimize header overhead, max 16 per packet).
- **Liveness Monitoring:** Incorporates an explicit HEARTBEAT mechanism (default 5s idle) to let the server distinguish between an absent node and a node missing active sensor data.
- **Automated Network Testing:** Built-in `Run.sh` bash script evaluating resilience under emulated network impairments via `tc netem` (delays, duplicate packet rates, jitter, packet loss).

## Repository Structure

- `Code files/Client.py`
  The simulated IoT sensor node. It generates telemetry data (Temperature, Humidity, Voltage) with artificial drifting, manages batch buffers, formats CTP standard packets, and pushes UDP traffic to the collector.
- `Code files/Server.py`
  The analytics server. It receives protocol packets, evaluates structural checksums, logs and manages jitter via temporal reordering buffers, identifies duplicated packets/gaps, tracks liveness state per-device, and logs the parsed events to structured `.csv` reports for monitoring.
- `Code files/Run.sh`
  Automated bash environment script used extensively to benchmark the protocol against simulated loss and delay profiles like `tc qdisc add dev lo root netem loss 5%`, orchestrating pcaps via `tcpdump`.
- `MINI RFC.pdf`
  The Mini Request for Comments (v1.0) defining the packet format, state machine diagrams, limits, and behavior guidelines.
- `Report and presentation/Team_8_CTP_Report.pdf`
  Comprehensive review analyzing CPU footprint, protocol efficiency, logging pipeline mechanics, testbed specifications, and experimental results tracking the protocol behavior across varying conditions.

## Protocol Specification Snippet (CTP v1.0)

| Offset | Field Name | Size (Bits) | Description |
|---|---|---|---|
| 0 | Device ID | 16 | Unique sensor node identifier. |
| 2 | Seq Num | 16 | Monotonic counter wrapping at 65535. |
| 4 | Timestamp | 32 | Milliseconds since Custom Epoch (Dec 1, 2025). |
| 8 | Ver / Type | 8 | Packed Bit [Version (4 bits) / Message Type (4 bits)]. |
| 9 | Checksum | 16 | Integrity verify against Header + Payload. |

## Quick Start
### Prerequisites:
- Python 3.x
- `iproute2` and `tcpdump` required for the `Run.sh` Linux testing environment.

### Running the System
Start the Server:
```bash
python3 Code\ files/Server.py --port 12000 --output telemetry_log.csv
```

Start a telemetry Client:
```bash
python3 Code\ files/Client.py --id 101 --host localhost --port 12000 --interval 1.0 --batch 1
```

### Running the Evaluation Suite (Linux)
The bash script utilizes the Linux Kernel's traffic control systems and requires correct permissions:
```bash
bash Code\ files/Run.sh
```

## Team 8 Members
* Ahmed Mohamed Al Amin (22P0137)
* Mohamed Yehia Zakaria (22P0064)
* Jana Hany Elshafie (22P0235)
* Jana Sameh Samir (22P0237)
* Seif Elhusseiny (22P0215)
* Youssef Tarek Kamal (22P0236)
