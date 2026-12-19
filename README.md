# Amritanshu Kumar Shandilya

I study Electronics and Communication Engineering at LNMIIT Jaipur. I build FPGA peripherals in Verilog and design interactive experiences for the web.

[Design portfolio](https://mancult-pied.vercel.app) · [LinkedIn](https://www.linkedin.com/in/shandi1ya/) · [Play Red’s Delivery Run](https://mancult-pied.vercel.app/game/)

## Digital design

**[SPI master for a RISC-V SoC](https://github.com/shandi1ya/RISC-V-FPGA-IP-Development-Internship/tree/main/IP)**  
I built a memory-mapped SPI controller in Verilog and integrated it into an RV32I system. In loopback tests, the FPGA’s UART output matched the RTL simulation byte for byte. [See the waveforms and hardware results](https://github.com/shandi1ya/RISC-V-FPGA-IP-Development-Internship/tree/main/Task6/spi_master).

**[RTL simulation and synthesis](https://github.com/shandi1ya/VSD-FPGA-Internship-Workshop)**  
My lab notes follow Verilog designs from simulation in Icarus Verilog through synthesis in Yosys and netlist verification.

<details>
<summary><strong>SPI challenge · Send 0xA6 with MOSI wired to MISO. What comes back?</strong></summary>

With a working loopback, the receiver reads **`0xA6`**. The wire feeds the outgoing bits straight back to the input. A matching byte checks the loopback path, but it can’t tell you how a separate device will respond.

</details>

## Try a project

| Project | Try this |
| --- | --- |
| [LNMIIT campus map](https://github.com/shandi1ya/lnmiit-3d-map) | [Start at the gate at golden hour](https://lnmiit-3d-map.vercel.app/?light=gold#gate) and walk between 36 landmarks. |
| [Holdfast](https://github.com/shandi1ya/holdfast) | [Try the escrow demo](https://holdfast-escrow.vercel.app). Advance the clock to see what happens when a client misses a review deadline. Payments are simulated. |
| [Streamed Studio](https://github.com/shandi1ya/Streamed-Studio-2026) | [Mix a gradient](https://streamedstudio2026.vercel.app/#generator) and change the grain while keeping the colours fixed. |
| [First Draft](https://github.com/shandi1ya/first_draft) | [Switch flavours](https://firstdraft-eta.vercel.app/#drafts) to see the can label and storefront change together. |
| [Desportivos 2027](https://github.com/shandi1ya/Desportivos-2k27-website) | [Run the track](https://desportivos2k27.vercel.app) to explore ten festival billboards. |

<details>
<summary><strong>Preview Holdfast · What does a client see during review?</strong></summary>

[![Holdfast contract review screen](https://raw.githubusercontent.com/shandi1ya/holdfast/main/docs/screenshots/contract.png)](https://holdfast-escrow.vercel.app)

[Read the API guide](https://github.com/shandi1ya/holdfast/blob/main/docs/API.md) · [Explore the tests](https://github.com/shandi1ya/holdfast/tree/main/tests)

</details>
