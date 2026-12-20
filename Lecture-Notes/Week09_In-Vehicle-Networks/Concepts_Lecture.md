# Week 9 Lecture — In-Vehicle Networks in Detail: LIN, FlexRay, Automotive Ethernet, CAN, and CAN FD

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20

> **Learning Objectives:**
> 1. Compare the in-vehicle networks of each domain (LIN, CAN, FlexRay, MOST, TTEthernet) by speed, cost, and communication method, and explain the difference between event-triggered and time-triggered communication
> 2. Explain the master/slave structure and frame format of LIN, and compute the protected identifier, checksum, and frame time
> 3. Explain the communication cycle of FlexRay (static and dynamic segments) and its frame format
> 4. Explain why automotive Ethernet emerged, how its physical layer differs from standard Ethernet, and its role in vehicle architectures
> 5. Explain the signal levels, frames, arbitration, error handling and fault confinement, bit timing, and wake-up of CAN, and compute related values
> 6. Explain how CAN FD differs from CAN (bit rate switching, 64-byte data, DLC, CRC) and compare their transmission times

---

## Table of Contents

- [1. Comparison of Vehicle IVNs and LIN](#1-comparison-of-vehicle-ivns-and-lin)
  - [1.1 Components of Automotive Electrical and Electronic Systems](#11-components-of-automotive-electrical-and-electronic-systems)
  - [1.2 Evolution of Vehicle Networks and Bandwidth Demand](#12-evolution-of-vehicle-networks-and-bandwidth-demand)
  - [1.3 Bus Load and Jitter in Vehicle CAN Communication](#13-bus-load-and-jitter-in-vehicle-can-communication)
  - [1.4 Event-Triggered and Time-Triggered Communication](#14-event-triggered-and-time-triggered-communication)
  - [1.5 Comparison of IVNs by Domain](#15-comparison-of-ivns-by-domain)
  - [1.6 Sub-Networks and the Place of LIN](#16-sub-networks-and-the-place-of-lin)
  - [1.7 Structure of the LIN Standard](#17-structure-of-the-lin-standard)
  - [1.8 Concept and Features of LIN](#18-concept-and-features-of-lin)
  - [1.9 Roles of the Master and Slaves](#19-roles-of-the-master-and-slaves)
  - [1.10 Time-Triggered Schedule and Message Length](#110-time-triggered-schedule-and-message-length)
  - [1.11 The LIN Message Frame](#111-the-lin-message-frame)
  - [1.12 Three Types of LIN Communication](#112-three-types-of-lin-communication)
  - [1.13 Message Latency](#113-message-latency)
- [2. FlexRay and Automotive Ethernet](#2-flexray-and-automotive-ethernet)
  - [2.1 Overview of FlexRay](#21-overview-of-flexray)
  - [2.2 Characteristics of FlexRay](#22-characteristics-of-flexray)
  - [2.3 Structure of a FlexRay Node](#23-structure-of-a-flexray-node)
  - [2.4 Structure of the Communication Cycle](#24-structure-of-the-communication-cycle)
  - [2.5 FlexRay Frame Format](#25-flexray-frame-format)
  - [2.6 Bit Streams of Static and Dynamic Frames](#26-bit-streams-of-static-and-dynamic-frames)
  - [2.7 Media Access Control: Static TDMA and Dynamic Minislots](#27-media-access-control-static-tdma-and-dynamic-minislots)
  - [2.8 Why Automotive Ethernet Was Needed: The Central Gateway](#28-why-automotive-ethernet-was-needed-the-central-gateway)
  - [2.9 Limitations of MOST and USB](#29-limitations-of-most-and-usb)
  - [2.10 Emergence of Automotive Ethernet](#210-emergence-of-automotive-ethernet)
  - [2.11 Standard Ethernet Compared with Automotive Ethernet](#211-standard-ethernet-compared-with-automotive-ethernet)
  - [2.12 Characteristics of Automotive Ethernet](#212-characteristics-of-automotive-ethernet)
  - [2.13 Generations and Changes in Vehicle Architecture](#213-generations-and-changes-in-vehicle-architecture)
  - [2.14 The OPEN Alliance and BroadR-Reach](#214-the-open-alliance-and-broadr-reach)
  - [2.15 IEEE Standards Related to Automotive Ethernet](#215-ieee-standards-related-to-automotive-ethernet)
- [3. CAN in Depth and CAN FD](#3-can-in-depth-and-can-fd)
  - [3.1 Why CAN Is Needed](#31-why-can-is-needed)
  - [3.2 Features and Layer Structure of CAN](#32-features-and-layer-structure-of-can)
  - [3.3 History and Related Standards of CAN](#33-history-and-related-standards-of-can)
  - [3.4 Characteristics of CAN and Node Composition](#34-characteristics-of-can-and-node-composition)
  - [3.5 NRZ Coding and Bit Levels](#35-nrz-coding-and-bit-levels)
  - [3.6 Signal Levels of High-Speed and Low-Speed CAN](#36-signal-levels-of-high-speed-and-low-speed-can)
  - [3.7 Bit Stuffing](#37-bit-stuffing)
  - [3.8 Data Rate and Bus Length](#38-data-rate-and-bus-length)
  - [3.9 Wiring Technology and Electromagnetic Interference](#39-wiring-technology-and-electromagnetic-interference)
  - [3.10 The CAN Data Frame](#310-the-can-data-frame)
  - [3.11 Intermission and the Bus Idle State](#311-intermission-and-the-bus-idle-state)
  - [3.12 Broadcast Communication and the Communication Procedure](#312-broadcast-communication-and-the-communication-procedure)
  - [3.13 The Remote Frame](#313-the-remote-frame)
  - [3.14 Multiple Bus Access and Bit-Wise Arbitration](#314-multiple-bus-access-and-bit-wise-arbitration)
  - [3.15 Types of Message Frames](#315-types-of-message-frames)
  - [3.16 The Error Frame](#316-the-error-frame)
  - [3.17 Types of Errors and Fault Confinement](#317-types-of-errors-and-fault-confinement)
  - [3.18 Bit Timing](#318-bit-timing)
  - [3.19 Low-Power Mode and Wake-Up](#319-low-power-mode-and-wake-up)
  - [3.20 Emergence of CAN FD](#320-emergence-of-can-fd)
  - [3.21 CAN Compared with CAN FD](#321-can-compared-with-can-fd)
  - [3.22 CAN FD Frame Format](#322-can-fd-frame-format)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Comparison of Vehicle IVNs and LIN

### 1.1 Components of Automotive Electrical and Electronic Systems

The **electrical and electronic (E/E) system** of a vehicle is the entirety of the electrical and electronic devices in it and their control systems. An automotive E/E system consists of three technologies: software, hardware, and networks.

| Component | Leading technologies and companies |
|:-----|:-----|
| Software (platform) | Led by standard software platforms such as AUTOSAR and GENIVI (an alliance that built an open-source platform for in-vehicle infotainment). |
| Hardware (ECU) | Led by semiconductor companies such as Freescale, STMicroelectronics, Renesas, and NXP. |
| Network | Led by vehicle communication technologies such as LIN, CAN, CAN FD, and Ethernet. |

*Table 1. The three components of an automotive E/E system*

> **Definition:** **AUTOSAR (AUTomotive Open System ARchitecture)** is a standard architecture for ECU software created jointly by vehicle manufacturers and suppliers. It places a standardized basic software layer between the application software and the hardware so that the same application software can be moved to different ECUs.

These three components come together in a vehicle. Suppliers deliver ECUs in which a standard software platform runs on a high-performance microcontroller, and what connects these ECUs to each other is the in-vehicle network (IVN) (Week 3).

### 1.2 Evolution of Vehicle Networks and Bandwidth Demand

The electronic devices in a vehicle and their communication volume have grown rapidly.

- The number of ECUs has risen sharply in premium models: LEXUS (Toyota) uses about 100 ECUs and GENESIS (Hyundai) about 60.
- The length of electrical wiring grew from about 45 m in 1995 to about 4 km in 2000.
- The number of lines of code (LoC) in vehicle software grew from about 100 lines in 1965, and by 2009 a premium car had about 100 million lines [1].

Adding up the bandwidth required by the X-by-wire systems (Week 2) and sensors expected in the future gives the following.

| Future application | Required bandwidth |
|:-----|:-----|
| Steer-by-wire | 178 kbit/s |
| Brake-by-wire | 100 kbit/s |
| Suspension-by-wire | 128 kbit/s |
| Sensors (7 kinds including radar and infrared) | 350 kbit/s |
| Other information | 150 kbit/s |
| Total | 906 kbit/s |

*Table 2. Required bandwidth by future application*

Comparing the total of 906 kbit/s with the bandwidth of each network gives the following.

```math
\text{CAN occupancy} = \frac{906\ \text{kbit/s}}{1\ \text{Mbit/s}} = 90.6\%, \qquad \text{FlexRay occupancy} = \frac{906\ \text{kbit/s}}{10\ \text{Mbit/s}} \approx 9\%
```

With CAN, whose maximum speed is 1 Mbit/s, more than 90% of the bandwidth would be used, which is practically unmanageable, whereas FlexRay, with 10 Mbit/s per channel (20 Mbit/s when the two channels are used separately), would use only about 9%. This difference is why high-speed networks such as FlexRay are needed.

### 1.3 Bus Load and Jitter in Vehicle CAN Communication

The theoretical maximum speed of CAN is 1 Mbps, but real vehicles mainly use 250 kbps or 500 kbps to leave margin for bus length and noise.

> **Definition:** **Bus load** is the fraction of total time during which the bus is busy carrying frames.

> **Definition:** **Jitter** is the degree to which the arrival times of periodically sent messages deviate from their original period, that is, the variation of the delay.

Vehicle CAN communication has two characteristics.

- **The jitter varies widely.** Even though the total traffic is almost constant, when several messages try to send at the same moment, lower-priority messages lose arbitration and must wait, so the delay becomes irregular.
- **The bus load of premium models keeps rising.** For example, a Korean premium model with the development code KH showed a bus load of 75.9%, VI 53.6%, a Mercedes-Benz model 37.9%, and the Infiniti M35 47.5%.

![Figure 1. Traffic on a vehicle CAN bus and the control response under network jitter](../../images/Week09_p07.png)

*Figure 1. Traffic on a vehicle CAN bus and the control response under network jitter*

The left side of Figure 1 is the traffic (%) on a CAN bus over time; the instantaneous value fluctuates strongly, but the average is about 50%. The right side is the step response of a control system that regulates a rotational speed (rpm) to 1000. When the sensor and controller are connected directly (direct connection), the response converges quickly to the target, but when the network introduces jitter of 10% and 30%, the response overshoots the target considerably and oscillates before converging slowly. Jitter, in other words, is not merely a delay; it degrades the control performance itself.

For this reason, CAN design **recommends keeping the traffic at or below about 50% of the total bandwidth.** The higher the bus load, the more sharply the waiting time and jitter of low-priority messages increase.

### 1.4 Event-Triggered and Time-Triggered Communication

The communication methods of vehicle networks fall into two kinds according to how the moment of sending a message is determined.

> **Definition:** **Event-triggered communication** sends a message when an event to report (a change in a value, a request) occurs.

> **Definition:** **Time-triggered communication** sends messages only at fixed times according to a timetable defined in advance.

| Aspect | Event-triggered | Time-triggered |
|:-----|:-----|:-----|
| Nature | Nondeterministic approach: when a message will be delivered is not fixed in advance. | Deterministic approach: when a message will be delivered is fixed in advance. |
| Analogy | A private car or a taxi: it can leave whenever desired. | A train or an airplane: it departs according to a timetable. |
| Advantages | Messages can be sent as soon as needed, which is flexible, and no bandwidth is used when there is nothing to send. | Delivery times and delays are guaranteed, which suits safety-related control, and the system is easy to verify. |
| Disadvantages | When many messages pile up, delays grow and become unpredictable, like a traffic jam. | Even urgent messages must wait for their turn, schedules can become crowded, and the timetable must be redesigned to add a node. |
| Examples | CAN | TTP, the static segment of FlexRay, the LIN schedule |

*Table 3. Comparison of event-triggered and time-triggered communication*

### 1.5 Comparison of IVNs by Domain

Vehicle functions are divided into several domains according to the speed, real-time behavior, and cost they require, and each domain uses a suitable network.

| Domain | Required speed | Cost | Representative protocol |
|:-----|:-----|:-----|:-----|
| Body | Below 20 kbit/s | Low | LIN |
| Body | Below 1 Mbit/s | Low | CAN |
| Powertrain (PT) | Below 10 Mbit/s | Medium | TTP/C |
| Chassis | Below 20 Mbit/s | Medium | FlexRay |
| Multimedia | Below 25 Mbit/s | High | MOST |
| Safety | Below 100 Mbit/s | Very high | TTEthernet |

*Table 4. Required speed, cost, and representative protocol by domain*

Table 4 shows a staircase-like relationship in which speed and cost rise together. The features of each protocol are as follows.

- **LIN (body):** A low-cost single-wire bus for mechatronic systems (systems in which electric motors and mechanical devices are combined). It uses a master/slave method with a time-triggered schedule (Section 1.8).
- **CAN (body and chassis):** A universally usable bus over a twisted pair, event-triggered through identifier (ID) contention (Section 3).
- **FlexRay (chassis):** It combines the safety provided by TTP/C with the flexibility of Byteflight. The static segment operates time-triggered and the dynamic segment event-triggered (Section 2.4). The protocol specification was published in 2004 and later revised up to version 3.0 [2].
- **MOST (multimedia):** An optical-cable network for plug-and-play multimedia systems, unaffected by electromagnetic interference, with up to 22.5 Mbps. Synchronous parts such as audio and video are time-controlled, and asynchronous parts such as control messages are event-controlled.
- **TTEthernet (safety):** An integrated network for ADAS (advanced driver assistance systems), with up to 100 Mbps over twisted pair. It carries three classes of traffic on one Ethernet network. Time-triggered (TT) traffic follows SAE AS6802 [3], rate-constrained (RC) traffic follows the avionics standard ARINC 664 Part 7, and best-effort (BE) traffic follows the ordinary IEEE 802.3 Ethernet rules.

> **Definition:** **ADAS (advanced driver assistance system)** is a system that helps the driver by perceiving the surroundings with sensors, such as lane keeping, emergency braking, and adaptive cruise control.

### 1.6 Sub-Networks and the Place of LIN

A vehicle contains many small ECUs that are connected to a **sub-network** rather than directly to the large CAN backbone. A door, for example, contains a mirror, a lock, a window motor, and switches, each of which does only a simple job with little data.

![Figure 2. The CAN backbone and sub-networks of a vehicle](../../images/Week09_p16.png)

*Figure 2. The CAN backbone and sub-networks of a vehicle*

Figure 2 shows a configuration in which controllers such as the instrument cluster, the central body controller, climate control, doors, seats, and the roof are joined by a CAN backbone (blue lines), and small nodes such as mirrors, locks, lamps, and wipers are connected below each controller by sub-buses (pink lines). The 13 backbone nodes and the local nodes of the 8 subnets make 52 nodes in total. Connecting all of them with CAN would raise the cost considerably, so a cheaper network is needed for the subnets. That network is LIN.

![Figure 3. Where LIN is used in a vehicle](../../images/Week09_p17.png)

*Figure 3. Where LIN is used in a vehicle*

As Figure 3 shows, LIN is used in the roof, which has much wiring (rain sensor, light sensor, sunroof), in the steering wheel, where many controls are placed, in the seats and the climate control, which have several small motors, and in the doors (mirror, window lift, door lock). Of these, the rain sensor must be interrogated every 10-20 ms.

![Figure 4. Position of vehicle networks by incremental cost per node and speed](../../images/Week09_p18.png)

*Figure 4. Position of vehicle networks by incremental cost per node and speed*

Figure 4 places the networks with the cost of adding one node (in dollars) on the horizontal axis and speed (bit/s) on the vertical axis. From the lower left come LIN (20 kbit/s, about 1 dollar per node), the low-speed CAN-B (125 kbit/s) and the high-speed CAN-C (1 Mbit/s), the time-triggered fault-tolerant protocols (TTP/C, FlexRay) and the optical bus Byteflight (2 Mbit/s), and the optical buses D2B and MOST (25.6 Mbit/s), so the faster the network, the higher the incremental cost per node. LIN covers the cheapest end of this range.

![Figure 5. Sub-networks built with LIN and with dual-wire CAN](../../images/Week09_p20.png)

*Figure 5. Sub-networks built with LIN and with dual-wire CAN*

The upper part of Figure 5 builds a sub-network with LIN and the lower part builds the same sub-network with dual-wire CAN. With LIN, only the ECU acting as a gateway has both CAN and LIN, and satellite nodes 1-4 need only the serial communication interface (SCI) already present in the microcontroller and a LIN physical interface. With CAN, every satellite node additionally needs a CAN module, a crystal, a 5 V supply for the bus, a dual-wire interface, and a second wire and connector; these are the cost factors.

### 1.7 Structure of the LIN Standard

The LIN standard is a package of specifications: the protocol specification, an API specification for applications, a configuration language that describes the nodes, signals, frames, and schedules of a network, the physical layer specification, and a conformance test specification.

### 1.8 Concept and Features of LIN

> **Definition:** **LIN (Local Interconnect Network)** is a low-cost single-wire serial communication protocol for simple sensors and actuators in a vehicle (Week 3). It uses a physical layer that improves on ISO 9141, the K-line standard for diagnostics.

LIN has the following features [4].

- **Low-cost single wire:** It communicates over one signal wire and the vehicle body ground.
- **Up to 20 kbit/s:** The upper limit of the data rate is set by electromagnetic interference (EMI). The faster a signal changes, the more the wire radiates noise like an antenna, so the rate is kept low on a single wire.
- **Single master / multiple slaves:** One master directs all communication.
- **No arbitration needed:** Frames are sent only in the order the master determines, so collisions do not occur.
- **Based on common UART/SCI hardware:** It can be implemented with the general asynchronous serial interface (UART, SCI) that most microcontrollers already have, so the silicon cost is low.
- **Self synchronization:** Slave nodes use an inaccurate internal oscillator without a crystal or ceramic resonator and adjust their rate to the synchronization field sent by the master (Section 1.11).
- **Predictability:** The delay of a single transmission is guaranteed.

> **Definition:** A **UART (universal asynchronous receiver/transmitter)** is a hardware unit that transmits serially, one byte at a time, using start and stop bits without a separate clock line. Depending on the manufacturer, the same kind of unit is also called an SCI (serial communication interface).

### 1.9 Roles of the Master and Slaves

LIN is a master/slave protocol. The roles within a node are divided into **tasks**: the master node has both a master task and a slave task, and a slave node has only a slave task.

**Master task.** The master controls the whole bus and protocol. It controls which message is sent on the bus and when, and it is also responsible for error control.

- It determines the order and priority of messages.
- It sends the sync break, the sync byte, and the identifier field (ID field). That is, the master sends the header of every frame.
- It monitors the data bytes and check byte and evaluates their consistency.
- It acts as the clock reference, so the master needs a stable clock (a crystal).
- When the bus is inactive, it receives the wake-up break sent by a slave node and starts operating if necessary.

**Slave task.** A slave is one of the 2-16 members on the bus, and when the master sends its identifier, it receives or sends data.

- It monitors the identifiers on the bus.
- Depending on the identifier, it decides what to do (receive data, send data, or wait).
- When it is its turn to send, it transmits the data (1-8 bytes) and the check byte.
- The master node also has a slave task, so the master can become a slave when it sends its own data.

### 1.10 Time-Triggered Schedule and Message Length

LIN is time-triggered. The master sends the frame header for a given identifier at given times according to a **schedule table** defined in advance. Each frame has its own time slot in the schedule table, called a **frame slot**.

![Figure 6. Time-triggered operation of LIN: header from the master task and response from a slave task](../../images/Week09_p26.png)

*Figure 6. Time-triggered operation of LIN: header from the master task and response from a slave task*

The upper part of Figure 6 shows the master control unit and the slave control units, and the lower part is a time axis. The master task sends a 13-bit break, the synch field (hexadecimal 55), and the identifier field, and after the response spacing the corresponding slave task sends 2 bytes of data and a 1-byte block parity (checksum). The next frame begins with the next 13-bit break.

To guarantee timing, the length of each message must be predictable.

- Each message carries a fixed number of data bytes, so its minimum length can be computed.
- Each message has a **length budget of 140%** of its minimum length, a margin for small gaps that can occur between bytes and for the response delay.
- As a result, the maximum allowed length of a message is fixed, and so is the interval between two messages in the schedule table.

**Computing the frame time.** The LIN 2.x specification defines the nominal frame time as follows [4]. One byte is 10 bits including the start and stop bits, and the header, made of the break and break delimiter, the sync byte, and the identifier byte, is 34 bits.

```math
T_{header} = 34 \times T_{bit}, \quad T_{response} = 10 \times (N_{data} + 1) \times T_{bit}, \quad T_{frame,max} = 1.4 \times (T_{header} + T_{response})
```

Here $N_{data}$ is the number of data bytes and the $+1$ is the checksum byte. At 19.2 kbit/s ($`T_{bit} \approx 52.1\ \mu`$s) the results are as follows.

| Data bytes | Nominal bits | Nominal frame time | Maximum frame time (140%) |
|:-----|:-----|:-----|:-----|
| 2 | $34 + 10 \times 3 = 64$ | 3.33 ms | 4.67 ms |
| 4 | $34 + 10 \times 5 = 84$ | 4.38 ms | 6.13 ms |
| 8 | $34 + 10 \times 9 = 124$ | 6.46 ms | 9.04 ms |

*Table 5. LIN frame times at 19.2 kbit/s*

For example, a 4-byte frame must be given a frame slot of at least 6.13 ms in the schedule table. If the rain sensor must be interrogated every 10 ms, the time available in between for other frames is also determined by this calculation.

### 1.11 The LIN Message Frame

A LIN frame consists of a **message header** sent by the master and a **message response** sent by a slave.

```text
|<------------- message header ------------->|<------------- message response ------------->|
┌──────────────────┬───────────┬─────────────┬───────────────────────────────┬──────────────┐
│   synch break    │synch field│ identifier  │      0 to 8 data fields       │   checksum   │
│  (>= 13 bits     │ (0x55)    │  field      │                               │              │
│   dominant)      │           │  (6 + 2)    │                               │              │
└──────────────────┴───────────┴─────────────┴───────────────────────────────┴──────────────┘

each byte field (SCI / UART format, 10 bits):
┌───────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────┬──────┐
│ start │  0  │  1  │  2  │  3  │  4  │  5  │  6  │  7  │ stop │
│  (0)  │ LSB │     │     │     │     │     │     │ MSB │  (1) │
└───────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴─────┴──────┘
```

*Figure 7. Composition of the LIN message frame and the byte field*

The fields are as follows.

- **Synch break:** A dominant (0) period of 13 or more bits followed by a short recessive delimiter. In an ordinary byte, 0 can continue for at most 9 bits (the start bit and 8 data bits), so 13 or more bits of 0 clearly announce the start of a new frame.
- **Synch field:** Hexadecimal 55 (binary 01010101) is sent. Bytes are sent least significant bit (LSB) first, so on the wire the value changes at every bit, beginning with the start bit 0. A slave measures the time intervals between edges to determine the bit time. For example, from the first falling edge (the beginning of the start bit) to the last falling edge (the beginning of bit 7) is exactly 8 bit times, so dividing that time by 8 gives the bit time.
- **Identifier field:** The message identifier. It is described in detail below.
- **Data field:** 1-8 data bytes. Each byte is sent in UART format as 10 bits: a start bit, 8 data bits (LSB first), and a stop bit.
- **Checksum:** One byte for checking transmission errors.

**Identifier field.** An 8-bit field sent by the master node to all LIN nodes, consisting of a 6-bit identifier and 2 parity bits.

- With 6 bits there are $2^6 = 64$ different identifiers.
- An identifier denotes not the address of the receiving node but the content of the message. The identifier determines which node sends and which nodes receive, and what the data is and how long it is. Usually an identifier is related to the signals subsequently transmitted on the LIN bus.
- If an identifier is misread, another node may respond, so 2 parity bits are added to protect this sensitive field. The 8 bits formed by the 6-bit identifier and its parity are called the **protected identifier (PID)**.
- An identifier can also put the LIN slave nodes into sleep mode, after which no more data is transmitted on the LIN bus. In LIN 2.x, the sleep command is the diagnostic identifier 60 (hexadecimal 3C) sent with its first data byte set to 0 [4].

The parity bits are computed from the identifier bits $ID_0 \sim ID_5$ as follows ($\oplus$ is XOR) [4].

```math
P_0 = ID_0 \oplus ID_1 \oplus ID_2 \oplus ID_4, \qquad P_1 = \overline{ID_1 \oplus ID_3 \oplus ID_4 \oplus ID_5}
```

**A worked example.** Let us find the protected identifier of identifier hexadecimal 10 (binary 010000, that is, $ID_4 = 1$ and all others 0).

1. $P_0 = 0 \oplus 0 \oplus 0 \oplus 1 = 1$
2. $ID_1 \oplus ID_3 \oplus ID_4 \oplus ID_5 = 0 \oplus 0 \oplus 1 \oplus 0 = 1$, so $P_1 = \overline{1} = 0$
3. Written from bit 7 in the order $P_1, P_0, ID_5, \ldots, ID_0$, this is 0101 0000, so the protected identifier is hexadecimal 50.

**Data length.** In LIN 2.x the data length of each frame is set to 1-8 bytes in the configuration file [4].

**Checksum.** The checksum is the bitwise inversion of the bytes summed with an **8-bit sum with carry wrap-around** (an addition that subtracts 255 whenever the sum exceeds 255). There are two kinds according to which bytes are summed [4].

- **Classic checksum:** sums only the data bytes. Used in LIN 1.x and for diagnostic frames.
- **Enhanced checksum:** sums the protected identifier together with the data bytes. Used for ordinary frames in LIN 2.x.

**A worked example.** Let us find the classic checksum of the data 4A, 55, 93, E5 (hexadecimal).

| Step | Calculation | Running sum |
|:-----|:-----|:-----|
| 1 | 4A | 4A |
| 2 | 4A + 55 = 9F | 9F |
| 3 | 9F + 93 = 132, which exceeds 255 (FF), so 132 - FF = 33 | 33 |
| 4 | 33 + E5 = 118, 118 - FF = 19 | 19 |
| 5 | Bitwise inversion of 19: 0001 1001 → 1110 0110 | E6 |

*Table 6. Calculation of the classic checksum*

The checksum is hexadecimal E6. When the receiver sums all the data bytes and the checksum in the same way, the result must be FF for the frame to be error-free ($`19 + E6 = FF`$). The enhanced checksum of the same data including the protected identifier 50 starts the sum from 50, reaches a running sum of 69, and inverts it to 96.

![Figure 8. The LIN frame slot and the placement of signals within data bytes](../../images/Week09_p30.png)

*Figure 8. The LIN frame slot and the placement of signals within data bytes*

The upper part of Figure 8 shows that one **frame slot** consists of the header, the response space, the response, and the inter-frame space. The response space is the time a slave needs to interpret the identifier and prepare its response. The lower part shows several **signals** packed bit by bit into the data bytes. The 10-bit signal A, for example, uses the 8 bits of byte 1 and the lower 2 bits of byte 2. A frame is thus the unit of transport, while the values actually used by applications are the signals inside it.

### 1.12 Three Types of LIN Communication

The header is always sent by the master task, but there are three types according to who sends and who receives the response. Because an identifier denotes message content rather than an address, several nodes can receive one response together.

| Type | Task sending the header | Task sending the response | Task receiving the response |
|:-----|:-----|:-----|:-----|
| Slave to master | Master task of the master node | Slave transmit task of a slave node | Slave receive task of the master node |
| Master to slaves | Master task of the master node | Slave transmit task of the master node | Slave receive tasks of slave nodes A and B |
| Slave to slave | Master task of the master node | Slave transmit task of slave node A | Slave receive task of slave node B |

*Table 7. The three types of LIN communication*

Even in slave-to-slave communication the header is sent by the master, so although the two slaves communicate directly, the timing is set by the master's schedule.

### 1.13 Message Latency

Several stages of delay accumulate between the moment a sensor value changes and the moment the application of another node uses that value.

```text
 notional     new value      start of      completion of   new value        notional
 generation   available for  frame         frame           available for    consumption
     |        transmission   transmission  transmission    read call            |
     |             |              |              |              |               |
-----+-------------+--------------+--------------+--------------+---------------+-----> time
     | generation  |  scheduling  |   message    | notification |  consumption  |
     |  latency    |   latency    |   length     |   latency    |   latency     |
     |  (signal)   |   (frame)    |   (frame)    |   (frame)    |   (signal)    |
                   |<------------ LIN availability time ------->|
     |<---------------------------- maximum age (signal) ---------------------->|
```

*Figure 9. Composition of the latency from generation to consumption of a LIN message*

Of the five latencies in Figure 9, three concern the frame: the scheduling latency spent waiting for the next frame slot in the schedule table, the message length taken to transmit the frame (Section 1.10), and the notification latency until the application of the receiving node can read the new value. Their sum is the **LIN availability time**. Adding the generation latency and the consumption latency, the times an application takes to make a value available and to use a received one, gives the **maximum age** of the signal, that is, how old the consumed value can be relative to the actual physical value. Because LIN is time-triggered, the maximum scheduling latency and message length can be computed in advance, and the maximum age can therefore be guaranteed.

---

<br>

## 2. FlexRay and Automotive Ethernet

### 2.1 Overview of FlexRay

> **Definition:** **FlexRay** is a fault-tolerant, high-speed bus system built for safety-related real-time control in vehicles. Within one communication cycle it has both a time-triggered static segment and an event-triggered dynamic segment (Week 3).

FlexRay was created against the following background.

- As the volume of communication between control units grew, a communication system faster than the existing CAN that also secured reliability became necessary.
- Based on Byteflight, an optical bus that BMW developed for applications such as airbags, and on the time-triggered protocol TTP, BMW and DaimlerChrysler began development, and the FlexRay consortium, joined by semiconductor makers, suppliers, and carmakers, then developed further the time determination and error tolerance of Byteflight.
- Starting with the BMW X5 (E70), it has been applied in series production to vehicles of several manufacturers.

### 2.2 Characteristics of FlexRay

| Characteristic | Description |
|:-----|:-----|
| Synchronous frame transfer | Frames are sent in predetermined time slots, so frame latency and jitter are guaranteed. |
| Asynchronous frame transfer | Frames are sent when needed, and the prioritization among frames can be adjusted. |
| Multi-master clock synchronization | Several nodes jointly align the global time without a particular master, a distributed clock synchronization. |
| Bus guardian | Error detection and error prevention are performed by a bus guardian device. |
| Scalable fault tolerance | The network can be configured with either one channel or two channels. |

*Table 8. Characteristics of FlexRay*

> **Definition:** A **bus guardian** is an independent supervisory device that blocks a node's transmitter so that the node cannot transmit outside its assigned time slot. It prevents a faulty node from paralyzing the whole bus by emitting signals at arbitrary times (the babbling idiot problem).

FlexRay can have two channels, A and B, each operating at up to 10 Mbit/s. Sending the same data on both channels keeps communication going even if one channel fails (redundancy), and sending different data allows 20 Mbit/s in total [2].

### 2.3 Structure of a FlexRay Node

A FlexRay node (ECU) consists of the following components (the node architecture of specification version 2.1).

```mermaid
flowchart LR
    H["Host<br>application program"]
    CC["Communication<br>Controller"]
    BD["Bus Driver"]
    PS["Power Supply"]
    BUS(("Bus<br>channels A, B"))
    H <-- "communication data, configuration data and status information" --> CC
    H <-- "control data and status information" --> BD
    CC <-- "control signals, communication data" --> BD
    BD <--> BUS
    BD -. "control signals (optional)" .-> PS
```

*Figure 10. Components and interfaces of a FlexRay node*

- **Host:** the microcontroller that runs the application program. It writes data to be sent to the communication controller and reads received data, configures the communication controller, and reads its status.
- **Communication controller (CC):** runs the FlexRay protocol. It handles encoding and decoding of frames, transmission aligned to time slots, and clock synchronization.
- **Bus driver (BD):** the transceiver that converts the logic signals of the communication controller into electrical signals on the bus. The host controls the operating mode of the bus driver and reads its status.
- **Power supply:** optionally linked, for example so that the power is switched on when the bus driver detects a wake-up signal.

### 2.4 Structure of the Communication Cycle

FlexRay is time-synchronized, so each node sends data at the time allocated to it. Adding a node therefore requires changing the schedule, and even urgent data must wait for its own turn.

Media access in FlexRay is based on a repeating **communication cycle**. The cycles are numbered from 0 to 63 and return to the start every 64 cycles. A cycle consists of four parts.

![Figure 11. Structure of the FlexRay communication cycle](../../images/Week09_p40.png)

*Figure 11. Structure of the FlexRay communication cycle*

| Part | Description |
|:-----|:-----|
| Static segment | Consists of static slots of equal length. Each slot is assigned to one node, which sends its static frame from the action point, a point shortly after the slot start. The frame is followed by a channel idle delimiter (CID). |
| Dynamic segment | Consists of short minislots. Only nodes with something to send transmit, and a dynamic frame spans several minislots with variable length (Section 2.7). |
| Symbol window | A segment for sending special symbols such as the media test symbol (MTS). It is optional. |
| Network idle time (NIT) | A segment in which nobody transmits. Each node computes its clock correction values in this time and applies the correction in the offset correction segment within it. |

*Table 9. Composition of the FlexRay communication cycle*

The upper band of Figure 11 shows the cycle repeating in the order static segment, dynamic segment, symbol window, and NIT, and the lower part enlarges each part.

Time in FlexRay is organized in the four levels of Figure 12.

![Figure 12. Time hierarchy of FlexRay media access control](../../images/Week09_p45.png)

*Figure 12. Time hierarchy of FlexRay media access control*

At the top are the four parts that make up a communication cycle, and below them are the static slots and minislots, the units that decide media access. Slots and minislots consist of an integer number of **macroticks**, the network-wide common time unit shared by all nodes, and one macrotick consists of several **microticks**, the local time unit derived from each node's oscillator. Clock correction is done by adjusting the number of microticks in a macrotick.

### 2.5 FlexRay Frame Format

A FlexRay frame consists of a header, a payload, and a trailer.

```text
|<------------------------- header (5 bytes) -------------------------->|<- payload ->|<- trailer ->|
┌──┬──┬──┬──┬──┬───────────┬────────────┬──────────────┬────────────────┬─────────────┬─────────────┐
│ 1│ 2│ 3│ 4│ 5│  Frame ID │  Payload   │  Header CRC  │  Cycle count   │  Data 0..n  │     CRC     │
│  │  │  │  │  │           │   length   │              │                │             │  (24 bits)  │
└──┴──┴──┴──┴──┴───────────┴────────────┴──────────────┴────────────────┴─────────────┴─────────────┘
|<-- 5 bits -->|  11 bits      7 bits       11 bits          6 bits       0-254 bytes     24 bits
         |<-- covered by header CRC --->|
 1: reserved  2: payload preamble indicator  3: null frame indicator
 4: sync frame indicator  5: startup frame indicator
```

*Figure 13. Format of a FlexRay frame*

| Field | Bits | Meaning |
|:-----|:-----|:-----|
| Indicator bits | 5 | Five 1-bit flags. The reserved bit is always 0, the payload preamble indicator signals a network management vector or a message ID at the beginning of the payload, the null frame indicator signals with 0 a null frame without valid data, and the sync frame and startup frame indicators mark frames used for clock synchronization and network startup. |
| Frame ID | 11 | The number of the slot in which the frame is sent. Values 1-2047 are used. |
| Payload length | 7 | The length of the payload in 2-byte units (words): 0-127 words, that is, 0-254 bytes (0-2,032 bits). |
| Header CRC | 11 | A CRC protecting the sync frame indicator, startup frame indicator, frame ID, and payload length. |
| Cycle count | 6 | The number of the current communication cycle, 0-63. |
| Payload | 0-2,032 | The actual data. |
| Trailer CRC | 24 | A 24-bit CRC protecting the entire header and payload. |

*Table 10. Fields of a FlexRay frame*

Because the payload length is counted in 2-byte units, 7 bits can express up to $127 \times 2 = 254$ bytes. Compared with the maximum of 8 bytes in CAN, one frame can carry more than 30 times as much data.

### 2.6 Bit Streams of Static and Dynamic Frames

![Figure 14. Bit stream of a FlexRay static frame](../../images/Week09_p42.png)

*Figure 14. Bit stream of a FlexRay static frame*

On the actual wire a frame is transmitted together with coding sequences. As the bit stream in the lower part of Figure 14 shows, the frame begins with the transmission start sequence (TSS, a low period of 3-15 bits) and the frame start sequence (FSS, one high bit), every byte is preceded by a byte start sequence (BSS, 2 bits) whose falling edge lets the receiver realign its bit timing, and the last byte is followed by the frame end sequence (FES, 2 bits) and then the 11-bit CID. A dynamic frame adds after the FES a dynamic trailing sequence (DTS), which aligns the end of the frame with the action point of the next minislot.

### 2.7 Media Access Control: Static TDMA and Dynamic Minislots

Within one communication cycle, FlexRay provides two media access methods.

**1. Static TDMA (time division multiple access).** Each slot of the static segment is assigned in advance to the one node with the same frame ID. A node sends only at the action point of its own slot, so there are no collisions, and delivery time and jitter are guaranteed. Even when there is no data to send, the slot belongs to that node and a null frame is sent; this is the price of the time-triggered method.

**2. Dynamic mini-slotting.** In the dynamic segment, the slot counter keeps counting up from where the static segment left off.

1. If the node whose frame ID equals the value of the slot counter has data to send, it sends a frame at the action point of that minislot. Several minislots pass before the frame ends, and the counter stops in the meantime.
2. If that node has no data to send, only one minislot passes and the counter increases by 1.
3. If the minislots remaining in the dynamic segment are not enough to send the frame, the node waits for the next cycle.

```text
slot counter :  61 |       62       | 63 |   64   | 65 | 66 | ...
minislots    : [  ]|[  ][  ][  ][  ]|[  ]|[  ][  ]|[  ]|[  ]| ...
activity     : idle|  frame ID 62   |idle| ID 64  |idle|idle| ...
```

*Figure 15. An example of minislot use in the dynamic segment*

In Figure 15, the nodes with frame IDs 61 and 63 have nothing to send, so only one minislot each passes, while the node with ID 62 sends a frame using 4 minislots and the node with ID 64 one using 2. Because the slot counter passes the IDs in increasing order, **a smaller frame ID means a higher priority.** A node with nothing to send uses only one minislot, so the dynamic segment carries event-triggered messages efficiently.

### 2.8 Why Automotive Ethernet Was Needed: The Central Gateway

The need for automotive Ethernet began with the **central gateway ECU**. In 2004, BMW decided to introduce a central gateway ECU in its 2008 models. The roles of the central gateway ECU are as follows.

1. It acts as a router between the CAN, FlexRay, and MOST buses.
2. It acts as the self-diagnosis and programming interface to the outside of the vehicle.

In particular, a scheme was planned to update the software of every ECU in the vehicle through the on-board diagnostics (OBD) connector so that users would always have the latest software, and the use of Ethernet was considered for this purpose. The existing methods lacked the bandwidth.

- High-speed CAN (HS-CAN) was used for OBD; its rate is 500 kbps (half the maximum of 1 Mbps), and after removing the overhead imposed by the protocol specification the actual data rate is around 200 kbps.
- The software data of a 2008 vehicle was expected to reach about 1 GB, with some multimedia data such as maps at around 100 MB, and devices using FlexRay also generated considerable traffic.

**A worked example.** The time to send 1 GB ($8 \times 10^9$ bits) at 200 kbps is as follows.

```math
\frac{8 \times 10^9\ \text{bits}}{2 \times 10^5\ \text{bits/s}} = 4 \times 10^4\ \text{s} \approx 11.1\ \text{hours}
```

Taking 11 hours to update the software of one car at a workshop is unacceptable. Sending the same data over 100 Mbps Ethernet takes only $8 \times 10^9 / 10^8 = 80$ seconds.

### 2.9 Limitations of MOST and USB

Before Ethernet, BMW tried to develop and apply MOST and USB, but both ran into limitations.

**Problems of MOST 25.**

- **Insufficient data rate and heavy resource requirements:** The maximum bandwidth actually achievable on the asynchronous data channel was only about 7 Mbps, and reaching it required collecting 64 packets and processing them together, which consumed much RAM and CPU capacity.
- **Unsuitable topology:** Self-diagnosis means briefly connecting a tester at a workshop, but MOST is a ring topology, so connecting a tester might require breaking the ring or adding a second ring.
- **High price:** The interface components were expensive, and the communication method was unfamiliar to developers.

**Problems of automotive USB.**

- **Reliability and robustness problems:** The 480 Mbps of USB 2.0 is ample speed, but achieving vehicle-grade reliability required very expensive cables and connectors.
- **Insufficient cable length:** The limit was about 4 m, which made it hard to use for software updates or diagnostics in a large workshop.
- **No network support:** In USB one host controls the devices, so a tester and software update equipment could not be connected at the same time.

### 2.10 Emergence of Automotive Ethernet

The next technology investigated was Ethernet.

- The first automotive Ethernet to appear was 100BASE-TX Ethernet, the same as in office LANs.
- Ethernet offers sufficient data rates, is widely used, and supports networking.
- It also suits the interface to the outside of the vehicle, and several self-diagnosis or software update channels can be connected at the same time.
- In 2011 the OPEN (One-Pair Ether-Net) Alliance for automotive Ethernet was founded and development began (Section 2.14).
- From 2015, BMW, Jaguar, and Volkswagen began full-scale adoption.
- In 2015 IEEE established the automotive Ethernet standard IEEE 802.3bw-2015, an amendment to the Ethernet standard that defines the physical layer specifications and management parameters for 100 Mb/s operation over a single balanced twisted pair cable (100BASE-T1) [5].

### 2.11 Standard Ethernet Compared with Automotive Ethernet

The basic structure of automotive Ethernet, that is, the MAC and the frame format, is the same as that of ordinary Ethernet (Week 7). What differs is the physical layer.

| Aspect | Twisted pairs | Number of wires |
|:-----|:-----|:-----|
| Standard Ethernet (100BASE-TX) | Uses 2 pairs: 1 pair for receiving, 1 pair for transmitting | 4 wires |
| Automotive Ethernet (100BASE-T1) | Uses 1 pair for both receiving and transmitting | 2 wires |

*Table 11. Line composition of standard and automotive Ethernet*

Because of the harsh electromagnetic and environmental conditions in vehicles, automotive Ethernet uses short cables (about 15 m or less), and it was developed to reflect requirements such as electromagnetic compatibility, waterproofing, temperature, humidity, and vibration.

![Figure 16. Physical layer structure of standard Ethernet 100BASE-TX and automotive Ethernet 100BASE-T1](../../images/Week09_p53.png)

*Figure 16. Physical layer structure of standard Ethernet 100BASE-TX and automotive Ethernet 100BASE-T1*

100BASE-TX at the top of Figure 16 is a dual simplex scheme that uses each of two pairs in one direction only. 100BASE-T1 at the bottom is a full-duplex scheme that sends and receives 100 Mbps in both directions simultaneously over one pair. To send and receive on the same line at once, the receiver must subtract its own transmitted signal (the echo) from the received signal, which is called echo cancellation [5].

| Standard | MAC interface | Coding and modulation | Line |
|:-----|:-----|:-----|:-----|
| 100BASE-TX (Fast Ethernet) | MII | 4B/5B, MLT-3 | 100 Mbit/s per pair, 125 MBaud, unidirectional, 2 pairs |
| 1000BASE-T (Gigabit Ethernet) | GMII | 8B/9B, PAM-5 | 250 Mbit/s per pair, 125 MBaud, bidirectional, 4 pairs |
| BroadR-Reach (automotive Ethernet) | MII | PCS, PAM-3 | 100 Mbit/s per pair, 66.6 MBaud, bidirectional, 1 pair |

*Table 12. Comparison of Ethernet physical layers*

> **Definition:** **Baud** is the number of symbols (signal levels) sent per second.

> **Definition:** **PAM-n (pulse amplitude modulation)** is modulation using n voltage levels, in which one symbol carries at most $\log_2 n$ bits.

In Table 12, BroadR-Reach sends 100 Mbit/s at 66.6 MBaud, so one symbol carries $100 / 66.67 = 1.5$ bits. Three-level PAM-3 can carry at most $\log_2 3 \approx 1.58$ bits per symbol, so this is feasible. Compared with 100BASE-TX, which uses 125 MBaud because of its 4B/5B code, the lower symbol rate narrows the frequency band of the signal and correspondingly reduces electromagnetic radiation, which makes it easier to meet the EMC (electromagnetic compatibility) requirements of vehicles.

### 2.12 Characteristics of Automotive Ethernet

- **Address-based communication and service protocols:** Ethernet exchanges data based on an addressing scheme, and automotive Ethernet additionally uses separate protocols for services and functions such as Ethernet AVB (Audio Video Bridging) (Section 2.15).
- **High data rates:** With support for up to 10 Gbps, several CAN buses can be connected over a single Ethernet link, reducing the cost of wiring, installation, and maintenance accordingly.
- **QoS and TSN support:** It supports quality of service (QoS) and time-sensitive networking (TSN), so both real-time communication and prioritized data transmission are possible.
- **Ease of technical updates:** Being based on widely used technology, it can readily be updated by applying new Ethernet technologies.
- **One-to-one full-duplex connections through switches:** Nodes are connected 1:1 to switches rather than by a bus, two controllers can send and receive at the same time (Section 2.11), and switches forward packets according to their destination addresses (Week 4).
- **Hierarchical structure:** Main networks and sub-networks can be arranged hierarchically.

### 2.13 Generations and Changes in Vehicle Architecture

Automotive Ethernet has developed over three generations.

| Generation | Period | Applications | Related technologies |
|:-----|:-----|:-----|:-----|
| 1st | Around 2010 | Independent subsystems and diagnostics, ECU flashing, rear-view cameras | 100BASE-TX Fast Ethernet (IEEE 802.3u), diagnostics over IP (ISO 13400) |
| 2nd | Around 2015 | Infotainment and driver assistance systems | BroadR-Reach (OPEN Alliance), Energy-Efficient Ethernet (IEEE 802.3az), A/V Bridging Gen 1, video communication interface (ISO 17215) |
| 3rd | Around 2020 | Ethernet as the network backbone | Single-pair Gigabit Ethernet, partial networking, A/V Bridging Gen 2, time-triggered Ethernet |

*Table 13. Generations of automotive Ethernet*

![Figure 17. Central gateway architecture and Ethernet backbone architecture](../../images/Week09_p58.png)

*Figure 17. Central gateway architecture and Ethernet backbone architecture*

In (a) of Figure 17, a single central gateway connects the HS-CAN, LS-CAN, FlexRay, and MOST buses directly and provides the external diagnosis port. In (b), domain control units (DCUs) sit on an Ethernet backbone, each DCU handles lower-level buses such as LS-CAN, HS-CAN, and FlexRay, and an Ethernet switch (SW) connects the Ethernet devices and the diagnosis port. In (b), large volumes of data between domains travel over the high-speed Ethernet backbone, removing the bottleneck of the central gateway.

The four representative applications of automotive Ethernet are ADAS, which gathers the large data volumes of cameras and radars, diagnostics and software updates (OBD, on-board diagnostics), infotainment, and the gateway backbone that connects different vehicle networks.

![Figure 18. Outlook for the development of automotive E/E architecture](../../images/Week09_p60.png)

*Figure 18. Outlook for the development of automotive E/E architecture*

Figure 18 shows the stages of automotive E/E architecture proposed by Bosch.

| Stage | Description |
|:-----|:-----|
| Modular | Each function has its own ECU ("one function, one box"). |
| Integration | ECUs are merged, and hardware and software are integrated into existing ECUs. |
| Centralization | Central domain control units (DCUs) are introduced for each domain, and basic controllers are standardized. |
| Fusion | The boundaries between domains melt and the DCUs are fused. |
| Vehicle computer | All DCUs are merged into one centralized vehicle computer. |
| Vehicle cloud computing | Cloud computing supplements the computing embedded in the vehicle. |

*Table 14. Stages of automotive E/E architecture*

The growing complexity of ADAS and infotainment (IVI) drives the change to later stages, and the higher the stage, the more large data volumes flow among a few high-performance computers, so the role of Ethernet as a high-speed backbone grows.

What the automotive market requires of automotive Ethernet is reliability in harsh environments such as extreme cold, **lower costs**, **higher efficiency**, passing strict **EMC tests**, and **low power consumption**. Automotive Ethernet technologies that meet these requirements include BroadR-Reach of the OPEN Alliance (OABR, OPEN Alliance BroadR-Reach) and 100BASE-T1 and 1000BASE-T1 of IEEE (the latter called RTPGE, reduced twisted pair gigabit Ethernet, during development).

### 2.14 The OPEN Alliance and BroadR-Reach

The **OPEN Alliance SIG (One-Pair Ether-Net Alliance Special Interest Group)** is an organization founded in November 2011 to create Ethernet standards suited to the vehicle environment and to spread their use [6].

- Its development goal is an integrated network for ADAS.
- It standardizes only the physical layer (PHY) and follows the existing IEEE 802.3 Ethernet standard above it.
- It adopted Broadcom's BroadR-Reach Ethernet technology as its standard. This technology later became the basis of IEEE 802.3bw (100BASE-T1).

A BroadR-Reach PHY connects to the MAC through the same MII (or RGMII) interface as a standard PHY. Unlike a standard 10/100/1000BASE-T PHY, which connects through four pairs, magnetics (transformers), and an RJ-45 connector, a BroadR-Reach PHY uses only one pair. The MAC and higher software can therefore stay unchanged while only the PHY is replaced (the implementation model of Week 7).

![Figure 19. An example vehicle network based on BroadR-Reach and a media converter](../../images/Week09_p67.png)

*Figure 19. An example vehicle network based on BroadR-Reach and a media converter*

The upper part of Figure 19 is an example configuration of an autonomous driving domain. Data from four cameras, a radar, and a lidar is collected through Ethernet switches into an AUTOSAR-based Ethernet gateway and an autonomous driving DCU, and the gateway connects the map and the V2X unit with the powertrain, safety, body, and chassis domains. The board at the bottom is a **BroadR-Reach media converter (MC)**, which converts between ordinary Ethernet (RJ-45) and BroadR-Reach (single-pair) signals so that ordinary equipment such as a PC can test and monitor automotive Ethernet.

### 2.15 IEEE Standards Related to Automotive Ethernet

The IEEE standards used for automotive Ethernet fall into three groups.

| Group | Standard | Contents |
|:-----|:-----|:-----|
| AVB: time sync, bandwidth reservation and guarantee | IEEE 802.1AS-2011, 802.1Qav, 802.1Qat | Time synchronization, queuing and credit-based shaping for time-sensitive streams, and the stream reservation protocol (SRP) |
| TSN: reduced and guaranteed latency, redundancy | IEEE 802.1Qbu, 802.1Qbv, 802.1CB | Packet preemption, time-aware traffic scheduling, and frame replication and elimination for reliability |
| Automotive PHY: low-cost single-pair UTP, better EMI | IEEE 802.3bw | 100BASE-T1: 100 Mb/s PHY over a single balanced twisted pair, 15 m, full duplex, PAM-3 encoding [5] |
| Automotive PHY | IEEE 802.3bp | 1000BASE-T1: 1 Gb/s PHY over a single balanced twisted pair, 15 m, full duplex, PAM-3 encoding [7] |

*Table 15. IEEE standards related to automotive Ethernet*

> **Definition:** **AVB (Audio Video Bridging)** is a set of IEEE 802.1 standards for delivering audio and video streams over Ethernet without interruption within bounded delay.

> **Definition:** **TSN (time-sensitive networking)** extends its scope to control data in vehicles and industry.

> **Supplement:** **10BASE-T1S and the zonal architecture.** IEEE Std 802.3cg-2019 (approved on November 7, 2019) defined Ethernet running at 10 Mb/s over a single twisted pair [8]. Among its PHYs, 10BASE-T1S is a multidrop bus in which several nodes share one line; up to eight nodes are connected to one line, and PHY-level collision avoidance (PLCA) lets each node transmit only in its own turn, following the beacon sent by node 0 [9]. This has started a movement to move even the low-speed sensor data so far carried by CAN, LIN, and FlexRay onto Ethernet and to connect the whole vehicle by Ethernet, and the technology is regarded as a good fit for the zonal architecture, which groups controllers and wiring by location in the vehicle (zone) rather than by function (domain) [9].

---

<br>

## 3. CAN in Depth and CAN FD

### 3.1 Why CAN Is Needed

As systems became larger, smarter, and more flexible, the number of field devices such as sensors, actuators, and controllers grew exponentially. Traditional **point-to-point connection** links sensors and controllers directly, so the more devices there are, the more wires and cables grow, also exponentially.

```mermaid
flowchart TB
    subgraph P2P["Point-to-point connection"]
        S1a[S1] --- C1a((C1))
        A1a[A1] --- C1a
        S1a --- C2a((C2))
        A1a --- C2a
        S2a[S2] --- C1a
        A2a[A2] --- C1a
        S2a --- C2a
        A2a --- C2a
    end
    subgraph BUS["Bus topology connection"]
        S1b[S1] --- L[["Shared bus"]]
        A1b[A1] --- L
        S2b[S2] --- L
        A2b[A2] --- L
        C1b((C1)) --- L
        C2b((C2)) --- L
    end
```

*Figure 20. Point-to-point connection and bus topology connection*

In Figure 20, S is a sensor, A an actuator, and C a controller. If two sensors and two actuators must each communicate with two controllers, point-to-point connection needs $4 \times 2 = 8$ links, whereas a bus needs only one shared line. **Bus topology connection**, which emerged as an alternative to point-to-point connection, links all devices with shared wires and has the following advantages.

1. Wiring is reduced.
2. Fault monitoring and troubleshooting are easier.
3. Design changes are easier: a new device only has to be attached to the bus.
4. Maintenance is easier.

### 3.2 Features and Layer Structure of CAN

CAN (Controller Area Network) began development as an internal Bosch project in 1983, was officially introduced in 1986, and was standardized as ISO 11898 in 1993. It uses serial communication and has a two-layer structure that defines only the physical layer and the data link layer (Table 1 of Week 3). The data link layer is further divided into the LLC (data transfer, remote data request, message filtering, recovery management and overload notification) and the MAC (framing and arbitration, error checking and error flags, fault confinement, bit timing), in the same way as the IEEE 802 reference model covered in Week 7. Layers 3 through 7 are not defined by the CAN specification.

### 3.3 History and Related Standards of CAN

Beyond the three years given in Section 3.2, the history of CAN continues with the publication of the Bosch CAN 2.0 specification in 1991, the first vehicle using CAN, released by Mercedes-Benz in 1992, the release of CAN FD (CAN with Flexible Data Rate) by Bosch in 2012, and the standardization of CAN FD in ISO 11898-1 in 2015.

The CAN 2.0 specification defines both the standard frame (CAN 2.0A) and the extended frame (CAN 2.0B) [10]. The parts of ISO 11898 are listed in Table 2 of Week 3.

### 3.4 Characteristics of CAN and Node Composition

CAN is a serial communication protocol that supports distributed real-time control and multiplexing. Its characteristics are as follows.

- **Serial data communication, multi-master bus communication:** Every node can start transmitting on its own when the bus is free.
- **Asynchronous transmission, time-division multiplexing:** It transmits without a separate clock line, and the messages of several nodes share one bus by dividing time.
- **Maximum data rate 1 Mbps:** for a bus length of about 30 m or less.
- **Maximum transmission distance 1,000 m:** when the rate is lowered to about 62.5 kbps (Section 3.8).
- **Up to 32 nodes:** at 1 Mbps. The number of nodes that can be attached is set by the electrical load the transceiver can drive, so it may be larger depending on the transceiver (Week 3).

A CAN node (ECU) consists of a microcontroller (MCU), a CAN controller, and a CAN transceiver, and it is connected to the CAN_H and CAN_L wires of an unshielded twisted pair (UTP). There is a 120 Ω termination resistor at each end of the bus (Week 3). In a bus node conforming to ISO 11898-2, the CAN controller and the transceiver are connected by three lines: Tx, the serial data output from the controller to the transceiver; Rx, the input in the opposite direction; and Vref, the reference voltage output of the transceiver (nominally $`0.5\,V_{CC}`$).

External connections often use a D-sub 9-pin connector, in which pin 2 is CAN_L, pin 7 is CAN_H, and pin 3 is CAN ground (Table 5 of Week 3).

### 3.5 NRZ Coding and Bit Levels

CAN carries bits with **NRZ (non-return-to-zero)** coding. NRZ keeps the level unchanged for the whole bit time. In contrast, with **RZ (return-to-zero)** coding the signal always returns to 0 within each bit period. NRZ can send more bits in the same bandwidth, but if the level does not change for a long time, the receiver's ability to stay synchronized degrades (Section 3.7).

The bit levels of CAN are as follows.

- **Dominant:** binary 0
- **Recessive:** binary 1

```text
bit value       1      0      0      1      0      1      1
             _______               ______        _____________    recessive (1)
TX logic            |_____________|      |______|                 dominant (0)
             |<--->|
             1 bit time
```

*Figure 21. NRZ bit levels of the controller transmit signal (TX)*

Figure 21 shows the TX logic signal of the controller. Recessive (1) is the high level (for example, 5 V) and dominant (0) is the low level (0 V), and the level does not change while the same value continues. The differential voltage on the bus is the opposite: large when dominant and close to 0 when recessive (Section 3.6).

### 3.6 Signal Levels of High-Speed and Low-Speed CAN

![Figure 22. Bus voltages and transmit and receive logic of high-speed and low-speed CAN](../../images/Week09_p78.png)

*Figure 22. Bus voltages and transmit and receive logic of high-speed and low-speed CAN*

| Aspect | High-speed CAN | Low-speed CAN |
|:-----|:-----|:-----|
| Standard | ISO 11898-2 | ISO 11898-3 |
| Rate | 125 kbps-1 Mbps | 10 kbps-125 kbps |
| $`V_{CAN\_H}`$, $`V_{CAN\_L}`$ when recessive | Both about 2.5 V | About 0 V, about 5 V |
| $`V_{CAN\_H}`$, $`V_{CAN\_L}`$ when dominant | About 3.5 V (2.75-4.5 V), about 1.5 V (0.5-2.25 V) | About 3.6 V, about 1.4 V |
| $`V_{CAN\_H} - V_{CAN\_L}`$ when recessive | About 0 V (-0.5 to 0.05 V) | About -5 V |
| $`V_{CAN\_H} - V_{CAN\_L}`$ when dominant | About 2.0 V (1.5-3.0 V) | About 2.2 V (2.2-5.0 V) |

*Table 16. Signal levels of high-speed and low-speed CAN*

The top of Figure 22 is the TX logic of the controller, the middle shows the voltages of the two bus wires and their difference, and the bottom is the RX logic that the transceiver returns to the controller. In both schemes, when TX is 0 (dominant), CAN_H rises and CAN_L falls, so the differential voltage becomes positive. Low-speed CAN keeps the two wires apart at 0 V and 5 V even in the recessive state, so when one wire is broken or short-circuited the transceiver can continue communicating with the voltage of the remaining wire alone. This is why low-speed CAN is called fault-tolerant CAN.

### 3.7 Bit Stuffing

In NRZ, no edge for resynchronization occurs when the next bit has the same value. **Bit stuffing** is therefore used to keep all bus nodes synchronized. After sending five consecutive bits of the same value, the transmitter inserts one stuff bit of the opposite value, and the receiver removes it. Six consecutive bits of the same value constitute a stuff error. An example of the bit sequence to transmit, the stuffed sequence, and the de-stuffed received sequence is the same as Figure 7 of Week 3.

### 3.8 Data Rate and Bus Length

When the rate is lowered to about 50-62.5 kbps, a CAN bus can be up to 1 km long. Raising the rate requires a shorter bus.

| Data rate | Bus length | Nominal bit time | Rate × length (Mbit/s × m) |
|:-----|:-----|:-----|:-----|
| 1 Mbit/s | 30 m | 1 µs | 30 |
| 800 kbit/s | 50 m | 1.25 µs | 40 |
| 500 kbit/s | 100 m | 2 µs | 50 |
| 250 kbit/s | 250 m | 4 µs | 62.5 |
| 125 kbit/s | 500 m | 8 µs | 62.5 |
| 62.5 kbit/s | 1000 m | 16 µs | 62.5 |
| 20 kbit/s | 2500 m | 50 µs | 50 |
| 10 kbit/s | 5000 m | 100 µs | 50 |

*Table 17. Practical bus lengths of CAN*

As the "Rate × length" column of Table 17 shows, the product of the two values is roughly constant. For bit-wise arbitration to work, the round-trip time of the signal on the bus plus the delays of the transceivers and controllers must fit within a part of the bit time (Prop_Seg in Section 3.18). Doubling the length doubles the round-trip delay, so the bit time must grow by the same factor, that is, the rate must be halved. The product is smaller on short buses because the fixed delays of the components, which do not depend on length, weigh more heavily.

### 3.9 Wiring Technology and Electromagnetic Interference

- To minimize reflections on the bus line, the bus is built as a linear (single line) structure.
- Both ends must be terminated with 120 Ω resistors.
- The length of the trunk cable follows the practical bus length of Table 17.
- Drop cables branching from the trunk to the nodes are kept as short as possible, at most 0.3 m at 1 Mbps. The end of a drop cable is not terminated, so reflections occur there if it is long.
- The cable is an unshielded twisted pair.

**Electromagnetic interference (EMI).** CAN determines values from the voltage difference between two wires, so it is unaffected when both wires pick up the same noise (Week 3).

### 3.10 The CAN Data Frame

The **data frame** is the frame of ordinary CAN communication. According to the length of the identifier, there are standard frames (CAN 2.0A, 11 bits) and extended frames (CAN 2.0B, 29 bits).

```text
standard frame (CAN 2.0A), field numbers 1-12:
   1        2         3     4    5     6      7       8     9     10    11    12
┌─────┬────────────┬─────┬─────┬────┬─────┬────────┬─────┬─────┬─────┬─────┬─────┬─────┐
│ SOF │ Identifier │ RTR │ IDE │ r0 │ DLC │  Data  │ CRC │ DEL │ ACK │ DEL │ EOF │ IFS │
│  1  │     11     │  1  │  1  │ 1  │  4  │  0-64  │  15 │  1  │  1  │  1  │  7  │  3  │
└─────┴────────────┴─────┴─────┴────┴─────┴────────┴─────┴─────┴─────┴─────┴─────┴─────┘
```

*Figure 23. CAN 2.0A standard data frame*

The numbers in Figure 23 are bit counts. The arbitration field is 12 bits in a standard frame (the 11-bit identifier and RTR) and 32 bits in an extended frame (CAN 2.0B), which uses a 29-bit identifier (11-bit base identifier, SRR, IDE, 18-bit identifier extension, RTR) (Figure 9 of Week 3). The control field is 6 bits (IDE or r1, r0, and the 4-bit DLC). The meanings of fields 1-12 of the standard frame are as follows.

| No. | Field | Bits | Role |
|:-----|:-----|:-----|:-----|
| 1 | SOF (start of frame) | 1 | Dominant (0); announces the start of a message and synchronizes all nodes after the idle state. |
| 2 | Identifier | 11 | Sets the priority of the message; the smaller the binary value, the higher the priority. It is 29 bits in an extended frame. Used for arbitration together with RTR. |
| 3 | RTR (remote transmission request) | 1 | Distinguishes data frames from remote frames. Data frames are dominant (0) and remote frames recessive (1). |
| 4 | IDE (identifier extension) | 1 | Distinguishes standard from extended frames. Dominant (0) means 2.0A and recessive (1) means 2.0B. |
| 5 | r (r0) | 1 | A reserved bit. In CAN FD this position distinguishes CAN frames from CAN FD frames: dominant (0) means CAN and recessive (1) means CAN FD (Section 3.22). |
| 6 | DLC (data length code) | 4 | Gives the number of bytes of data to be transmitted. |
| 7 | Data field | 0-64 | 0-8 bytes of data. |
| 8 | CRC sequence | 15 | A CRC computed over the bit sequence from SOF through the data field, ensuring the validity of the message (Section 3.5 of Week 7). |
| 9 | CRC delimiter | 1 | Recessive (1); marks the end of the CRC. |
| 10 | ACK slot | 1 | Confirms whether the receiving nodes received the message correctly. The transmitter sends recessive, and a receiver that received correctly overwrites it with dominant. Dominant (0) means normal and recessive (1) means abnormal. |
| 11 | ACK delimiter | 1 | Recessive (1); marks the end of the ACK. |
| 12 | EOF (end of frame) | 7 | Seven consecutive recessive bits mark the end of the message. |

*Table 18. Fields of the CAN standard data frame*

> **Note:** Some sources reverse the RTR values, giving dominant (0) for remote frames and recessive (1) for data frames, but in the specification the RTR of a data frame is dominant [10]. Consequently, when a data frame and a remote frame with the same identifier arbitrate at the same time, the data frame wins (Section 3.13). Descriptions of the CRC as "16 bits" refer to the whole CRC field, the 15-bit CRC sequence plus the 1-bit CRC delimiter.

The 4 bits of the DLC give the number of data bytes, 0-8, in binary (for example, 1000 means 8 bytes). If the DLC is 9-15 (1001-1111), classical CAN treats it as 8 bytes [10]. CAN FD assigns longer lengths to these values (Section 3.22).

### 3.11 Intermission and the Bus Idle State

After the EOF comes a 3-bit **intermission (ITM)** needed before the next message. During the intermission no node may start a data frame or a remote frame.

```text
┌──────┬─────┬──────┬─────┬────────┬────────┬──────────┐
│ ...  │ CRC │ ACK  │ ACK │  EOF   │  ITM   │ bus idle │
│      │ DEL │ slot │ DEL │ 7 bits │ 3 bits │          │
└──────┴─────┴──────┴─────┴────────┴────────┴──────────┘
                    |<- 11 recessive bits ->|
```

*Figure 24. Recessive bits from the ACK delimiter to bus idle*

The 1-bit ACK delimiter, the 7-bit EOF, and the 3-bit ITM add up to $1 + 7 + 3 = 11$ consecutive recessive bits. When 11 recessive bits have followed from the ACK delimiter and the intermission has ended, a node judges that the bus is **idle**. Within a frame, bit stuffing prevents the same value from continuing for more than five bits, so 11 consecutive recessive bits are a sure sign that a frame has ended. For this reason a newly powered node also joins bus communication only after observing 11 consecutive recessive bits [10].

### 3.12 Broadcast Communication and the Communication Procedure

CAN uses broadcast communication (Week 3). Every node listens to the frames of the transmitting station, and each node decides by itself, with its acceptance filter, whether to accept a frame. The flow in which a node checks the bus and then sends or receives is as in Figure 13 of Week 3.

CAN provides two communication services. In the write object, a producer broadcasts a data frame, and in the read object, a consumer makes a request with a remote frame and the producer responds with a data frame (Section 3.13).

### 3.13 The Remote Frame

> **Definition:** A **remote frame** is a frame that a CAN node uses to ask another node to send the data of a particular identifier. It is also called a remote transmission request (RTR).

The format of a remote frame is as follows.

- The arbitration and control fields are the same as in a data frame, and both CAN 2.0A and 2.0B are supported.
- There is no data field.
- In CAN 2.0A the RTR is recessive (1). In CAN 2.0B the SRR, IDE, and RTR are all recessive (1).
- The DLC contains the length of the requested data.

Data is requested and received with a remote frame as follows.

```mermaid
sequenceDiagram
    participant C1 as Controller 1
    participant BUS as CAN bus
    participant C2 as Controller 2 (owner of ID 4)
    C1->>BUS: ① Remote frame (ID 4, RTR = 1)
    BUS->>C2: Remote request received
    Note over C2: Prepare the data of ID 4
    C2->>BUS: ② Data frame (ID 4, RTR = 0, data)
    BUS->>C1: Data received
    Note over BUS: Other nodes also receive this data frame
```

*Figure 25. Requesting and receiving data with a remote frame*

In Figure 25, controller 1 sends a remote frame with identifier 4, and controller 2, which is responsible for that identifier, responds in the next communication with a data frame of the same identifier. Because communication is broadcast, the other nodes also receive this data frame. Remote frames are rarely used in vehicles, because most ECUs in a vehicle send their values on their own at fixed periods.

### 3.14 Multiple Bus Access and Bit-Wise Arbitration

The CAN protocol allows different nodes to access the bus at the same time. When several nodes access the bus at once, **arbitration** is needed, and CAN resolves it with **CSMA/CD+AMP (carrier sense multiple access with collision detection and arbitration on message priority)** (Week 3). This arbitration is non-destructive and bit-wise.

**The CSMA/CD part.** Each node keeps listening to the bus line while transmitting and compares the data it sent with the data on the bus. If the two differ, it stops transmitting immediately. Continuing to transmit after another node's transmission has already won is meaningless, so this avoids wasting time.

> **Note:** Saying in a description of CSMA/CD that a node "waits for a random time and then tries again" describes the behavior of Ethernet (Section 2.8 of Week 7). In CAN, a node that loses arbitration does not wait for a random time; it rejoins arbitration as soon as the winner's frame ends and the bus becomes idle again [10]. Unlike in Ethernet, a collision in CAN does not destroy the winning frame, so there is no need to back off randomly.

**The AMP part.** Priority is determined by the identifier, and the dominant bit wins in the arbitration phase. Dominant (0) is a state that a transceiver actively drives and recessive (1) is a state that nobody drives, so if even one node sends dominant the bus becomes dominant (wired-AND). In terms of the controller's logic signal, the recessive bus state corresponds to a high signal and the dominant bus state to a low signal.

**Example.** Three nodes send SOF at the same time and start arbitration.

```text
bit      SOF  10  9   8   7   6   5   4   3   2   1   0  RTR
Node 1    0   1   1   0   0   1   0   1   1   1   .   .   .    -> lost at ID2, listen only
Node 2    0   1   1   0   0   1   1   .   .   .   .   .   .    -> lost at ID5, listen only
Node 3    0   1   1   0   0   1   0   1   1   0   0   1   0    -> wins (ID 0x659)
Bus       D   R   R   D   D   R   D   R   R   D   D   R   D
```

*Figure 26. Bit-wise arbitration among three nodes (D is dominant, R is recessive)*

1. **ID10-ID6:** All three nodes send the same values (1, 1, 0, 0, 1), so the bus shows those values unchanged and nobody loses.
2. **ID5:** Nodes 1 and 3 send 0 and node 2 sends 1. The bus becomes D, and node 2, which sent 1 but read D, loses arbitration and from then on only listens (listen only).
3. **ID2:** At ID4 and ID3 nodes 1 and 3 both send 1, so nothing is decided, and at ID2 node 1 sends 1 and node 3 sends 0, so node 1 loses. Only node 3 remains and sends the remaining bits; its identifier is binary 110 0101 1001, that is, hexadecimal 659.

The bit sequence that appeared on the bus is identical to node 3's bit sequence from beginning to end, so node 3's frame was not damaged. Among the three identifiers, node 3's value is the smallest (the leading bits are equal and it has 0 at the first position where they differ), so it has the highest priority.

### 3.15 Types of Message Frames

| Frame | Purpose |
|:-----|:-----|
| Data frame | The ordinary CAN communication frame following the ISO 11898-1 standard. |
| Remote frame | Requests the data for the transmitted identifier. Rarely used in vehicles. |
| Error frame | Signals an error detected during communication and aborts that transmission (Section 3.16). |
| Overload frame | Used to delay the start of the next message when a CAN controller has not yet finished processing the previous message. It does not affect the error counter values. |

*Table 19. Types of CAN message frames*

An overload frame has the same shape as an error frame, consisting of an overload flag of 6 dominant bits and an overload delimiter of 8 recessive bits. It is also sent when a dominant bit is detected during the intermission, and up to two can be sent in a row to delay the next frame [10].

### 3.16 The Error Frame

**Principle of error handling.** CAN guarantees **network-wide data consistency**, meaning that all nodes either receive the same frame or all discard it. So when any node detects an error, it shares that fact with all CAN nodes.

- When an error occurs, the detecting node sends an error frame immediately.
- A CRC error, however, is signaled with an error frame only after the ACK delimiter, that is, at the position of the first bit of the EOF. A receiver can know of the error only after receiving the whole CRC sequence, and the ACK slot and ACK delimiter that follow belong to the acknowledgment by the other nodes, so the error is signaled after leaving that part intact.

**Format of the error frame.** An error frame consists of an error flag and an error delimiter (8 recessive bits), followed by an interframe space (IFS) of at least 3 bits.

```text
         error detected
                v
┌───────────────┬────────────┬──────────────┬─────────────┬───────────┬─────────────────┐
│   data frame  │ error flag │  error flag  │    error    │    IFS    │    data frame   │
│ (interrupted) │ (primary)  │ (secondary)  │  delimiter  │           │ (retransmitted) │
│               │ 6 dominant │ 0-6 dominant │ 8 recessive │ >= 3 bits │                 │
└───────────────┴────────────┴──────────────┴─────────────┴───────────┴─────────────────┘
                |<-- 6-12 dominant bits --->|
                |<------------- error frame ------------->|
```

*Figure 27. Composition of the error frame and retransmission*

| Part | Description |
|:-----|:-----|
| Active error flag | Six dominant bits, sent by a node in the error active state. Six equal values deliberately violate the bit stuffing rule (an intentional stuff error), so every other node also detects the error. |
| Passive error flag | Six recessive bits, sent by a node in the error passive state. Being recessive, it cannot disturb the communication of other nodes. |
| Superposition | Other nodes that detect the stuff error caused by the primary flag of the first detecting node send their own error flags (secondary flags), so the flags overlap and the dominant period becomes 6-12 bits. |

*Table 20. Composition of the error frame*

As Figure 27 shows, when an error is detected while a data frame is being sent, the error frame cuts off that transmission, and after the IFS the original sender retransmits the interrupted data frame.

### 3.17 Types of Errors and Fault Confinement

| Level | Error type | Condition | Detected by |
|:-----|:-----|:-----|:-----|
| Bit | Bit error | The transmitted bit differs from the bit received on the bus (except in the arbitration field and the ACK slot). | Transmitting node |
| Bit | Stuff error | The same state is detected for the sixth consecutive time. | Receiving node |
| Message | Form error | A bit fixed at 1, namely the CRC delimiter, ACK delimiter, or EOF, is 0. | Receiving node |
| Message | CRC error | The transmitted CRC does not match the CRC calculated by the receiving node. | Receiving node |
| Message | ACK error | The ACK slot remains 1 (recessive), as when no receiving device is connected or the communication line is broken. | Transmitting node |

*Table 21. Types of CAN errors and the nodes that detect them*

**Fault confinement.** So that a node that keeps causing errors does not paralyze the whole bus, each node keeps a transmit error counter (TEC) and a receive error counter (REC) and moves among the error active, error passive, and bus off states according to their values (Figure 14 and Table 9 of Week 3). The main rules for changing the counters are as follows [10].

| Event | Change in counter |
|:-----|:-----|
| A receiver detects an error | REC + 1 |
| A transmitter sends an error flag | TEC + 8 |
| Successful transmission (ACK received and no error until the end of EOF) | TEC - 1 (if greater than 0) |

*Table 22. Main rules for changing the CAN error counters*

**A worked example.** Assume that a faulty transmitter suffers an error on every frame it sends and never succeeds. Each failure adds 8 to the TEC, so after $128 / 8 = 16$ failures TEC = 128 > 127 and the node becomes error passive. If it keeps failing, at the $`256 / 8 = 32`$nd failure TEC = 256 > 255, the node becomes bus off, and it is logically disconnected from the bus. Each successful transmission, on the other hand, reduces the TEC by only 1, so occasional errors are quickly recovered from, whereas repeated errors accumulate rapidly.

### 3.18 Bit Timing

A CAN controller analyzes one bit of a message by dividing it into four parts according to time segments [11].

- Segments that compensate for synchronization (sync) and delay in the message: Sync_Seg and Prop_Seg
- The point at which the value of the bit is read: the sample point

> **Definition:** The **time quantum (tq)** is the smallest time unit of bit timing, produced by dividing the controller's oscillator clock with a baud rate prescaler (BRP). One bit consists of an integer number of time quanta.

```text
|<----------------- nominal bit time = 16 tq = 2 us at 500 kbit/s ----------------->|
┌─────┬──────────────────────────────┬───────────────────────────────────┬──────────┐
│ Sync│           Prop_Seg           │             Phase_Seg1            │Phase_Seg2│
│ 1 tq│             6 tq             │                7 tq               │   2 tq   │
└─────┴──────────────────────────────┴───────────────────────────────────┴──────────┘
                                                                         ^
                                                             sample point (14/16 = 87.5%)
```

*Figure 28. The four segments of the CAN bit time and the sample point*

| Segment | Range | Role |
|:-----|:-----|:-----|
| BRP | 1-32 | Divides the oscillator clock to define the length of the time quantum. |
| Sync_Seg | 1 tq | Fixed in length; the clocks of the nodes are aligned so that bus edges fall in this segment. |
| Prop_Seg | 1-8 tq | Compensates for physical delay times (the round-trip propagation delay of the bus and the delays of the transceivers and controllers). |
| Phase_Seg1 | 1-8 tq | May be lengthened temporarily by resynchronization. |
| Phase_Seg2 | 1-8 tq | May be shortened temporarily by resynchronization. |
| SJW (synchronization jump width) | 1-4 tq | The maximum amount by which one resynchronization can lengthen or shorten. It may not be longer than either phase buffer segment. |

*Table 23. Parameters of the CAN bit time*

The sample point is the boundary between Phase_Seg1 and Phase_Seg2. The ranges in Table 23 are the minimum programmable ranges required by the CAN protocol.

**A worked example.** A CAN controller with a 16 MHz clock is to communicate at 500 kbit/s.

1. With BRP = 2, the time quantum is $`t_q = 2 / 16\ \text{MHz} = 125`$ ns.
2. The bit time at 500 kbit/s is $`1 / 500000 = 2\ \mu`$s, so one bit is $`2\ \mu\text{s} / 125\ \text{ns} = 16`$ tq.
3. Dividing it into Sync_Seg = 1 tq, Prop_Seg = 6 tq, Phase_Seg1 = 7 tq, and Phase_Seg2 = 2 tq gives $1 + 6 + 7 + 2 = 16$ tq.
4. The sample point lies $`(1 + 6 + 7) / 16 = 87.5\%`$ into the bit, that is, at 1.75 µs.
5. SJW must not exceed the smaller of 4 tq and Phase_Seg2 = 2 tq, so it is at most 2 tq.

Prop_Seg = 6 tq = 750 ns must cover the round-trip delay. On a 40 m bus where a signal takes about 5 ns per meter, the round-trip delay of the bus is $2 \times 40 \times 5 = 400$ ns; assuming a round-trip delay of about 300 ns in the transceivers and controllers, the total is about 700 ns, which fits within 750 ns.

### 3.19 Low-Power Mode and Wake-Up

If ECUs kept drawing power while the engine is off, the battery would drain, so a CAN transceiver enters a **low-power mode** and waits. There are three ways in which a transceiver in low-power mode wakes up again.

- **Basic wake-up:** a simple method that wakes up when a dominant signal longer than a set time is detected on the bus.
- **Wake-up pattern wake-up:** the transceiver monitors the bus lines during low-power mode and wakes up when it detects a pattern of a defined shape, the **WUP (wake-up pattern)**.
- **Selective wake-up:** wakes up only when a frame with defined contents, the **WUF (wake-up frame)**, is received. Only the needed nodes can be woken without waking the other nodes on the same bus, saving power through partial networking.

> **Definition:** The **CAN activity filter time** is the time for which the dominant and recessive levels of CAN_H and CAN_L must persist to be counted when monitoring activity on the CAN bus. Shorter pulses are regarded as noise and ignored.

![Figure 29. Detection of a wake-up pattern](../../images/Week09_p109.png)

*Figure 29. Detection of a wake-up pattern*

Figure 29 shows the waveform of the differential voltage $`V_{Diff} = V_{CAN\_H} - V_{CAN\_L}`$ and the RxD output of the transceiver. All pulses shorter than the filter time $t_{Filter}$ ($`t < t_{Filter}`$) are ignored. A **pattern of a dominant period longer than $t_{Filter}$, then a recessive period longer than $t_{Filter}$, then again a dominant period longer than $t_{Filter}$** is a valid WUP if it is completed within the wake-up timeout $t_{Wake}$. At the moment the last dominant period exceeds $t_{Filter}$, the wake-up is detected and RxD changes to the low level to inform the microcontroller [12]. ISO 11898-2:2016 specifies the filter time as either a long one (0.5-5.0 µs) or a short one (0.15-1.8 µs) and the wake-up timeout as 0.8-10 ms [13]. A short filter time raises the risk of unwanted wake-ups caused by noise, and a long one limits the messages usable for wake-up at high bit rates, so the range is a compromise between the two requirements.

**A worked example.** At 500 kbps one bit is 2 µs (1 µs at 1 Mbps). To pass the wake-up filter safely even with the longest filter time (5.0 µs), a message must contain at least 3 consecutive bits of the same level ($`3 \times 2 = 6\ \mu\text{s} > 5.0\ \mu`$s). Two bits ($`4\ \mu`$s) may not be enough.

### 3.20 Emergence of CAN FD

> **Definition:** **CAN FD (CAN with Flexible Data rate)** is a protocol that keeps the arbitration method of classical CAN but raises the bit rate only in the data phase and enlarges the data field to up to 64 bytes [14].

As vehicle data volumes grew with ADAS, software updates, and other applications, the limits of CAN at 1 Mbps and 8 bytes became apparent, and Bosch released CAN FD in 2012 to overcome them (Section 3.3).

- **Flexible bit rate switching:** The bit rate can be changed in the middle of sending one message, improving network efficiency. The arbitration phase, in which several nodes compete, uses the original rate, and the data phase, in which only one node sends, uses the higher rate.
- **Standards:** The protocol is defined in ISO 11898-1 and the high-speed physical layer in ISO 11898-2 [15], [13].

The compatibility of the two protocols is as follows.

- **CAN protocol:** Classical CAN controllers cannot be used in CAN FD networks, because they interpret the bits after FDF in the classical format, detect stuff, CRC, or form errors in a CAN FD frame, and send error frames that disrupt communication.
- **CAN FD protocol:** CAN FD controllers can also send and receive classical CAN frames, so with a slight change of settings they can be used in CAN networks.

### 3.21 CAN Compared with CAN FD

| Item | CAN | CAN FD |
|:-----|:-----|:-----|
| Introduced | 1980s | 2012 |
| Data rate | Up to 1 Mbps | Up to 8 Mbps (data phase) |
| Data payload | Up to 8 bytes | Up to 64 bytes |
| Bit rate change | Fixed bit rate | Bit rate can change during data transmission |
| Error detection | 15-bit CRC | Strengthened 17-bit or 21-bit CRC |

*Table 24. Comparison of CAN and CAN FD*

### 3.22 CAN FD Frame Format

![Figure 30. The CAN FD data frame compared with the CAN data frame](../../images/Week09_p114.png)

*Figure 30. The CAN FD data frame compared with the CAN data frame*

The upper part of Figure 30 is the CAN FD data frame and the lower part the classical CAN data frame. The arbitration field is almost the same, bits such as FDF, BRS, and ESI have been added to the control field, and a stuff count precedes the CRC field. RRS takes the place of the RTR of classical CAN, and FDF takes the place of r0. The fields are as follows (for the standard identifier format).

| No. | Field | Bits | Meaning |
|:-----|:-----|:-----|:-----|
| 1 | Identifier | 11 or 29 | 11 bits in a standard frame and 29 bits in an extended frame. |
| 2 | RRS (remote request substitution) | 1 | The position of RTR in classical CAN. CAN FD has no remote frames, so it is always sent dominant, and receivers do not care about its value. |
| 3 | IDE (identifier extension) | 1 | Dominant (0) means an 11-bit identifier and recessive (1) a 29-bit identifier. |
| 4 | FDF (FD format) | 1 | The bit that was r (r0) in the classical CAN frame; it distinguishes CAN from CAN FD. Dominant (0) means a CAN frame and recessive (1) a CAN FD frame. |
| | res | 1 | A reserved bit, sent dominant. |
| 5 | BRS (bit rate switch) | 1 | Dominant (0) keeps the original rate (for example, 1 Mbps) in the data phase too; recessive (1) switches to the higher data rate from the sample point of this bit until the CRC delimiter. |
| 6 | ESI (error state indicator) | 1 | Indicates the error state of the transmitting node. Dominant (0) means error active and recessive (1) error passive. |
| 7 | DLC (data length code) | 4 | The code for the length of the data field. The maximum value 15 means 64 bytes. |
| | Data field | 0-512 | 0-64 bytes. |
| 9 | Stuff count | 4 | The number of stuff bits inserted in the preceding part modulo 8 (3 bits in Gray code) plus 1 parity bit. A redundant check area separate from the CRC. |
| | CRC sequence | 17 or 21 | CRC-17 is used when the data is 16 bytes or less, and CRC-21 when it is 20 bytes or more. |

*Table 25. Fields of the CAN FD data frame*

The DLC of CAN FD denotes the data length as follows. Values 0-8 are the same as in classical CAN, and 9-15 denote longer lengths [15].

| DLC | 0-8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|:-----|:-----|:-----|:-----|:-----|:-----|:-----|:-----|:-----|
| Data bytes | 0-8 | 12 | 16 | 20 | 24 | 32 | 48 | 64 |

*Table 26. DLC and data length in CAN FD*

The longer the data, the greater the chance of missing an error, so longer data uses a longer CRC. In addition, in classical CAN a corrupted stuff bit could make the receiver misalign the bit positions so that the CRC missed the error; CAN FD remedies this weakness by including the stuff bits in the CRC calculation and sending their number separately as the stuff count [15].

**A worked example.** Let us compare the time needed to send 64 bytes. Take the arbitration rate as 500 kbit/s and the CAN FD data rate as 2 Mbit/s, and compute an approximation that leaves out stuff bits and the interframe space.

1. **Classical CAN:** An 8-byte standard frame is 108 bits (Week 3), so 64 bytes need 8 frames, $8 \times 108 = 864$ bits. $`864 / 500000 = 1728\ \mu`$s.
2. **CAN FD, the part sent at the arbitration rate:** the 17 bits of SOF, the 11-bit identifier, RRS, IDE, FDF, res, and BRS, plus the 9 bits of the ACK slot, ACK delimiter, and 7-bit EOF, 26 bits in all. $`26 / 500000 = 52\ \mu`$s.
3. **CAN FD, the part sent at the data rate:** the 1-bit ESI, 4-bit DLC, 512 bits of data, 4-bit stuff count, 21-bit CRC, and 1-bit CRC delimiter, 543 bits in all. $`543 / 2000000 = 271.5\ \mu`$s.
4. The transmission time of one CAN FD frame is $`52 + 271.5 = 323.5\ \mu`$s, about one fifth of that of classical CAN.

Besides sending the same data about 5 times faster, CAN FD has the advantage that all 64 bytes are delivered together consistently because they fit in one frame.

> **Supplement:** **CAN XL.** CAN XL is the third generation of the CAN data link layer and is standardized in ISO 11898-1:2024 [16]. The data field can be set from 1 to 2048 bytes in one-byte steps, and with the PWM coding of CAN SIC XL transceivers the data phase can reach bit rates of 20 Mbit/s and higher. It supports all three frame types, Classical CAN (CAN CC), CAN FD, and CAN XL, and like CAN FD it uses two bit-timing configurations, but it differs in splitting the identifier into an 11-bit priority ID and a 32-bit acceptance field. It targets vehicle backbone and sub-backbone networks and easy integration with TCP/IP systems [16].

---

<br>

## Concept Applications

| Situation | Concept to Apply and Why |
|:-----|:-----|
| The mirror, window motor, and lock inside a door are to be connected cheaply. | **LIN.** With a single wire, slaves without crystals, and a UART basis, its cost per node is the lowest, and 20 kbps is sufficient. |
| In an X-by-wire system with electronic steering and braking, messages must arrive at exact times. | **The static segment of FlexRay.** Time-triggered TDMA guarantees delay and jitter, and the two channels allow redundancy. |
| Video from four surround-view cameras must be sent to an ADAS controller. | **Automotive Ethernet (100BASE-T1, 1000BASE-T1).** CAN and FlexRay lack the bandwidth, and high-speed transmission is possible over a single pair. |
| 1 GB of software must be updated quickly at a workshop. | **Ethernet-based diagnostics (central gateway).** It takes about 11 hours over 500 kbps HS-CAN but about 80 seconds over 100 Mbps Ethernet. |
| A faulty ECU causes an error in every frame it sends. | **Fault confinement.** The TEC grows by 8 per failure, so after 16 failures the node becomes error passive and after 32 failures bus off, disconnecting it from the bus. |
| CAN message data exceeds 8 bytes and is being split across several frames. | **CAN FD.** It carries up to 64 bytes in one frame and sends the data phase at a higher rate. |

*Table 27. Concepts to apply in each situation*

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| In LIN, the master is not involved when slaves communicate directly with each other. | **F.** The master sends the header of every frame, so the master's schedule decides the timing of communication between slaves too. |
| In the dynamic segment of FlexRay, a smaller frame ID gets an earlier chance to send. | **T.** The slot counter passes the IDs in increasing order. |
| The RTR bit of a CAN data frame is recessive (1). | **F.** The RTR of a data frame is dominant (0); the RTR of a remote frame is recessive (1). |
| In CAN, a node that loses arbitration waits a random backoff time, as in Ethernet. | **F.** It rejoins arbitration as soon as the bus becomes idle again. |
| A CAN FD controller can also send and receive classical CAN frames. | **T.** CAN FD controllers can therefore be used in classical CAN networks as well. Conversely, classical CAN controllers cannot be used in CAN FD networks. |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| IVNs by domain | Body uses LIN and CAN, powertrain and chassis use TTP/C and FlexRay, multimedia uses MOST, and safety uses TTEthernet; the higher the speed, the higher the cost. |
| Event-triggered and time-triggered | Event-triggered communication (CAN) is flexible but cannot guarantee delay, whereas time-triggered communication (the LIN schedule, the static segment of FlexRay) guarantees delivery times. |
| Bus load of CAN | Actual rates are 250-500 kbps, and because jitter grows and control performance degrades as load rises, a load of 50% or less is recommended. |
| LIN | A single-wire bus with a single master and multiple slaves at up to 20 kbps, whose frame consists of the master's header (break, synch 55, protected identifier) and a slave's response (data, checksum). |
| Calculations for LIN | Parity is $P_0 = ID_0 \oplus ID_1 \oplus ID_2 \oplus ID_4$ and $P_1 = \overline{ID_1 \oplus ID_3 \oplus ID_4 \oplus ID_5}$, the checksum is the inverted 8-bit sum with carry wrap-around, and the maximum frame time is 140% of nominal. |
| FlexRay | It uses two channels of 10 Mbit/s each, its communication cycle consists of the static segment (TDMA), dynamic segment (minislots), symbol window, and NIT, and its frame has a 5-byte header, a payload of up to 254 bytes, and a 24-bit CRC trailer. |
| Automotive Ethernet | It arose from the bandwidth demands of diagnostics and software updates, sends full-duplex 100 Mbps (100BASE-T1) or 1 Gbps (1000BASE-T1) over a single twisted pair, and supports real-time behavior with AVB and TSN. |
| CAN physical layer | NRZ coding, dominant 0 and recessive 1; high-speed CAN has a differential voltage of about 2 V and 0 V, low-speed CAN is fault tolerant, and the product of rate and bus length is roughly constant. |
| CAN frames | A data frame consists of SOF, identifier, RTR, IDE, r0, DLC, data, CRC, ACK, and EOF, and 11 consecutive recessive bits signify bus idle. |
| Arbitration | With CSMA/CD+AMP, dominant wins at each bit of the identifier, and losing nodes only listen and rejoin when the bus becomes free. |
| Error handling | When a bit, stuff, form, CRC, or ACK error is detected, it is signaled with an error frame (6-bit flag, 8-bit delimiter) and the frame is retransmitted, while TEC and REC move the node among error active, error passive, and bus off. |
| Bit timing | One bit is divided into Sync_Seg, Prop_Seg, Phase_Seg1, and Phase_Seg2, and the value is read at the boundary between Phase_Seg1 and Phase_Seg2. |
| Wake-up | A transceiver in low-power mode wakes up on a WUP of dominant, recessive, and dominant periods longer than the filter time, or on a WUF for selective wake-up. |
| CAN FD | The arbitration phase uses the original rate and the data phase up to 8 Mbps, the data field holds up to 64 bytes, and FDF, BRS, ESI, the stuff count, and CRC-17 and CRC-21 are added. |

---

<br>

## Self-Check Questions

1. **Bandwidth occupancy:** If the bandwidth required by X-by-wire systems and sensors totals 906 kbit/s, find the occupancy when it is handled by CAN and by FlexRay, and explain why CAN is unsuitable.

   <details>
   <summary>Answer</summary>

   CAN: $`906 / 1000 = 90.6\%`$; FlexRay (10 Mbit/s per channel): $`906 / 10000 \approx 9\%`$. For CAN it is recommended to keep the load at or below about 50% in view of jitter and the delay of low-priority messages, so with a load above 90% the delay of safety-related messages cannot be guaranteed.

   </details>

2. **LIN protected identifier:** Find the parity bits $P_0$ and $P_1$ and the protected identifier of identifier hexadecimal 23 (binary 100011).

   <details>
   <summary>Answer</summary>

   $ID_0 = 1, ID_1 = 1, ID_2 = 0, ID_3 = 0, ID_4 = 0, ID_5 = 1$. $P_0 = 1 \oplus 1 \oplus 0 \oplus 0 = 0$, and $ID_1 \oplus ID_3 \oplus ID_4 \oplus ID_5 = 1 \oplus 0 \oplus 0 \oplus 1 = 0$, so $P_1 = \overline{0} = 1$. Written from bit 7 this is 1010 0011, so the protected identifier is hexadecimal A3.

   </details>

3. **LIN frame time:** For LIN at 19.2 kbit/s, find the nominal frame time of an 8-byte data frame and the minimum time that must be allotted to that frame in the schedule table.

   <details>
   <summary>Answer</summary>

   The nominal number of bits is the 34-bit header plus the $10 \times (8 + 1) = 90$-bit response, 124 bits. The bit time is $`1 / 19200 \approx 52.1\ \mu`$s, so the nominal frame time is about 6.46 ms. The maximum frame time is 140% of nominal, $1.4 \times 124 = 173.6$ bits, about 9.04 ms, so the frame slot must be at least about 9.04 ms.

   </details>

4. **FlexRay dynamic segment:** In the dynamic segment of FlexRay, how much time does a node with no data to send use? Explain why this scheme suits event-triggered messages.

   <details>
   <summary>Answer</summary>

   A node with nothing to send lets only one minislot pass and the slot counter increases by 1. Only nodes with something to send occupy as many minislots as they need, so bandwidth is not wasted even for event-triggered traffic in which messages occur only occasionally. In addition, the slot counter passes the IDs in increasing order, so priority is determined naturally.

   </details>

5. **Automotive Ethernet physical layer:** When 100BASE-T1 sends 100 Mbit/s at 66.6 MBaud, find the number of bits carried by one symbol, and explain why the symbol rate was made lower than that of 100BASE-TX.

   <details>
   <summary>Answer</summary>

   $100 / 66.67 = 1.5$ bits. PAM-3 can carry at most $\log_2 3 \approx 1.58$ bits per symbol, so this is feasible. A lower symbol rate narrows the frequency band of the signal and reduces electromagnetic radiation, making it easier to meet the strict EMC requirements of vehicles even with an unshielded single pair.

   </details>

6. **CAN arbitration:** Three nodes with identifiers 0x6A0, 0x69F, and 0x6A1 start transmitting standard data frames at the same time. Which node wins, and at which bit do the losing nodes lose?

   <details>
   <summary>Answer</summary>

   In binary, 0x6A0 = 110 1010 0000, 0x69F = 110 1001 1111, and 0x6A1 = 110 1010 0001. ID10-ID6 are 11010 in all three values. At ID5, 0x69F has 0 and the other two have 1, so the bus becomes dominant and 0x6A0 and 0x6A1 lose. The remaining 0x69F wins, consistent with the rule that the smallest identifier wins.

   </details>

7. **Error frame:** Explain why the active error flag is 6 dominant bits and why the dominant period on the bus becomes 6-12 bits.

   <details>
   <summary>Answer</summary>

   Six equal values violate the bit stuffing rule, so other nodes that did not detect the error also detect a stuff error, and all nodes discard that frame. This guarantees network-wide data consistency. The other nodes detect the error at the sixth bit of the primary flag at the latest and send their own flags (secondary flags), so overlapping with the primary flag, the dominant period becomes at least 6 and at most 12 bits.

   </details>

8. **Fault confinement:** A node whose TEC is 0 suffers an error on every transmission and never succeeds. At which failure does it become error passive, and at which failure does it become bus off?

   <details>
   <summary>Answer</summary>

   Each failure adds 8 to the TEC. At the 16th failure TEC = 128 > 127 and the node becomes error passive, and at the 32nd failure TEC = 256 > 255 and it becomes bus off.

   </details>

9. **Bit timing:** A CAN controller with an 8 MHz clock is to produce 250 kbit/s. With BRP = 2, find the number of time quanta per bit, and give an example of a segment allocation with the sample point at 87.5%.

   <details>
   <summary>Answer</summary>

   $`t_q = 2 / 8\ \text{MHz} = 250`$ ns and the bit time is $`1 / 250000 = 4\ \mu`$s, so one bit is 16 tq. For example, dividing it into Sync_Seg 1, Prop_Seg 6, Phase_Seg1 7, and Phase_Seg2 2 puts the sample point at $`(1 + 6 + 7) / 16 = 87.5\%`$. SJW is then at most 2 tq.

   </details>

10. **CAN FD:** If the DLC of a CAN FD frame is 13, how many bytes of data are there, and which CRC is used? What changes when BRS is recessive?

    <details>
    <summary>Answer</summary>

    DLC 13 means 32 bytes. The data exceeds 16 bytes, so CRC-21 is used. When BRS is recessive, the data phase from the sample point of BRS to the CRC delimiter is sent at a data rate higher than that of the arbitration phase.

    </details>

11. **Wake-up:** On 250 kbps CAN, how many consecutive bits of the same level are needed at minimum to pass the wake-up filter even with the longest filter time (5.0 µs)?

    <details>
    <summary>Answer</summary>

    At 250 kbps one bit is $`1 / 250000 = 4\ \mu`$s. One bit (4 µs) is shorter than 5.0 µs and therefore not enough, while two consecutive bits give $`2 \times 4 = 8\ \mu\text{s} > 5.0\ \mu`$s and pass. At least two consecutive bits of the same level are therefore needed.

    </details>

---

<br>

## References

1. R. N. Charette, "This Car Runs on Code," *IEEE Spectrum*, vol. 46, no. 2, Feb. 2009. https://spectrum.ieee.org/this-car-runs-on-code
2. FlexRay Consortium, *FlexRay Communications System Protocol Specification, Version 3.0.1*, 2010.
3. SAE International, *AS6802: Time-Triggered Ethernet*, 2011.
4. LIN Consortium, *LIN Specification Package, Revision 2.2A*, 2010.
5. IEEE Std 802.3bw-2015, *IEEE Standard for Ethernet Amendment 1: Physical Layer Specifications and Management Parameters for 100 Mb/s Operation over a Single Balanced Twisted Pair Cable (100BASE-T1)*, IEEE, 2016. https://standards.ieee.org/ieee/802.3bw/5969/
6. OPEN Alliance, "OPEN Alliance: One-Pair Ether-Net." https://www.opensig.org/
7. IEEE Std 802.3bp-2016, *IEEE Standard for Ethernet Amendment 4: Physical Layer Specifications and Management Parameters for 1 Gb/s Operation over a Single Twisted-Pair Copper Cable*, IEEE, 2016.
8. IEEE 802.3 Working Group, "IEEE P802.3cg 10 Mb/s Single Pair Ethernet Task Force." https://www.ieee802.org/3/cg/
9. UNH InterOperability Laboratory, "10BASE-T1S/L Connects sensors in cars and buildings." https://www.iol.unh.edu/news/2024/06/27/10base-t1s-l-connects-sensors-cars-and-buildings
10. Robert Bosch GmbH, *CAN Specification, Version 2.0*, Stuttgart, Germany, 1991.
11. F. Hartwich and A. Bassemir, "The Configuration of the CAN Bit Timing," in *Proc. 6th International CAN Conference (iCC)*, Turin, Italy, 1999.
12. Infineon Technologies AG, *TLE9251V High Speed CAN Transceiver, Data Sheet*, Munich, Germany.
13. ISO 11898-2:2016, *Road vehicles - Controller area network (CAN) - Part 2: High-speed medium access unit*, International Organization for Standardization, 2016.
14. Robert Bosch GmbH, *CAN with Flexible Data-Rate Specification, Version 1.0*, Gerlingen, Germany, 2012.
15. ISO 11898-1:2015, *Road vehicles - Controller area network (CAN) - Part 1: Data link layer and physical signalling*, International Organization for Standardization, 2015.
16. CAN in Automation (CiA), "CAN XL." https://www.can-cia.org/can-knowledge/can-xl
