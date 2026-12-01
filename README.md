# 8-Bit Synchronous FIFO Design Using Verilog HDL

## Project Overview
This project implements an 8-bit synchronous First-In First-Out (FIFO) memory using Verilog HDL. The design stores and retrieves data in the order in which it is written.

## Features
- 8-bit data width
- 8 memory locations
- Synchronous reset
- Read and write pointer management
- FULL and EMPTY flag generation
- Simultaneous read and write operations
- Automatic pointer wrap-around

## Design Architecture
The FIFO consists of the following components:

1. **Memory:** Stores 8-bit input data.
2. **Write Pointer:** Points to the next memory location for writing.
3. **Read Pointer:** Points to the next memory location for reading.
4. **FULL Flag:** Indicates that the FIFO cannot accept more data.
5. **EMPTY Flag:** Indicates that the FIFO contains no data.

## Working Principle
- Data is written when `wr_en` is HIGH and `full` is LOW.
- Data is read when `rd_en` is HIGH and `empty` is LOW.
- The write pointer increments after a successful write.
- The read pointer increments after a successful read.
- FULL and EMPTY flags prevent invalid write and read operations.

## Design Specifications

| Parameter | Value |
|---|---|
| FIFO Type | Synchronous FIFO |
| Data Width | 8 bits |
| Memory Depth | 8 locations |
| Pointer Width
