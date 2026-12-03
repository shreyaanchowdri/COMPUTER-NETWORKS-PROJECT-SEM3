# Intelligent Network Fault Injection, Root-Cause Diagnosis & Automated Recovery Framework

A deterministic, rule-based **network simulation, fault-injection, root-cause diagnosis, and self-healing framework** built with **Python**, **NetworkX**, **Tkinter**, and **Matplotlib**.

It pairs a **Cisco Packet Tracer–inspired visual workspace** (`main.py`) with a **Windows CMD–style simulated network terminal** (`network_terminal.py`) operating on the same live graph topology.

---

## Table of Contents
1. [Core Idea & Operational Lifecycle](#1-core-idea--operational-lifecycle)
2. [Default Network Topology](#2-default-network-topology)
3. [Repository File Guide](#3-repository-file-guide)
4. [Quick Start: Setup, Launch & Tests](#4-quick-start-setup-launch--tests)
5. [GUI Walkthrough](#5-gui-walkthrough)
6. [Simulated Network Terminal Commands](#6-simulated-network-terminal-commands)
7. [Fault Types & Demonstration Scenarios](#7-fault-types--demonstration-scenarios)
8. [Key Algorithms & Formulas](#8-key-algorithms--formulas)
9. [Known Scope & Limitations](#9-known-scope--limitations)

---

## 1. Core Idea & Operational Lifecycle

The framework enforces strict separation of concerns—specifically, **monitoring and diagnosis never read injected fault labels or ground-truth metadata**. Every diagnosis comes strictly from observed network state.

```text
Topology Setup / Edit
        │
        ▼
Transactional Fault Injection (scenario_manager.py / fault_injection.py)
  • Fault records tracked separately in FaultRegistry (FLT-XXXX, SCN-XXXX)
        │
        ▼
Pure Telemetry Monitoring (monitoring.py)
  • Link states, latency, packet loss, gateway/DNS probes, graph partitions
        │
        ▼
Explainable Root-Cause Diagnosis (diagnostics.py)
  • Evaluates all 5 fault rules independently -> DIAG-XXXX findings + confidence
        │
        ▼
Read-Only Global Recovery Planning (recovery_planner.py)
  • Multi-objective route scoring + dependency-ordered actions
        │
        ▼
Hybrid Decision Governance (decision_engine.py)
  • Risk score (0–100) + HYBRID / FULLY_MANUAL / AUTOMATIC_SAFE policy
        │
        ▼
Coordinated Recovery & Verification (recovery.py)
  • Snapshot -> Gateway -> DNS -> Reroute (failed links stay DOWN)
  • Probe packet burst + independent verification + atomic rollback on failure
        │
        ▼
Analytics & Audit Logging (analytics_engine.py / audit_logger.py)
  • 6 Matplotlib charts, MTTR tracking, JSON/CSV exports
```

---

## 2. Default Network Topology

`build_network()` in `network_model.py` initializes a 5-node diamond multi-path Layer-3 topology:

```text
                    [R2] (10.0.1.1/24)
                   /                  \
       Cost 1, 3ms                     Cost 1, 3ms
                 /                      \
[PC1] -------- [R1]                    [Server]
192.168.1.10   192.168.1.1             172.16.0.10
  Cost 1, 2ms    \                      /
                  \                    /
       Cost 2, 4ms                    Cost 2, 4ms
                    \                /
                    [R3] (10.0.2.1/24)
```

- **Primary Baseline Route:** `PC1 -> R1 -> R2 -> Server` (Total Cost: `3`, Latency: `8 ms`)
- **Backup Redundant Route:** `PC1 -> R1 -> R3 -> Server` (Total Cost: `5`, Latency: `10 ms`)
- You can also add custom `PC`, `Laptop`, `Router`, `Switch`, and `Server` devices, connect/disconnect links, and save/load topologies as JSON.

---

## 3. Repository File Guide

### Core Simulation & Topology
| File | Role |
|---|---|
| `network_model.py` | NetworkX graph model (`build_network`), device/link CRUD, IPv4 subnet & gateway resolution (`resolve_gateway_node`), simple-path route discovery (`discover_routes`), active forwarding path management (`get_active_route` / `set_active_route`), and JSON topology save/load. |
| `metrics.py` | Summarizes route reachability, hop count, cost, average/total latency, max link loss, and execution timings (`make_metrics`). |

### Fault Injection & Lifecycle Tracking
| File | Role |
|---|---|
| `fault_registry.py` | Centralized lifecycle registry (`FaultRegistry`, `FaultRecord`, `FaultStatus`) generating `FLT-XXXX` and `SCN-XXXX` IDs. Strictly isolated from `diagnostics.py`. |
| `fault_injection.py` | Single-fault scenario injectors (`inject_fault`, `reset_faults`) and UI-to-backend scenario mappings (`SCENARIOS`, `UI_SCENARIOS`). |
| `scenario_manager.py` | Atomic multi-fault batch injection (`inject_fault_batch`), pre-validation, and snapshot/restore primitives (`capture_network_snapshot`, `restore_network_snapshot`). |

### Monitoring, Diagnosis & Planning
| File | Role |
|---|---|
| `monitoring.py` | Pure observation collector (`collect_observations`), connected-component partition analyzer (`analyze_network_partitions`), probabilistic path loss calculator, and Report A formatter. |
| `diagnostics.py` | Evidence-based IF-THEN diagnosis engine (`diagnose`, `DiagnosticFinding`) evaluating all 5 fault classes without early exit, producing `DIAG-XXXX` findings, calibrated confidences, and secondary symptom (`Network partition`) links. |
| `recovery_planner.py` | Strictly read-only planner (`generate_recovery_plan`, `RecoveryPlan`, `RecoveryAction`) ranking candidate routes via `evaluate_route_multi_objective` and ordering fixes by dependency (Gateway → DNS → Reroute). |

### Self-Healing Execution, Governance & Analytics
| File | Role |
|---|---|
| `recovery.py` | Coordinated recovery executor (`recover`), fault-bypass enforcement (severed links remain `DOWN`), synthetic probe packet simulator (`transmit_test_packets`), and automatic snapshot rollback on verification failure. |
| `decision_engine.py` | Hybrid governance layer (`DecisionEngine`, `OperatingPolicy`: `HYBRID`, `FULLY_MANUAL`, `AUTOMATIC_SAFE`), 0–100 risk scoring (`calculate_risk_score`), multi-strategy generation, and operator approval/rejection (`DEC-XXXX`). |
| `analytics_engine.py` | Tracks telemetry history (`TelemetryDataPoint`), scenario probe tests (`ScenarioTestRecord`), MTTR, and renders 6 live Matplotlib charts with CSV/PNG export. |
| `audit_logger.py` | Records execution audits (`EXEC-XXXX`), before/after metric deltas, rollback flags, and JSON/CSV exports. |

### User Interfaces & Testing
| File | Role |
|---|---|
| `main.py` | Main desktop application: Packet Tracer–style interactive canvas (drag/drop, Undo/Redo, Copy/Paste, status colors & warning halos), 8-card KPI bar, and 8-tab operator dashboard. |
| `network_terminal.py` | Interactive Windows CMD–style terminal (`NetworkTerminal`, `Ctrl+T` in GUI) sharing the live NetworkX graph with the GUI. |
| `tests/test_project.py` | Automated `unittest` regression suite covering baseline topology, fault isolation, multi-fault injection, diagnosis, planning, recovery, terminal, decision engine, and dashboard logic. |

### Documentation & Reports
| File | Role |
|---|---|
| `PROJECT_REPORT.md` | Detailed technical architecture & stage-by-stage design documentation. |
| `AMRITA_END_SEMESTER_PROJECT_REPORT.md` | Academic project report (also exported in `.docx` / `.html`). |
| `TEST_RESULTS.txt` | Saved `unittest` execution output log. |
| `FINAL_SUBMISSION_CHECKLIST.txt` | Stage verification checklist. |

---

## 4. Quick Start: Setup, Launch & Tests

### Prerequisites
- **Python 3.10+** (includes `tkinter` and `unittest` in standard library; on minimal Linux distros, ensure `python3-tk` is installed)
- Third-party packages listed in `requirements.txt`: `networkx`, `matplotlib`

### 1. Install Dependencies
```bash
pip install -r requirements.txt
```

### 2. Launch the Visual Simulation Workspace
```bash
python main.py
```

### 3. Run the Automated Test Suite
```bash
python -m unittest discover -s tests -v
```

---

## 5. GUI Walkthrough

When `python main.py` opens:
1. **Top Toolbar:** Switch tools (`Select`, `Move`, `Connect`, `Delete`), Undo/Redo/Copy/Paste, select `Source`, `Target`, and probe `Packets` (`5`, `10`, `20`), or open the **Terminal** (`Ctrl+T`).
2. **KPI Bar:** Displays live counts for Devices, Links, Active Faults, Critical Findings, Service Availability (`AVAILABLE` / `UNAVAILABLE`), Network Health (`HEALTHY` / `DEGRADED` / `CRITICAL`), and active route.
3. **Left / Right Panels:**
   - **Topology Canvas:** Healthy links appear green/normal; severed links turn red (`DOWN`); high-latency/lossy links show warning halos.
   - **Device & Link Inspector:** Click any node or edge to inspect/edit IP, subnet mask, default gateway, link latency, packet loss, or status.
   - **Multi-Fault & Active Faults Tabs:** Inject predefined or custom multi-fault batches and inspect/clear `FLT-XXXX` records.
4. **Bottom Operator Tabs:**
   - `Diagnosis & Telemetry` (Report A & Report B)
   - `Recovery & Verification` (probe delivery results, `EXEC-XXXX` execution status)
   - `Multi-Route Matrix`
   - `Performance`
   - `Event Log`
   - `Recovery Planner` (candidate/rejected routes & action dependencies)
   - `Audit & Analytics`
   - `Network Analytics & Trends` (6 Matplotlib graphs: latency trends, link/e2e packet loss, availability/scenario delivery, fault distribution, MTTR, and route comparison)

---

## 6. Simulated Network Terminal Commands

Press **`Ctrl+T`** (or click **Terminal**) in the GUI to open `C:\NETWORK\<host>>`:

| Command | Example | Purpose |
|---|---|---|
| `help` / `?` | `help` | List supported terminal commands |
| `cls` / `clear` | `cls` | Clear terminal screen |
| `hostname` | `hostname` | Show current device context |
| `connect` | `connect Server` | Switch terminal host context |
| `ipconfig [/all]` | `ipconfig /all` | Show IP, subnet mask, gateway, and DNS server |
| `ping` | `ping Server` | Simulate ICMP echo probes and RTT/loss stats |
| `tracert` | `tracert Server` | Show active forwarding hops to destination |
| `nslookup` | `nslookup server.local` | Test simulated DNS resolver availability |
| `show devices` | `show devices` | List all nodes and interface IPs |
| `show links` | `show links` | List link status, latency, and packet loss |
| `show routes` | `show routes` | List discovered paths from current host |
| `show plan` | `show plan` | Show pre-execution recovery plan & route rankings |
| `show decisions` | `show decisions` | List Decision Engine records (`DEC-XXXX`) |
| `show pending` | `show pending` | List decisions awaiting operator approval |
| `diagnose` | `diagnose` | Run observation-based diagnosis from CLI |
| `recover` | `recover` | Run coordinated automated recovery from CLI |
| `approve` | `approve DEC-0001` | Approve a pending recovery decision |
| `reject` | `reject DEC-0001 <reason>` | Reject a pending recovery decision |
| `execute` | `execute DEC-0001` | Execute an approved decision with rollback safety |
| `monitor` | `monitor FLT-0001` | Inspect telemetry/state for a specific fault |
| `exit` | `exit` | Close terminal window |

---

## 7. Fault Types & Demonstration Scenarios

### Supported Fault Modes
- **Link Failure:** Sets edge `status = "DOWN"` (e.g., `R2-Server` cut).
- **Incorrect Default Gateway:** Configures an invalid or off-subnet host gateway.
- **DNS Service Failure:** Sets `dns_available = False` while raw IP transport remains testable.
- **High Latency:** Elevates link `latency_ms` above threshold (default `100.0 ms`).
- **Packet Loss:** Sets link `packet_loss` (`0–100%`) above threshold (default `0.0%`).
- **Atomic Multi-Fault Batch:** Applies multiple faults together with pre-validation and rollback.

### Key Validated Behaviors
- **Fault Bypass (No Fake Physical Repair):** Severed links stay `DOWN`; traffic is rerouted over surviving paths.
- **Coordinated Multi-Fault Ordering:** Fixes gateway first, then DNS, then reroutes traffic.
- **Honest Partition Handling:** When all paths between source and destination are severed, local config fixes still apply if valid, while overall recovery reports `RECOVERY UNAVAILABLE` / `PARTIAL RECOVERY`.
- **Service Already Maintained:** If a cut link is not on the active forwarding path, `0` unnecessary actions are executed (`SERVICE MAINTAINED`).
- **Rollback Safety:** If post-recovery execution fails, the pre-execution snapshot is automatically restored.

---

## 8. Key Algorithms & Formulas

### 1. Multi-Objective Route Optimization (`recovery_planner.py`)
Under the default `BALANCED` policy, every usable loopless route $r$ is scored (lower is better):

$$\text{Score}(r) = 0.25\,\frac{C(r)}{\max C} + 0.35\,\frac{L(r)}{\max L} + 0.30\,P_{\text{loss}}(r) + 0.10\,\frac{H(r)}{\max H}$$

Alternative policies: `MIN_COST`, `MIN_LATENCY`, `MIN_PACKET_LOSS`, `MIN_HOP_COUNT`.

### 2. Probabilistic End-to-End Packet Loss (`monitoring.py`, `network_model.py`)
For a path with edge drop probabilities $p_1, p_2, \dots, p_k \in [0, 1]$:

$$P(\text{e2e Loss}) = 1 - \prod_{i=1}^{k} (1 - p_i)$$

### 3. Hybrid Risk Assessment (`decision_engine.py`)
$$\text{RiskScore} = 10 + \Delta_{\text{Severity}} + \Delta_{\text{Reversibility}} + \Delta_{\text{RouteQuality}} + \Delta_{\text{Strategy}}$$
Under `HYBRID` policy, actions with $\text{RiskScore} \le 40$ can auto-execute (`AUTO_EXECUTE`), while higher-risk actions require explicit approval (`REQUIRES_APPROVAL`).

---

## 9. Known Scope & Limitations
- **Software Graph Simulation:** Models devices/links in NetworkX rather than controlling real hardware/SDN controllers (no Netmiko, SNMP, OpenFlow, or P4).
- **Simplified Layer-2/Layer-3 Abstraction:** Undirected graph with a single IP/gateway per node and one global `active_path` (no per-router RIB/FIB tables, ECMP, VLANs, ACLs, NAT, or BGP).
- **Global DNS Flag & Always-UP Nodes:** DNS health is tracked via a graph-level boolean, and nodes do not crash independently of links.
- **Static Thresholds & Closed Rule Set:** Uses fixed latency/loss thresholds and 5 predefined diagnostic rules.
- **Path Enumeration Scaling:** `discover_routes` uses `nx.all_simple_paths`, which is fast on small topologies but scales factorially on large dense meshes.
