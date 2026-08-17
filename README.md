# UART Protocol: From Fundamentals to RTL Implementation

A complete **UART (Universal Asynchronous Receiver/Transmitter)** implementation in Verilog RTL.

This project implements both the **UART Transmitter and Receiver**, including baud-rate generation, serial data transmission, reception, parity checking, stop-bit validation, and finite-state-machine-based control.

## Features

* UART Transmitter and Receiver
* 8-bit data transmission
* Start bit and stop bit handling
* Parity generation and parity checking
* Baud Rate Generator
* PISO-based serial transmission
* SIPO-based serial reception
* FSM-based transmitter and receiver control
* Parity error detection
* Stop-bit error detection
* Complete top-level UART integration
* Verilog testbench for simulation

## UART Frame Format

The UART frame implemented in this project follows the structure:

```text
Idle | Start | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 | Parity | Stop
  1  |   0   |                8-bit Data                |   P    |  1
```

The transmitter converts 8-bit parallel input data into a serial UART frame, while the receiver reconstructs the serial data and checks the parity and stop bit.

## Project Architecture

```text
                     +----------------------+
                     |        UART          |
                     |                      |
   DATA_in --------->|      UART_TX         |
   TX_start -------->|         |            |
                     |         v            |
                     |      Serial TX ------+------+
                     |                      |      |
                     |                      v      |
                     |                   UART_RX   |
                     |                      |      |
                     |                      v      |
                     |                   DATA_out  |
                     |                      |      |
                     |              parity_error   |
                     |              stop_error     |
                     +------------------------------+

                           ^
                           |
                    Baud Rate Generator
```

## Transmitter Architecture

The UART transmitter consists of the following modules:

### TX_FSM

Controls the complete transmission process using the following states:

```text
IDLE → START → DATA → PARITY → STOP → IDLE
```

The FSM controls:

* Data loading
* Data shifting
* Parity generation
* Output selection
* `TX_busy` signal

### TX_PISO

An 8-bit **Parallel-In Serial-Out shift register**.

The input byte is loaded in parallel and shifted out serially, one bit at a time.

### TX_PARITY

Generates the parity bit using XOR reduction:

```verilog
^TX_data_in
```

### TX_MUX

Selects the appropriate output depending on the current transmission state:

* `0` → Start bit
* Serial data bit → DATA state
* Parity bit → PARITY state
* `1` → Stop bit / Idle state

## Receiver Architecture

The UART receiver consists of the following modules:

### detect_start

Detects the UART start condition when the received serial line transitions low.

### RX_FSM

Controls the reception process using the following states:

```text
IDLE → START → DATA → STOP → IDLE
```

The receiver samples the incoming serial data and controls the shifting and validation operations.

### SIPO

A **Serial-In Parallel-Out shift register** used to reconstruct the received UART frame.

### parity_checker

Checks the received parity bit against the parity calculated from the received 8-bit data.

If the parity is incorrect:

```text
parity_error = 1
```

### stop_bit_checker

Validates the received stop bit.

If the stop bit is not logic `1`:

```text
stop_error = 1
```

## Baud Rate Generation

The `BRG` module generates separate clocks for the transmitter and receiver.

The receiver uses a higher sampling frequency, allowing the incoming serial data to be sampled at appropriate intervals during reception.

## Top-Level Integration

The top-level `UART.v` module integrates:

* Baud Rate Generator
* UART Transmitter
* UART Receiver

The transmitter output is internally connected to the receiver input for end-to-end simulation.

```text
UART_TX → tx_data_out → UART_RX
```

### Top-Level Inputs

| Signal         | Description               |
| -------------- | ------------------------- |
| `clk`          | System clock              |
| `rst`          | Reset signal              |
| `TX_start`     | Starts UART transmission  |
| `DATA_in[7:0]` | 8-bit parallel input data |

### Top-Level Outputs

| Signal          | Description                          |
| --------------- | ------------------------------------ |
| `TX_busy`       | Indicates transmitter is busy        |
| `DATA_out[7:0]` | Received 8-bit output data           |
| `parity_error`  | Indicates parity mismatch            |
| `stop_error`    | Indicates invalid stop bit           |
| `op_valid`      | Indicates valid reception completion |

## Simulation

The project includes the testbench:

```text
TEST_UART_RX.v
```

The testbench:

1. Generates the system clock
2. Applies reset
3. Loads an 8-bit input value
4. Asserts `TX_start`
5. Transmits the UART frame
6. Receives and reconstructs the transmitted data
7. Displays the received output

Example test data used:

```text
DATA_in = 8'hDD
```

## Project Structure

```text
UART-RTL/
│
├── README.md
│
├── rtl/
│   ├── UART.v
│   ├── BRG.v
│   │
│   ├── uart_tx/
│   │   ├── UART_TX.v
│   │   ├── TX_FSM.v
│   │   ├── TX_MUX.v
│   │   ├── TX_PARITY.v
│   │   └── TX_PISO.v
│   │
│   └── uart_rx/
│       ├── UART_RX.v
│       ├── RX_FSM.v
│       ├── SIPO.v
│       ├── detect_start.v
│       ├── parity_checker.v
│       └── stop_bit_checker.v
│
├── tb/
    └── TEST_UART_RX.v
```

## Key Concepts Demonstrated

This project demonstrates several important digital design concepts:

* RTL design using Verilog
* Finite State Machines
* Parallel-to-Serial conversion
* Serial-to-Parallel conversion
* Shift registers
* UART serial communication
* Clock and baud-rate generation
* Parity generation and checking
* Error detection
* Hierarchical digital system design
* RTL simulation and waveform analysis

## Future Improvements

Possible extensions to this project include:

* Configurable baud rates
* Configurable data width
* Selectable parity modes
* Support for no parity / even parity / odd parity
* Multiple stop-bit configurations
* Separate external TX and RX ports
* FPGA implementation
* Synthesis and timing analysis
* Loopback testing on hardware

## Author

**Aastha Sinha**

Electrical & Electronics Engineering
BITS Pilani
