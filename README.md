![PLC](https://img.shields.io/badge/PLC-Omron%20CX--Programmer-005EB8?style=for-the-badge&logo=omron&logoColor=white)
![HMI](https://img.shields.io/badge/HMI-CX--Designer-0082C9?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-Ladder%20Logic%20(IEC%2061131--3)-2E7D32?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-State--Machine%20Control-F57C00?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

**Tags:** `omron-plc` • `cx-programmer` • `cx-designer` • `ladder-logic` • `hmi` • `industrial-automation` • `traffic-light-control` • `state-machine`

# 🚦 3-Way Traffic Light Control System (Omron PLC & HMI)

A 3-way intersection traffic light control simulation built with **Omron CX-Programmer** and integrated with a **CX-Designer HMI**. This project implements a **State-Machine Sequential Control** architecture featuring real-time dynamic timer configuration via Data Memory (`D1`–`D5`), multi-lane safety interlocking, and an **All-Red Safety Delay** between lane transitions.

---

## 🎯 Key Features

* **State-Machine Sequential Control (`State 1` – `State 3`):** Structures the traffic cycle across three lanes using 12 cascading timers (`TIM000` – `TIM011`), covering *Yellow Pre-Green*, *Green*, *Yellow Post-Green*, and *All-Red Delay* phases.
* **Real-Time Dynamic Timing via HMI (`D1` – `D5`):** Allows operators to adjust Green light durations per lane (`D_Green1`–`D_Green3`), Yellow transition duration (`D_Yellow`), and All-Red safety delay (`D_Delay`) directly from the HMI without modifying the PLC ladder logic.
* **Automatic First-Cycle Initialization (`A200.11`):** Utilizes the `P_First_Cycle` system flag to automatically load default timing parameters (`#100` / 10s for Green, `#30` / 3s for Yellow and Delay) upon switching the PLC to `RUN` mode.
* **Multi-Lane Safety Interlock & Master Reset:** Protects each lane's green signal using layered Normally Closed (NC) interlock contacts from the opposing lanes to prevent conflicting green signals, paired with a master `STOP` button (`W0.01`) for instant system reset.

---

## 📊 Timing Diagram (`TIM000` – `TIM011`)

The control sequence is mapped into a 12-step timing chart divided into three operational states (`State 1`, `State 2`, and `State 3`), ensuring clear intersection transitions:

<img width="3979" height="1379" alt="Time Diagram (pdf io)" src="https://github.com/user-attachments/assets/b00456fe-aaa7-4eb0-96e1-3d08d3f02291" />

---

## 🖥️ Operator Interface (CX-Designer HMI)

The HMI screen provides real-time visual monitoring of **LANE 1, LANE 2, and LANE 3**, master **START / STOP** controls, and numeric input fields for dynamic duration tuning.

<img width="1024" height="768" alt="screen0000" src="https://github.com/user-attachments/assets/fbdbfe9c-ffa5-430d-8170-9ee722530a57" />


---

## 🎥 Simulation Demo Video

Watch the full real-time integrated simulation between **CX-Programmer** and **CX-Designer HMI** (including live dynamic timer adjustments) via Google Drive:

👉 **[Watch Simulation Demo on Google Drive](https://drive.google.com/file/d/1V-gNjjYuHvg3mq8uchtq4HHPU0Vp-cz2/view?usp=sharing)**

## 🗂️ Memory & Symbol Addressing

| Category | Symbol | Address | Data Type | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Master Control** | `ON` / `OFF` | `W0.00` / `W0.01` | `BOOL` | Master Start and Stop pushbuttons from the HMI |
| **System Status** | `State_ON` | `W0.02` | `BOOL` | Latching bit indicating an active operating cycle |
| **System Flag** | `P_First_Cycle` | `A200.11` | `BOOL` | First scan flag to initialize default timer values (`MOV`) |
| **Phase Markers** | `State1` – `State3` | `W10.00` – `W10.02` | `BOOL` | Active state flags for Lane 1, Lane 2, and Lane 3 |
| **Lane 1 Lights** | `Red1`, `Yellow1`/`1_2`, `Green1` | `W1.01`, `W1.02`/`1.12`, `W1.03` | `BOOL` | Internal control bits for Lane 1 indicators |
| **Lane 2 Lights** | `Red2`, `Yellow2`/`2_2`, `Green2` | `W2.01`, `W2.02`/`2.12`, `W2.03` | `BOOL` | Internal control bits for Lane 2 indicators |
| **Lane 3 Lights** | `Red3`, `Yellow3`/`3_2`, `Green3` | `W3.01`, `W3.02`/`3.12`, `W3.03` | `BOOL` | Internal control bits for Lane 3 indicators |
| **Physical Outputs** | `Yellow1_Out` – `Yellow3_Out` | `100.00` – `100.02` | `BOOL` | Physical PLC output addresses (CIO 100) |
| **Dynamic Timers** | `D_Green1` – `D_Green3` | `D1` – `D3` | `WORD` | Green light duration registers for Lanes 1, 2, and 3 |
| **Dynamic Timers** | `D_Yellow` / `D_Delay` | `D4` / `D5` | `WORD` | Yellow transition and All-Red safety delay registers |

---

## 🏗️ Ladder Logic Architecture (`Rung 0` – `Rung 30`)

1. **Initialization & Latching (`Rung 0` – `Rung 2`):** Loads initial presets into `D1`–`D5` on first scan, latches `State_ON`, and triggers the initial all-red + Lane 1 yellow pre-green state on rising edge (`↑`).
2. **Sequential Lane Cycles (`Rung 3` – `Rung 26`):** Executes `State 1` (`TIM000`–`TIM003`), `State 2` (`TIM004`–`TIM007`), and `State 3` (`TIM008`–`TIM011`) in a continuous loop.
3. **Dual-Yellow Bit Separation & Output Mapping (`Rung 27` – `Rung 29`):** Separates pre-green yellow bits (`YellowX`) from post-green yellow bits (`YellowX_2`) to avoid `SET`/`RSET` conflicts, combining them via parallel OR branches to drive physical outputs `100.00`–`100.02`.
4. **Master Reset (`Rung 30`):** Resets all active light bits immediately when `OFF` (`W0.01`) is triggered.

---

## 🚀 How to Run the Simulation

1. Open `plc_program/TrafficLight_3Way.cxp` in **Omron CX-Programmer**.
2. Launch **Start PLC-PT Integrated Simulation** (`Ctrl + Shift + W`) to link the virtual PLC with `hmi_project/TrafficLight_HMI.ipp` in **CX-Designer**.
3. Press **START** on the HMI panel to initiate the traffic cycle and test real-time duration adjustments via the numeric input fields.

## 📁 Repository Structure

```text
Omron-PLC-3Way-Traffic-Light-HMI/
├── README.md                  # Project documentation & technical overview
├── plc_program/
│   ├── TrafficLight_3Way.cxp  # Omron CX-Programmer source file
│   ├── Symbols.pdf            # Exported symbols
│   └── LadderDiagram.pdf      # Exported ladder logic diagram (Rung 0 - 30)
├── hmi_project/
│   └── TrafficLight_HMI.ipp   # Omron CX-Designer HMI project file
└── docs/
    ├── hmi_preview.jpg        # HMI interface screenshot
    └──  timing_diagram.png     # 12-step sequence timing chart (TIM0 - TIM11)
```

## 📄 License
This project is licensed under the MIT License — see the LICENSE file for details.
