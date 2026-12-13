# AES-128 Encryption and Decryption on an FPGA

A full AES-128 encryptor and decryptor written in VHDL for an Intel MAX 10 FPGA (DE10-Lite board). Each AES step is its own hardware module with a start/finish handshake, and a state machine runs them through the 10 rounds. Both designs pass the official FIPS-197 test vector in simulation and fit in about 12 % of the FPGA.

Built by a class of 30 students in *Design with Programmable Logic* (TE2002B.401) at Tecnológico de Monterrey, Campus Querétaro (Feb–Jun 2025), and presented to our professors and to the CTO and leadership team of Intel México.

<p align="center">
  <img src="docs/img/presentation.gif" alt="Opening of the final presentation, streamed live with the project title slide on screen" width="440">
  <img src="docs/img/aes_round.gif" alt="One AES round on the FIPS-197 test vector: AddRoundKey, SubBytes, ShiftRows, MixColumns and AddRoundKey, ending in the expected ciphertext" width="390">
</p>

<p align="center"><sub>Left: opening of our final presentation (April 30, 2025). Right: what the hardware computes, one round of AES on the FIPS-197 test vector.</sub></p>

## How we split the work

AES has a clean structure, so we split the class the same way: an **encryption team** and a **decryption team**, and inside each one a sub-team per module (Key Schedule, AddRoundKey, SubBytes / InvSubBytes, ShiftRows / InvShiftRows, MixColumns / InvMixColumns, state machine and top level). Every module was designed and tested on its own against the [Rijndael Inspector](https://www.cryptool.org/) before being integrated.

## Architecture

<p align="center">
  <img src="docs/img/architecture.jpg" alt="Decryptor architecture: the state machine drives Key Schedule, AddRoundKey, InvShiftRows, InvSubBytes and InvMixColumns through enable and finish signals" width="80%">
</p>

Every module has the same interface: `Clk`, `Rst`, `Enable`, a 128-bit `TxtIn` and `TxtOut`, and a `Finish` flag. The state machine enables one module, waits for its `Finish`, and moves on. Multiplexers select which module's output feeds the next step and which round key is used.

<p align="center">
  <img src="docs/img/state_machine.jpg" alt="State machine connected to all AES modules, with the round order for encryption and decryption" width="80%">
</p>

| | Encryption | Decryption |
|---|---|---|
| Initial round | AddRoundKey | AddRoundKey (last round key) |
| Rounds 1–9 | SubBytes → ShiftRows → MixColumns → AddRoundKey | InvShiftRows → InvSubBytes → AddRoundKey → InvMixColumns |
| Final round | SubBytes → ShiftRows → AddRoundKey | InvShiftRows → InvSubBytes → AddRoundKey |

### Modules

| Module | What it does in hardware |
|---|---|
| Key Schedule | Expands the 128-bit key into 11 round keys (RotWord, S-box, Rcon, XOR) and stores them in a small memory addressed by round |
| AddRoundKey | Splits state and key into 16 bytes and XORs them |
| SubBytes / InvSubBytes | Looks up each of the 16 bytes in the S-box or inverse S-box, one byte per clock with a counter |
| ShiftRows / InvShiftRows | Rotates rows 1, 2 and 3 by 1, 2 and 3 bytes, left for encryption and right for decryption |
| MixColumns / InvMixColumns | Multiplies each column by the AES matrix in GF(2⁸), using a Galois field package for ×2, ×3 and the inverse coefficients |

## Verification

Each module has its own testbench, and we checked every intermediate state against the Rijndael Inspector. In each image, the top part shows the values from the Inspector and the bottom part shows our testbench waveform.

**Key Schedule**

<img src="docs/img/verification/key_schedule.jpg" alt="Key Schedule simulation" width="100%">

**AddRoundKey**

<img src="docs/img/verification/add_round_key.jpg" alt="AddRoundKey simulation" width="100%">

**SubBytes**

<img src="docs/img/verification/sub_bytes.jpg" alt="SubBytes simulation" width="100%">

**ShiftRows**

<img src="docs/img/verification/shift_rows.jpg" alt="ShiftRows simulation" width="100%">

**MixColumns**

<img src="docs/img/verification/mix_columns.jpg" alt="MixColumns simulation" width="100%">

**InvShiftRows**

<img src="docs/img/verification/inv_shift_rows.jpg" alt="InvShiftRows simulation" width="100%">

**InvSubBytes**

<img src="docs/img/verification/inv_sub_bytes.jpg" alt="InvSubBytes simulation" width="100%">

**InvMixColumns**

<img src="docs/img/verification/inv_mix_columns.jpg" alt="InvMixColumns simulation" width="100%">

The full designs were tested with the example from FIPS-197, Appendix B. The encryptor turns the plaintext into the expected ciphertext, and the decryptor turns that ciphertext back into the plaintext.

| | Value |
|---|---|
| Key | `2b7e151628aed2a6abf7158809cf4f3c` |
| Plaintext | `3243f6a8885a308d313198a2e0370734` |
| Ciphertext | `3925841d02dc09fbdc118597196a0b32` |

<p align="center">
  <img src="docs/img/verification/final_test.jpg" alt="Final test: encryption and decryption testbench outputs matching the FIPS-197 vector" width="100%">
</p>

## Results on the FPGA

Compiled in Quartus Prime Lite for the MAX 10 `10M50DAF672C7G`.

| | Encryptor | Decryptor |
|---|---|---|
| Logic elements | 6,132 / 49,760 (12 %) | 6,257 / 49,760 (13 %) |
| Registers | 4,486 | 4,482 |
| Pins | 403 / 500 | 400 / 500 |
| Fmax of `Clk` (slow, 85 °C) | 122 MHz | 128 MHz |

### Hardware vs. software

We compared our VHDL design with AES implementations we wrote in Python and C++. The VHDL times are the latency of one block of our decryptor in simulation with a 10 ns clock. After optimizing the design (v2), one block takes 3,725 ns.

| Implementation | Measured time | VHDL v2 is faster by |
|---|---|---|
| Python | 10.97 s | ~2.9 million × |
| C++ | 1.729 s | ~460,000 × |
| VHDL v1 | 5,110 ns | 1.37 × |
| **VHDL v2** | **3,725 ns** | — |

The software times are what we measured for our own scripts, including their overhead, so the ratios show the order of magnitude rather than a tuned benchmark.

<p align="center">
  <img src="docs/img/benchmark_fpga.jpg" alt="Simulation of the optimized decryptor finishing in 3725 ns next to its Quartus resource summary" width="48%">
  <img src="docs/img/benchmark_table.jpg" alt="Speed comparison table between Python, C++ and both VHDL versions" width="48%">
</p>

## Running it

Requirements: Intel Quartus Prime Lite (21.1 or newer) with MAX 10 support, and Questa or ModelSim – Intel FPGA Edition.

1. Open `encryptor/AES_Encryption.qpf` or `decryptor/AES_Decryption.qpf` in Quartus.
2. Run **Analysis & Synthesis** and **Fitter** to get the resource and timing reports.
3. For the full simulation, go to *Tools → Run Simulation Tool → RTL Simulation*. Quartus launches Questa with `Top_tb.vhd`, which loads the FIPS-197 vector with a 10 ns clock.
4. To test one module, compile it with its testbench from `module_tests/`, for example:

```
vcom -2008 module_tests/ShiftRows.vhd module_tests/ShiftRows_tb.vhd
vsim work.ShiftRows_tb
run -all
```

## Limitations and future work

- **Wide I/O on pins.** The 128-bit plaintext, key and result are top-level ports, which uses about 80 % of the FPGA pins. A real system would load data over UART, SPI or a memory interface.
- **Derived clocks.** Some internal flags are used as clocks, and Quartus reports them as separate clock domains. Moving everything to the main clock with enables would make timing cleaner.
- **Sequential steps.** Modules work one after the other and some process one byte per clock. Pipelining the rounds or processing whole columns per cycle would raise throughput.
- **AES-128 only.** The design does not support 192- or 256-bit keys.

## Repository structure

```
├── encryptor/
│   ├── Top.vhd                # top level: state machine, modules, muxes
│   ├── StateMach.vhd          # round control
│   ├── KeySchedule.vhd, Keyprocessor.vhd, Keymem.vhd, SubBytesKey.vhd, Rcon.vhd
│   ├── AddRoundKey.vhd, SubBytes.vhd, SBox.vhd, ShiftRows.vhd, MixColumns.vhd
│   ├── GaloisPackage.vhd, Mux.vhd, Mux2to1.vhd, DeMux.vhd
│   ├── Top_tb.vhd             # full encryption testbench (FIPS-197)
│   ├── AES_Encryption.qpf/.qsf
│   └── module_tests/          # standalone modules with their testbenches
├── decryptor/                 # same layout with the inverse modules
└── docs/
    ├── img/                   # images used in this README
    └── report_es.pdf          # project report (Spanish)
```

## Team

<p align="center">
  <img src="docs/img/class_photo.jpg" alt="The TE2002B.401 class on campus" width="85%">
</p>

The 30 students of TE2002B.401, Robotics and Digital Systems Engineering, Tecnológico de Monterrey, Campus Querétaro. Thanks to our professors **Rick Swenson Durie** and **Pedro Nájera García**, and to Intel México for joining our final presentation.

The original repository is [Matziaz/AES-Encryptor-Decryptor-VHDL](https://github.com/Matziaz/AES-Encryptor-Decryptor-VHDL), and the full history of everyone's commits is kept here.
