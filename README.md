# Digital Systems & Computer Architecture Lab

A comprehensive collection of **Proteus 8** circuit simulations for **Digital Systems Design** and **Computer Architecture Lab** coursework.  
This repository contains **7 hands-on projects** covering gate-level combinational logic, binary adders/subtractors, Boolean SOP circuits, synchronous/up-down counters (`74LS193`), sequential flip-flop networks, and BCD-to-7-segment display drivers.

**Student:** Sobhan Rasoulzadeh Asl ([Sobhan-SRZA](https://github.com/Sobhan-SRZA))  
**Course:** Digital Systems & Computer Architecture Lab  
**Instructor:** Saeed Bayramzadeh (Saeid Bayramzadeh)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Tools & Prerequisites](#tools--prerequisites)
- [Projects](#projects)
- [How to Run the Projects](#how-to-run-the-projects)
- [Libraries & ICs Used](#libraries--ics-used)
- [Notes](#notes)
- [Author](#author)
- [License](#license)

---

## 📖 Overview

This repository contains practical hardware simulation projects for the Digital Systems Design and Computer Architecture Lab.  
Projects range from basic logic gates and arithmetic units to counters and 7-segment display circuits, including:

- Gate-level 1-bit full adder
- Controlled 4-bit adder/subtractor using `7483`
- Sum-of-Products (SOP) combinational logic evaluation
- 4-bit up and down counters using `74LS193`
- Clocked sequential logic with flip-flops driving a 7-segment display
- Dual 7-segment display driven by `74LS` logic and `74LS47` decoders

All schematics were designed and simulated in **Proteus 8** (`.pdsprj`).

---

## 📁 Project Structure

```text
digital-systems-computer-architecture-lab/
├── README.md
├── 01-full-adder-gates/
├── 02-4bit-adder-subtractor-7483/
├── 03-sop-boolean-circuit/
├── 04-counter-74ls193-down/
├── 05-counter-74ls193-up/
├── 06-sequential-fsm-7segment/
└── 07-dual-7segment-display-74ls47/

```

Each project folder typically contains:

```text
xx-project-name/
├── preview.png            # Simulation screenshot
└── circuit.pdsprj         # Proteus 8 project file

```

---

## 🛠️ Tools & Prerequisites

| Tool | Purpose |
| --- | --- |
| **Proteus 8** | Circuit schematic capture & interactive simulation |
| **TTL / CMOS Libraries** | Standard `74LS`, `7483`, and `40xx` logic components |

---

## 📚 Projects

### 01 – Full Adder (Gate-Level)

**Link:** [01-full-adder-gates](/01-full-adder-gates)

Gate-level 1-bit binary full adder using `XOR`, `AND`, and `OR` gates with inputs `X`, `Y`, and `CIN`, producing Sum (`S`) and Carry (`C`).

* **Preview:**
![Preview](/01-full-adder-gates/preview.png)

---

### 02 – 4-Bit Adder/Subtractor (`7483`)

**Link:** [02-4bit-adder-subtractor-7483](/02-4bit-adder-subtractor-7483)

4-bit arithmetic unit combining a `7483` adder IC with `XOR` gates so the control input `S` selects between addition and subtraction on operands `A0–A3` and `B0–B3`.

* **Preview:**
![Preview](/02-4bit-adder-subtractor-7483/preview.png)

---

### 03 – Combinational SOP Logic Circuit

**Link:** [03-sop-boolean-circuit](/03-sop-boolean-circuit)

Sum-of-Products (SOP) combinational network built from `NOT` inverters, 3-input `AND` gates (`AND_3`), and a 4-input `OR` gate (`OR_4`) with logic state probes.

* **Preview:**
![Preview](/03-sop-boolean-circuit/preview.png)

---

### 04 – 4-Bit Down Counter (`74LS193`)

**Link:** [04-counter-74ls193-down](/04-counter-74ls193-down)

Presettable up/down counter configured in down-counting mode using `74LS193`, current-limiting resistors, and LED indicators on `Q0–Q3`.

* **Preview:**
![Preview](/04-counter-74ls193-down/preview.png)

---

### 05 – 4-Bit Up Counter (`74LS193`)

**Link:** [05-counter-74ls193-up](/05-counter-74ls193-up)

`74LS193` counter configured for up-counting operation with LED readouts on `Q0–Q3`.

* **Preview:**
![Preview](/05-counter-74ls193-up/preview.png)

---

### 06 – Sequential Logic with 7-Segment Display

**Link:** [06-sequential-fsm-7segment](/06-sequential-fsm-7segment)

Clocked sequential circuit utilizing `4013` and `4027` flip-flops alongside `XOR`, `AND`, and `OR` gates to drive a 7-segment display.

* **Preview:**
![Preview](/06-sequential-fsm-7segment/preview.png)

---

### 07 – Dual 7-Segment Display (`74LS47`)

**Link:** [07-dual-7segment-display-74ls47](/07-dual-7segment-display-74ls47)

4-input (`A, B, C, D`) combinational logic network built with `74LS` gates feeding two `74LS47` BCD-to-7-segment decoder/drivers.

* **Preview:**
![Preview](/07-dual-7segment-display-74ls47/preview.png)

---

## 🚀 How to Run the Projects

1. Open the corresponding `.pdsprj` file in **Proteus 8**.
2. Verify logic state inputs (`LOGICSTATE`) or clock/button controls as shown in each schematic.
3. Start the interactive simulation and observe outputs on probes, LEDs, or 7-segment displays.

---

## 📦 Libraries & ICs Used

### TTL / Arithmetic & Display

* `7483` (4-bit binary full adder)
* `74LS193` (synchronous 4-bit up/down counter)
* `74LS47` (BCD-to-7-segment decoder/driver)
* `74LS04` / `74LS08` / `74LS32` (standard logic families)

### CMOS / Sequential & Gates

* `4013` (dual D flip-flop)
* `4027` (dual JK flip-flop)
* Generic `XOR`, `AND_3`, `OR_4`, `NOT` gates

---

## 📝 Notes

* All circuits are simulated in **Proteus 8**.
* Use relative paths (`./folder/preview.png`) so previews render reliably on GitHub.
* Consider cropping or blurring course/student header text in schematics before publishing publicly if desired.

---

## 👤 Author

**Sobhan Rasoulzadeh Asl**

GitHub: [Sobhan-SRZA](https://github.com/Sobhan-SRZA)

---

## 📜 License

This repository is for **educational purposes**.