# Technical Summary — PicoRV32 on SkyWater 130nm

## 1. Baseline Implementation Results

| Parameter | Value |
| :--- | :--- |
| Design | PicoRV32 (`picorv32`) |
| Technology | SkyWater 130nm (`sky130_fd_sc_hd`) |
| Flow | OpenLane / OpenROAD (`b16bda7e82721d10566ff7e2b68f1ff0be9f9e38`) |
| Die Size | 410.68 µm × 410.68 µm |
| Die Area | 0.169 mm² |
| Utilization | 50% |
| Placement Density | 0.55 |
| Clock Period | 10 ns (100 MHz) |
| Setup WNS | –1.10 ns (exact path slack: –1.096 ns) |
| Setup TNS | –44.85 ns |
| Hold Timing | Meeting (reported min-path slack: +0.413 ns) |

## 2. Structural Summary (`results/baseline/picorv32_100mhz.def`)

| DEF Section | Count / Value |
| :--- | :--- |
| `UNITS DISTANCE MICRONS` | `1000` |
| `DIEAREA` | `( 0 0 ) ( 410680 410680 )` |
| `ROW` (`unithd`) | 143 |
| `COMPONENTS` | 8,570 |
| `PINS` | 409 |
| `NETS` | 8,564 |
| `SPECIALNETS` | 1 |

## 3. Static Timing Observations (`reports/timing/picorv32_sta.rpt`)

### Critical Setup Path (Max)
- **Startpoint:** `_14895_` (`sky130_fd_sc_hd__dfxtp_1`, rising edge of `clk`)
- **Endpoint:** `_14664_` (`sky130_fd_sc_hd__dfxtp_1`, rising edge of `clk`)
- **Propagated clock network delay:** 0.537 ns (launch) / 0.534 ns (capture)
- **Data arrival time:** 11.564 ns
- **Data required time:** 10.468 ns (10.000 ns period + 0.534 ns clock delay − 0.067 ns library setup time)
- **Slack:** **–1.096 ns (VIOLATED)**
- **Primary bottleneck:** Output `_14895_/Q` (net `_00008_[0]`) drives a **fanout of 267** with reported capacitance `1.202`, slew `11.033 ns`, and a single-stage delay of `7.997 ns` before entering `_12015_` (`sky130_fd_sc_hd__mux4_2`, `1.446 ns`). Together, those two stages account for 9.443 ns of the 11.027 ns data-path delay from launch clock arrival.

### Hold Check (Min)
- **Startpoint / Endpoint:** `_13858_/CLK` → `_13858_/D` (`clk`)
- **Data arrival time:** 0.923 ns
- **Data required time:** 0.510 ns
- **Slack:** **+0.413 ns (MET)**

### Clock Skew Summary
- Reported source latency: `0.53 ns` (`_13485_/CLK ^`)
- Reported target latency: `0.54 ns` (`_13328_/CLK ^`)
- CRPR: `0.00 ns`
- Reported setup skew: `–0.01 ns`

## 4. Key Engineering Observations & Limitations

1. **Setup closure is limited by fanout/slew, not logic depth:** `_14895_/Q` driving 267 loads creates severe slew degradation (`11.033 ns`) and stage delay (`7.997 ns`). Addressing high-fanout nets via buffering, register duplication/cloning, or cell upsizing in resynthesis/optimization is the highest-leverage next step.
2. **Global routing completeness warnings:** `picorv32_sta.rpt` emits `[WARNING GRT-0026] Missing route to pin ...` and reaches the tool's message print limit (1,000 printed warnings). These pins should be inspected and resolved before sign-off timing or tapeout claims.
3. **Hold margin looks comfortable on the reported path:** `+0.413 ns` slack at nominal corner, though multi-corner (fast-fast / min) verification is still required.
4. **Missing sign-off artifacts:** Final `.gds`, `.sdc`, OpenLane `config.json`, Sky130/Yosys synthesis logs, and non-empty DRC/LVS reports are not yet present in this repository (the source `picorv32_drc_100mhz.rpt` was empty at 0 bytes).

## 5. Recommended Next Steps

1. Resolve `GRT-0026` missing-route warnings and rerun global/detailed routing.
2. Add high-fanout net repair / register cloning targeting `_14895_/Q` and verify setup closure (`WNS >= 0`, `TNS = 0`) at 10 ns across multiple corners (ss / tt / ff).
3. Commit the exact `.sdc` constraints, OpenLane `config.json`, Yosys synthesis report, verified Magic/KLayout DRC & Netgen LVS reports, and final `.gds`.

## 6. Visual Verification Artifacts

| Proof File | Description |
| :--- | :--- |
| `proofs/01_full_layout_klayout.png` | Full-die layout of `picorv32_100mhz.def` in KLayout 0.30.0 |
| `proofs/02_openroad_placement_power.png` | OpenROAD placement, power, ground, and clock overlay (signal nets hidden) |
| `proofs/03_detailed_routing_klayout.png` | Zoomed detailed routing view (`met2`–`met4`) in KLayout 0.30.0 |
| `proofs/04_timing_report_opensta.png` | OpenSTA hold check (`+0.413 ns` MET) and setup summary (`WNS –1.10 ns`, `TNS –44.85 ns`) |
| `proofs/05_openroad_routed_gui.png` | Full OpenROAD GUI routed layout with layer legend and scale bar |
| `proofs/06_rtl_sim_gtkwave.png` | GTKWave RTL simulation waveform (`mem_addr` bus activity on `picorv32_core`) |
| `proofs/07_rtl_sim_modelsim.png` | ModelSim 10.5b RTL simulation waveform for `testbench` |

*(Note: A separate terminal banner screenshot claiming `Setup WNS 0.00 ns / TNS 0.00 ns / DRC Violations 0` without accompanying tool logs was intentionally omitted because it conflicts with the baseline OpenSTA report `picorv32_sta.rpt` and the empty 0-byte `picorv32_drc_100mhz.rpt` file.)*
