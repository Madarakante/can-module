# CAN Bus Module

> A compact SPI-to-CAN bus module built around the MCP2515 controller and MCP2551 transceiver. Designed as a learning tool for CAN protocol and EV communications, with the controller's buffer-control pins broken out to a header.

`PROJ-08 · PCB · Automotive · Embedded · 2026`

**Tags:** `Automotive` · `Embedded` · `PCB`

![CAN Bus Module](images/CAN-3d.png)

- **Type:** Learning module
- **Controller:** MCP2515 (SPI)
- **Transceiver:** MCP2551
- **Bus speed:** up to 1 Mbps
- **Status:** PCB designed, not yet fabricated

## Why CAN

CAN (Controller Area Network) is the backbone of automotive communication. Every ECU in a car, from the engine controller to the door module, talks CAN. It is a multi-master, message-based protocol where every node sees every message, and each message has a priority based on its identifier. No addressing needed, no central hub, just two wires and every node listens.

I wanted to understand how this works at the hardware level, not just library calls. Building a module from scratch, from schematic to PCB, forced me to learn the difference between the controller (MCP2515) and the transceiver (MCP2551), what the SPI interface actually does, and why the physical layer matters at high speeds.

> // goal: understand CAN at the hardware level, from schematic to bus.

## What is CAN

CAN is a two-wire differential bus. CAN_H and CAN_L swing around 2.5V, and the receiver looks at the difference between them. This makes it very noise-immune, which is why cars use it. A dominant bit (logic 0) pulls the differential voltage apart, a recessive bit (logic 1) lets the bus float back to idle.

Key properties:

- Multi-master: any node can transmit when the bus is idle
- Message-based: messages have IDs, not addresses
- Priority: lower ID = higher priority, non-destructive arbitration
- Error detection: CRC, bit stuffing, acknowledgement
- Speeds up to 1 Mbps (CAN 2.0B), 8 Mbps (CAN FD)

## The MCP2515 controller

The MCP2515 is a stand-alone CAN controller with an SPI interface. It handles all the CAN protocol logic: message framing, arbitration, error detection, filtering, and masking. Your MCU just sends and receives messages over SPI, and the MCP2515 does the hard work on the bus side.

It has two receive buffers and three transmit buffers, so you can queue up messages without your MCU having to service every interrupt immediately. The interrupt pin (INT) goes low when a valid message is received, so your MCU does not have to poll.

**SPI interface pins**

- **SI (MOSI):** Master out, slave in
- **SO (MISO):** Master in, slave out
- **SCK:** SPI clock
- **CS:** Chip select (active low)
- **INT:** Interrupt output

## The MCP2551 transceiver

The MCP2515 talks logic levels. The bus talks differential voltages. The MCP2551 bridges the two. Its TXD pin is an *input*, driven by the MCP2515's TXCAN output, and its RXD pin is an *output*, feeding the MCP2515's RXCAN input: TX to TX, RX to RX, no crossover. On the bus side, it drives CAN_H/CAN_L and reads the differential voltage back. The transceiver is a separate IC from the controller, with its own supply pin (VDD) and ground (VSS).

One thing worth knowing about the supply: the MCP2551 only runs from 4.5 V to 5.5 V, so this board is 5 V end to end. The MCP2515 on its own is happy down to 2.7 V, but paired with this transceiver there is no 3.3 V option. Check the voltage of your MCU before you wire it up.

The transceiver also handles slope control through the Rs pin. A resistor to ground sets the slew rate of the output, which reduces EMI at the cost of maximum speed. This board ships with R2 at 10 kΩ, which puts the driver in slope-control mode: comfortable at 125 or 250 kbps, and quieter on the spectrum. If you want the full 1 Mbps on a longer bus, bridge R2 so Rs sits straight at ground and the transceiver runs in high-speed mode.

## Bus termination

CAN buses need 120Ω termination resistors at both ends. This matches the characteristic impedance of the twisted-pair cable and prevents signal reflections. On my module, R1 is a 120Ω THT resistor across CAN_H and CAN_L, placed as through-hole so it can be easily omitted or swapped when the module is not at a bus endpoint.

If you have two nodes on a bus, each module should have the termination enabled. If you have three or more nodes, only the two end nodes should have termination. The middle nodes leave it off.

![KiCad schematic of the CAN bus module](images/CAN-schematic.png)

*FIG 1: KiCad schematic. MCP2515 controller on the left, MCP2551 transceiver on the right, 8MHz crystal, and decoupling caps.*

## What is actually broken out

The MCP2515 has three transmit *buffers* and two receive *buffers*, but only one pair of CAN signal pins: TXCAN, the transmit output, and RXCAN, the receive input. Those two go straight to the transceiver's TXD and RXD, so there are no spare TX/RX signal pins left over.

What I did break out is the auxiliary header, J2. Its silkscreen shortens the names to RX0, RX1, TX0, TX1, TX2, which is misleading on its own, so here is what each pin really is:

**Breakout header J2**

