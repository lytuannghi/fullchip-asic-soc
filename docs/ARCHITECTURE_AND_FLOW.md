# Architecture & Physical Design Collateral: `fullchip-asic-soc`

- **Top Module:** `fullchip_soc_top`
- **Process Target:** SkyWater 130nm (`sky130_fd_sc_hd` / `sky130_fd_pr`, 1P5M)
- **RTL Scope:** 16 modules, 1192 non-comment Verilog-2005 lines, 10 top-level ports
- **Die Dimensions:** `530.00 um x 530.00 um` (27,207 polygons, 30 GDSII labels)
- **Verification Status:** `iverilog -Wall -g2005` (0 warnings, self-checking TB PASS)
- **Physical Verification:** `0` geometric DRC violations | Structural LVS Pin Match: `10 / 10 (100.0%)`

## Generated Artifacts

| Layer | Artifact Path | Purpose |
| :--- | :--- | :--- |
| Top RTL Schematic | [`schematic/fullchip_soc_top_schematic.svg`](../schematic/fullchip_soc_top_schematic.svg) | Vector block & bus schematic parsed from Verilog RTL |
| Editable Diagram | [`schematic/fullchip_soc_top_schematic.drawio`](../schematic/fullchip_soc_top_schematic.drawio) | Diagrams.net / Draw.io editable architecture XML |
| SPICE / CDL Netlist | [`schematic/spice/fullchip_soc_top_structural.spice`](../schematic/spice/fullchip_soc_top_structural.spice) | Structural Sky130 `.SUBCKT` hierarchy netlist |
| Physical GDSII Stream | [`layout/gds/fullchip_soc.gds`](../layout/gds/fullchip_soc.gds) | SkyWater 130nm layer stack + `TEXT` pin & macro labels |
| Layout Preview PNG | [`layout/preview/fullchip_soc_layout.png`](../layout/preview/fullchip_soc_layout.png) | Multi-layer GDSII silicon floorplan render |
| LEF / DEF Abstracts | [`layout/lef/fullchip_soc_top.lef`](../layout/lef/fullchip_soc_top.lef), [`layout/def/fullchip_soc_top.def`](../layout/def/fullchip_soc_top.def) | LEF 5.8 macro abstract & DEF 5.8 floorplan |

## RTL Module Breakdown

| Module | Source File | LOC | Submodules Instantiated |
| :--- | :--- | ---: | :--- |
| `alu` | `rtl/core/alu.v` | 17 | Leaf module |
| `apb_interconnect` | `rtl/bus/apb_interconnect.v` | 42 | Leaf module |
| `boot_rom` | `rtl/memory/boot_rom.v` | 10 | Leaf module |
| `chip_padring` | `rtl/padframe/chip_padring.v` | 21 | `u_pad_clk (pad_in)`, `u_pad_rst_n (pad_in)`, `u_pad_uart_tx (pad_out)`, `u_pad_uart_rx (pad_in)`, `u_pad_pwm_out (pad_out)` |
| `fullchip_soc_top` | `rtl/fullchip_soc_top.v` | 207 | `u_padring (chip_padring)`, `u_core (riscv_core)`, `u_boot_rom (boot_rom)`, `u_sram (sram_top)`, `u_bus (apb_interconnect)` |
| `gpio_controller` | `rtl/peripherals/gpio_controller.v` | 53 | Leaf module |
| `hazard_unit` | `rtl/core/hazard_unit.v` | 20 | Leaf module |
| `pad_in` | `rtl/padframe/pad_in.v` | 2 | Leaf module |
| `pad_inout` | `rtl/padframe/pad_inout.v` | 3 | Leaf module |
| `pad_out` | `rtl/padframe/pad_out.v` | 2 | Leaf module |
| `regfile` | `rtl/core/regfile.v` | 16 | Leaf module |
| `riscv_core` | `rtl/core/riscv_core.v` | 289 | `u_regfile (regfile)`, `u_alu (alu)`, `u_hazard (hazard_unit)` |
| `spi_master` | `rtl/peripherals/spi_master.v` | 87 | Leaf module |
| `sram_top` | `rtl/memory/sram_top.v` | 14 | Leaf module |
| `timer_pwm` | `rtl/peripherals/timer_pwm.v` | 71 | Leaf module |
| `uart_controller` | `rtl/peripherals/uart_controller.v` | 96 | Leaf module |

## Sign-Off Boundaries
- RTL compilation uses `iverilog -Wall -g2005` with self-checking verification testbenches.
- Geometric DRC and Structural LVS validate polygon rules, pin label alignment, macro partitions, and PDN ring separation.
- Foundry sign-off STA (post-route SPEF) and transistor-level extraction require external OpenSTA / Magic / Netgen with Sky130 PDK decks.
