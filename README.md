# PicoRV32 RTL-to-GDSII Implementation (SkyWater 130nm)

Physical design implementation of the open-source **PicoRV32** RISC-V (RV32I) processor core targeting the **SkyWater 130nm (`sky130_fd_sc_hd`)** standard-cell library using the open-source **OpenLane / OpenROAD** RTL-to-GDSII flow.

This repository packages the RTL source, testbench, baseline placed/routed DEF, OpenROAD/OpenSTA timing report, KLayout and OpenROAD visual proofs, RTL simulation waveforms, and an honest technical summary suitable for physical design review.

---

## Tools & Technology

- **Design:** PicoRV32 (RISC-V RV32I processor core)
- **Process / PDK:** SkyWater 130nm (`sky130`, `sky130_fd_sc_hd` high-density standard cells)
- **Physical Design / STA:** OpenLane / OpenROAD (integrated OpenSTA; build `b16bda7e82721d10566ff7e2b68f1ff0be9f9e38` recorded in the timing report)
- **Layout Inspection:** KLayout 0.30.0
- **RTL Simulation:** GTKWave & ModelSim Intel FPGA Starter Edition 10.5b
- **Layout Export Script:** OpenROAD GUI Tcl (`scripts/export.tcl`)
- **RTL Schematic Reference:** Intel Quartus Prime 17.1 RTL Viewer (`docs/rtl_schematic_quartus.pdf`, schematic export only — not used for Sky130 ASIC implementation)

---

## Baseline Physical Design Results

| Metric | Value | Source |
| :--- | :--- | :--- |
| **Die Size** | 410.68 µm × 410.68 µm | Provided / `picorv32_100mhz.def` |
| **Die Area** | 0.169 mm² | Provided (`410.68 × 410.68 µm²`) |
| **Core Utilization** | 50% | Provided |
| **Placement Density** | 0.55 | Provided |
| **Target Clock Period** | 10 ns (100 MHz) | Provided / `picorv32_sta.rpt` |
| **Setup WNS** | –1.10 ns (critical path slack: –1.096 ns) | Provided / `picorv32_sta.rpt` |
| **Setup TNS** | –44.85 ns | Provided / `picorv32_sta.rpt` |
| **Hold Timing** | Meeting (+0.413 ns reported min-path slack) | Provided / `picorv32_sta.rpt` |
| **Setup Clock Skew** | –0.01 ns | `picorv32_sta.rpt` |
| **Standard-Cell Rows** | 143 (`unithd`) | `picorv32_100mhz.def` |
| **DEF Components** | 8,570 | `picorv32_100mhz.def` |
| **DEF I/O Pins** | 409 | `picorv32_100mhz.def` |
| **DEF Signal Nets** | 8,564 | `picorv32_100mhz.def` |

See [`docs/technical_summary.md`](docs/technical_summary.md) for the critical-path breakdown and observations.

---

## Repository Structure

```text
picorv32_sky130_pd/
├── README.md                              # Project overview, metrics, visuals, limitations
├── .gitignore                             # EDA temp files, PDK collateral, OS artifacts
├── rtl/
│   ├── picorv32.v                         # PicoRV32 RTL source (ISC license header preserved)
│   └── testbench.v                        # PicoRV32 verification testbench (public domain)
├── constraints/                           # Reserved for SDC timing constraints (.gitkeep)
├── configs/                               # Reserved for OpenLane/OpenROAD configs (.gitkeep)
├── reports/
│   ├── timing/
│   │   └── picorv32_sta.rpt               # OpenROAD / OpenSTA baseline timing report
│   ├── synthesis/                         # Reserved for Sky130 / Yosys synthesis logs (.gitkeep)
│   └── routing/                           # Reserved for routing / DRC / LVS reports (.gitkeep)
├── results/
│   ├── baseline/
│   │   └── picorv32_100mhz.def            # Baseline routed DEF (410.68 µm × 410.68 µm)
│   └── final_gds/                         # Reserved for final GDSII output (.gitkeep)
├── proofs/
│   ├── 01_full_layout_klayout.png         # Full-die layout in KLayout 0.30.0
│   ├── 02_openroad_placement_power.png    # OpenROAD placement & power/ground/clock view
│   ├── 03_detailed_routing_klayout.png    # Zoomed detailed routing (met2–met4) in KLayout
│   ├── 04_timing_report_opensta.png       # OpenSTA min-path hold check & WNS/TNS summary
│   ├── 05_openroad_routed_gui.png         # OpenROAD full routed layout with layer legend
│   ├── 06_rtl_sim_gtkwave.png             # GTKWave RTL simulation waveform
│   └── 07_rtl_sim_modelsim.png            # ModelSim RTL simulation waveform
├── docs/
│   ├── technical_summary.md               # Results table, critical path notes, next steps
│   └── rtl_schematic_quartus.pdf          # 5-page Quartus RTL Viewer schematic (reference only)
└── scripts/
    └── export.tcl                         # OpenROAD GUI screenshot export script
```