- **RX0, RX1:** RX0BF, RX1BF: receive-buffer-full outputs
- **TX0, TX1, TX2:** TX0RTS, TX1RTS, TX2RTS: request-to-send inputs

These are status and control lines, not raw bus signals, and that is exactly what makes them useful:

- RXnBF can be configured as an active-low interrupt that fires the moment a valid message lands in buffer 0 or 1, so the MCU never has to poll
- TXnRTS triggers transmission of one specific buffer, latched on a falling edge, as an alternative to writing to it over SPI
- The two are meant to work together: wire an RXnBF pin straight to a TXnRTS pin and the board retransmits the instant it receives, with no MCU in the loop
- Unconfigured, all five pins double as general-purpose digital I/O

## Crystal and clock

The MCP2515 is clocked by a crystal across OSC1 and OSC2; this board uses 8 MHz, the standard choice for a bus running from 125 kbps up to 1 Mbps. The load capacitors (C2, C3) are 22 pF, which is what a typical HC-49S crystal wants. Clock accuracy matters because CAN timing is derived from it. The bit time is divided into time segments, and a drift of even a few percent will cause bit errors on the bus.

**CAN bit timing at 8 MHz crystal, 125 kbps**

`TQ per bit = Fosc / (baud rate x prescaler)`

`= 8 MHz / (125 kbps x 2) = 32 TQ per bit, each TQ 250 ns`

Segment split: Sync + Prop + Phase1 + Phase2

`= 1 + 7 + 20 + 4 = 32 TQ`

## Decoupling and power

The module runs on 5V, with decoupling caps close to each IC. C1 (10uF bulk) handles low-frequency ripple, C4 and C5 (100nF) filter high-frequency noise. The power LED (D1) with a 1k series resistor (R4) gives a visual indication that the board is powered. Simple, but useful when you are probing signals and wondering if the module is even on.

## PCB layout

The board is compact, with the SPI header on one end and the CAN terminal on the other. The crystal sits close to the MCP2515 to minimize trace length. The 120Ω termination resistor is placed near the CAN terminal so it is easy to desolder if needed. Mounting holes at both ends allow the module to be secured in a test fixture or enclosure.

![PCB layout of the CAN bus module](images/CAN-pcb.png)

*FIG 2: KiCad PCB layout. SPI header on the left, CAN terminal on the right.*

![3D render of the CAN bus module](images/CAN-3d.png)

*FIG 3: 3D render. Compact board with clear silkscreen labels.*

## How to use it

Wire the SPI header to any microcontroller. On Arduino, that is MOSI (pin 11), MISO (pin 12), SCK (pin 13), CS (pin 10), and INT (pin 2). The MCP2515 library handles the register-level setup. You configure the baud rate, set up masks and filters, and then you can send and receive CAN frames.

For a quick test, connect two modules to the same bus: CAN_H to CAN_H and CAN_L to CAN_L. On the board the two terminal positions are marked CAN_P and CAN_N, which are CAN_H and CAN_L respectively. The screw terminal only carries those two wires, so the nodes also need a shared ground, which is easiest to get by powering both boards from the same supply. Load a send sketch on one and a receive sketch on the other. You will see messages appearing on the serial monitor. Add a third node and you start to understand why CAN is so robust, every node sees every message, and the arbitration handles who gets to talk when.

## What I learned

The biggest takeaway is that CAN is not just a protocol, it is a physical layer standard. The differential signaling, the termination, the bit timing, the error handling, all of it matters. You cannot just wire two Arduinos together and call it CAN. You need the transceiver, the termination, and the right cable. But once you get it working, it is remarkably reliable. Cars run millions of CAN messages per day without issues, and now I understand why.

## Specifications

**Controller**
- **IC:** MCP2515
- **Interface:** SPI
- **Crystal:** 8 MHz
- **TX buffers:** 3
- **RX buffers:** 2

**Transceiver**
- **IC:** MCP2551
- **Max speed:** 1 Mbps
- **Slope ctrl:** Rs pin

**Bus**
- **Termination:** 120 ohm THT (omittable)
- **Connector:** 2-pin screw terminal
- **Wiring:** CAN_H, CAN_L only

**SPI header**
- **Pins:** VCC, GND, SI, SO, CS, SCK, INT
- **Logic:** 5V

**Breakout header J2**
- **RX0, RX1:** RX0BF / RX1BF outputs
- **TX0, TX1, TX2:** TX0RTS / TX1RTS / TX2RTS inputs

**Board**
- **CAD:** KiCad 10.0.3
- **Layers:** 2

## Files
| File | Description |
| --- | --- |
| `.gitignore` | Git ignore rules |
| `CAN module.kicad_pcb` | PCB layout |
| `CAN module.kicad_prl` | Local editor settings |
| `CAN module.kicad_pro` | KiCad project |
| `CAN module.kicad_sch` | Schematic |
| `README.md` | This file |

---

*Source files for this project. The files in this repository are the source of truth — open them in the tool listed above to inspect or edit the design.*
