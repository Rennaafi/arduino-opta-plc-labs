# Arduino Opta PLC Labs (IEC 61131-3 Structured Text)

Hands-on controls and automation exercises targeting the **Arduino Opta** micro-PLC using **IEC 61131-3 Structured Text (ST)** in **Arduino PLC IDE**. Each lab builds progressively from basic scan-cycle execution to conditional I/O routing and edge-triggered state sequencing.

---

## Platform & Environment

| Component | Specification |
| :--- | :--- |
| **Target Hardware** | Arduino Opta |
| **Runtime Target** | `ARMThumb2_VFP2` |
| **IDE** | Arduino PLC IDE |
| **Language** | IEC 61131-3 Structured Text (`ST`) |
| **Execution Task** | `Fast` (Cyclic Scan) |

---

## System Architecture

The Arduino Opta executes user logic deterministically in a continuous **Read Inputs → Execute ST → Write Outputs → Housekeeping** loop under the `Fast` task.

![Arduino Opta Scan Cycle & I/O Architecture](docs/diagrams/plc-scan-cycle.svg)

---

## Repository Structure

```text
.
├── docs/
│   └── diagrams/
│       ├── plc-scan-cycle.svg
│       ├── lab01-scan-counter.svg
│       ├── lab02-conditional-io.svg
│       └── lab03-edge-sequencer.svg
├── labs/
│   ├── 01-scan-cycle-counter/
│   │   └── MyFirstProject.plcprj
│   ├── 02-structured-text-io/
│   │   └── FirstStructuredText.plcprj
│   └── 03-edge-triggered-sequencer/
│       └── FirstStructureProject.1.plcprj
├── .gitignore
└── README.md
```

### Lab Index

| Lab | Folder | Core Concept |
| :--- | :--- | :--- |
| **Lab 01** | [`labs/01-scan-cycle-counter`](labs/01-scan-cycle-counter) | Scan-cycle counter (`cnt`) & static status LED output |
| **Lab 02** | [`labs/02-structured-text-io`](labs/02-structured-text-io) | Conditional `IF / ELSIF` branching & complementary I/O pairs |
| **Lab 03** | [`labs/03-edge-triggered-sequencer`](labs/03-edge-triggered-sequencer) | Rising-edge detection (`USER AND NOT LAST_USER`) & `pos` state sequencer |

---

## Lab 01 — Scan-Cycle Counter (`01-scan-cycle-counter`)

Demonstrates how a PLC program executes continuously on every `Fast` task scan. Two POUs (`main` and `GreenLight`) run each cycle: `main` increments a global `INT` counter (`cnt`), while `GreenLight` latches the onboard `GREEN` status LED.

![Lab 01 Scan-Cycle Counter](docs/diagrams/lab01-scan-counter.svg)

### Variables
- `cnt : INT` — Global counter incremented once per scan cycle.
- `GREEN : BOOL` — Onboard status LED output.

### Structured Text (`main` & `GreenLight`)

```iecst
(* POU: main *)
cnt := cnt + 1;

(* POU: GreenLight *)
GREEN = TRUE;
```

---

## Lab 02 — Conditional Structured Text I/O (`02-structured-text-io`)

Introduces digital input reading (`USER` pushbutton) and conditional output routing. The `BLUE` status LED mirrors `USER` directly, while channel indicator pairs (`L1`/`L2` and `L3`/`L4`) operate as complementary pairs.

![Lab 02 Conditional I/O Routing](docs/diagrams/lab02-conditional-io.svg)

### Variables
- `USER : BOOL` — Onboard pushbutton input.
- `GREEN, RED, BLUE : BOOL` — RGB status LEDs (`GREEN` fixed ON, `RED` fixed OFF, `BLUE` mirrors `USER`).
- `L1, L2, L3, L4 : BOOL` — Channel indicator outputs.

### Structured Text (`main`)

```iecst
GREEN := TRUE;
RED := FALSE;
BLUE := USER;

IF USER THEN
	L1 := TRUE;
	L2 := TRUE;
	L3 := FALSE;
	L4 := FALSE;
ELSIF NOT USER THEN
	L3 := TRUE;
	L4 := TRUE;
	L1 := FALSE
	L2 := FALSE;
END_IF;
```

> **Note:** In the saved `.plcprj` snapshot, `L1 := FALSE` is missing a trailing semicolon before `L2 := FALSE;`—keep this in mind when compiling in Arduino PLC IDE.

---

## Lab 03 — Rising-Edge Detector & Sequencer (`03-edge-triggered-sequencer`)

Implements a software rising-edge detector (`USER AND NOT LAST_USER`) so that holding the `USER` button only advances the `pos` state variable by `1` per press rather than every scan cycle. Outputs `L1`–`L4` are cleared at the top of each scan, and the active step is energized based on `pos`.

![Lab 03 Rising-Edge Detector & Sequencer](docs/diagrams/lab03-edge-sequencer.svg)

### Variables
- `USER : BOOL` — Current scan pushbutton state.
- `LAST_USER : BOOL` — Previous scan pushbutton state (latched at the end of `main`).
- `pos : INT` — Sequencer state (`0` = idle, `1..3` = `L1..L3`, `>4` wraps to `0`).
- `L1, L2, L3, L4 : BOOL` — Channel indicator outputs.

### Structured Text (`main`)

```iecst
GREEN := TRUE;
RED := FALSE;
BLUE := USER;
L1 := FALSE;
L2 := FALSE;
L3 := FALSE;
L4 := FALSE;

IF USER AND NOT LAST_USER THEN
	pos := pos + 1;
END_IF;

IF pos = 1 THEN
	L1 := TRUE;
ELSIF pos = 2 THEN
	L2 := TRUE;
ELSIF pos = 3 THEN
	L3 := TRUE;
ELSIF pos > 4 THEN
	pos := 0;
END_IF;

LAST_USER := USER;
```

---

## Opening Projects Locally

1. Open **Arduino PLC IDE**.
2. Select **File → Open Project** and choose any `.plcprj` file under `labs/`.
3. Connect to your **Arduino Opta**, build the project, and download it to the target.
