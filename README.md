# Configurable UART with FIFO Buffering Using OpenROAD

## Overview

This project implements a configurable Universal Asynchronous Receiver Transmitter (UART) using Verilog-2001. It features FIFO buffering, configurable communication parameters, and independent transmitter and receiver modules.

The design undergoes RTL simulation, logic synthesis and physical design implementation using the OpenROAD flow with the Sky130HD platform.

## Features

- Configurable baud rates: 9600, 19200, 38400, 57600 and 115200 bps
- Configurable data width: 7-bit and 8-bit
- Parity modes: None, Even and Odd
- Configurable stop bits: 1 and 2
- LSB-first data transmission
- 16x oversampling for reception
- Synchronous FIFO buffering
- Parity and framing error detection
- False start detection
- Active-low synchronous reset

## Architecture

The design consists of five main modules:

- `baud_gen.v` – Generates baud rate timing signals.
- `sync_fifo.v` – Implements synchronous FIFO buffering.
- `uart_tx.v` – Handles UART serial transmission.
- `uart_rx.v` – Handles UART serial reception.
- `uart_top.v` – Integrates the UART modules.

## Tools Used

- Verilog-2001
- Icarus Verilog
- GTKWave
- Yosys
- OpenROAD
- Sky130HD PDK

## Verification

The design was verified using individual module-level testbenches and top-level loopback testing.

Verification includes:
- Baud rate generation
- FIFO read and write operations
- UART transmission and reception
- Configurable communication modes
- Parity and framing error detection
- False start detection
- Top-level loopback testing

All implemented simulation test cases passed.

## Physical Design Results

The RTL design was synthesized using Yosys and processed through the OpenROAD physical design flow.

Initial implementation results:

- Clock frequency: 100 MHz
- Clock period: 10 ns
- Synthesized cell count: 682
- Synthesized area: 7460 µm²
- Floorplan dimensions: 148.04 × 148.04 µm
- Final utilization: 37%
- IO HPWL: 1954 µm

## Future Improvements

- Power analysis and optimization
- Further area and timing optimization
- Extended verification with randomized testbenches

[View Project Report](report_uart_fifo.pdf)