> **Note:** Empty directories contain `.gitkeep` placeholders for artifacts not yet exported into this repository (`.sdc`, OpenLane `config.json`, Yosys synthesis logs, DRC/LVS sign-off reports, and final `.gds`).

---

## Screenshots & Visual Proofs

### 1. Full Layout (KLayout 0.30.0)
![Full Layout in KLayout](proofs/01_full_layout_klayout.png)

### 2. Placement & Power / Ground / Clock (OpenROAD)
![OpenROAD Placement and Power](proofs/02_openroad_placement_power.png)

### 3. Detailed Routing Zoom — `met2`–`met4` (KLayout 0.30.0)
![Detailed Routing in KLayout](proofs/03_detailed_routing_klayout.png)

### 4. Baseline Timing Report — Hold MET / Setup WNS –1.10 ns (OpenSTA)
![OpenSTA Timing Report](proofs/04_timing_report_opensta.png)

### 5. Full Routed View with Layer Legend (OpenROAD GUI)
![OpenROAD Routed GUI](proofs/05_openroad_routed_gui.png)

### 6. RTL Simulation Waveforms
![GTKWave RTL Simulation](proofs/06_rtl_sim_gtkwave.png)
![ModelSim RTL Simulation](proofs/07_rtl_sim_modelsim.png)

---

## How to Reproduce (High-Level)

1. Install **OpenLane** (or **OpenROAD**) with the **SkyWater 130nm PDK** (`sky130_fd_sc_hd`) via `open_pdks` / `volare`.
2. Provide `rtl/picorv32.v` as the top-level design (`picorv32`), configure a `10 ns` clock on `clk`, target `50%` core utilization and `0.55` placement density, and run the RTL-to-GDSII flow (synthesis → floorplan/PDN → placement → CTS → routing → STA/DRC/LVS/GDS).
3. Inspect the committed DEF visually in **KLayout** (with Sky130 technology/LEF loaded) or **OpenROAD GUI**:
   ```bash
   openroad -gui scripts/export.tcl
   ```
   *(Update the LEF/TLEF/DEF paths inside `scripts/export.tcl` to match your local PDK and workspace directory.)*

---

## Limitations & Honest Notes

- **Single timing corner:** Timing results reflect a single nominal OpenROAD/OpenSTA corner; multi-corner, OCV, and full sign-off STA have not been run.
- **Open-source EDA flow:** Implemented with OpenLane / OpenROAD rather than commercial sign-off tools (e.g., Innovus/ICC2, PrimeTime, Calibre).
- **Open setup timing violations on baseline run:** At the 10 ns target period, baseline setup timing in `reports/timing/picorv32_sta.rpt` and `proofs/04_timing_report_opensta.png` is **not closed** (`WNS –1.10 ns`, `TNS –44.85 ns`). The critical path is dominated by a high-fanout flop (`_14895_/Q`, fanout `267`).
- **Routing warnings present:** `reports/timing/picorv32_sta.rpt` logs `GRT-0026` (`Missing route to pin ...`) warnings up to OpenROAD's message limit (1,000 printed). These must be resolved before claiming tapeout readiness.
- **Unverified DRC / missing GDS:** The source DRC file (`picorv32_drc_100mhz.rpt`) was 0 bytes, and final `.gds`, `.sdc`, OpenLane `config.json`, and Sky130/Yosys synthesis logs were not present in the source folders at commit time. No claim of DRC/LVS cleanliness is made.
- **PDK collateral excluded:** SkyWater 130nm LEF/TLEF files are intentionally omitted from Git and should be obtained from the official `open_pdks` / `volare` distribution.
- **FPGA reference excluded:** Intel Quartus Prime Cyclone 10 LP project/synthesis files were kept out of the ASIC `reports/synthesis/` folder to avoid conflating FPGA and Sky130 ASIC results.

---

## License Note

- **PicoRV32 RTL (`rtl/picorv32.v`):** Copyright (C) 2015 Claire Xenia Wolf (`claire@yosyshq.com`), distributed under the **ISC License**. The original copyright and permission notice are preserved intact at the top of `rtl/picorv32.v`.
- **Testbench (`rtl/testbench.v`):** Released into the public domain (per its file header).
- **SkyWater 130nm PDK:** Not bundled in this repository; obtain separately under the Apache-2.0 License from the SkyWater PDK / `open_pdks` project.
