# Chapter 15 — SOME/IP and Vehicle Diagnostic Communication

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-29

> **Learning Objectives:**
> 1. Explain the difference between signal-based communication on CAN and service-oriented communication over Ethernet in connection with the E/E architecture of the SDV
> 2. Interpret each field of the SOME/IP header and distinguish the messages exchanged by methods, events, and fields
> 3. Trace how SOME/IP-SD finds service instances and subscribes to eventgroups
> 4. Interpret UDS requests, positive responses, and negative responses byte by byte, and explain the roles of diagnostic sessions and security access
> 5. Calculate how ISO-TP splits a long diagnostic message into CAN frames and controls the flow
> 6. Explain how DoIP carries UDS messages over an IP network and compare it with ISO-TP

---

## Table of Contents

- [1. Why Service-Oriented Communication Is Needed](#1-why-service-oriented-communication-is-needed)
  - [1.1 Signal-Based Communication](#11-signal-based-communication)
  - [1.2 Service-Oriented Communication and SOME/IP](#12-service-oriented-communication-and-someip)
  - [1.3 The Protocol Stacks of Service and Diagnostic Communication](#13-the-protocol-stacks-of-service-and-diagnostic-communication)
- [2. SOME/IP](#2-someip)
  - [2.1 Services, Methods, Events, and Fields](#21-services-methods-events-and-fields)
  - [2.2 Header Format](#22-header-format)
  - [2.3 Message Types and Return Codes](#23-message-types-and-return-codes)
  - [2.4 Choosing Between UDP and TCP](#24-choosing-between-udp-and-tcp)
  - [2.5 Serialization](#25-serialization)
  - [2.6 Building and Parsing a Header](#26-building-and-parsing-a-header)
  - [2.7 SOME/IP-TP: Segmenting Large Messages](#27-someip-tp-segmenting-large-messages)
- [3. SOME/IP Service Discovery](#3-someip-service-discovery)
  - [3.1 Structure of an SD Message](#31-structure-of-an-sd-message)
  - [3.2 Entries and Options](#32-entries-and-options)
  - [3.3 The Flow of Offer, Find, and Subscribe](#33-the-flow-of-offer-find-and-subscribe)
  - [3.4 Startup Phases and TTL](#34-startup-phases-and-ttl)
- [4. UDS: Diagnostic Services](#4-uds-diagnostic-services)
  - [4.1 Format of Requests and Responses](#41-format-of-requests-and-responses)
  - [4.2 Main Services](#42-main-services)
  - [4.3 Negative Response Codes](#43-negative-response-codes)
  - [4.4 Diagnostic Sessions and Security Access](#44-diagnostic-sessions-and-security-access)
  - [4.5 Trouble Codes and Reprogramming](#45-trouble-codes-and-reprogramming)
- [5. ISO-TP: Diagnostic Transport over CAN](#5-iso-tp-diagnostic-transport-over-can)
  - [5.1 Why Segmentation Is Needed](#51-why-segmentation-is-needed)
  - [5.2 The Four Frame Types](#52-the-four-frame-types)
  - [5.3 Flow Control: BS and STmin](#53-flow-control-bs-and-stmin)
  - [5.4 An Example of Segmentation and Flow Control](#54-an-example-of-segmentation-and-flow-control)
  - [5.5 Relation to OBD-II Communication](#55-relation-to-obd-ii-communication)
- [6. DoIP: Diagnostics over IP](#6-doip-diagnostics-over-ip)
  - [6.1 Why DoIP Is Needed](#61-why-doip-is-needed)
  - [6.2 Generic Header and Payload Types](#62-generic-header-and-payload-types)
  - [6.3 Vehicle Identification and Routing Activation](#63-vehicle-identification-and-routing-activation)
  - [6.4 Diagnostic Messages](#64-diagnostic-messages)
  - [6.5 Relation to Software Updates](#65-relation-to-software-updates)
- [Concept Application](#concept-application)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Why Service-Oriented Communication Is Needed

### 1.1 Signal-Based Communication

As seen in Section 1.7 of Week 3, CAN is broadcast communication. When a producer node sends a frame with a given identifier onto the bus, every node receives that frame, and each node uses its acceptance filter to keep only the frames it needs. As seen in Sections 2.8 and 2.9 of Week 10, one message carries several signals such as vehicle speed and acceleration at fixed bit positions, and which signal goes into which bits of which message is fixed in advance at design time by the CAN database (DBC file).

> **Definition:** **Signal-based communication** is a communication method in which a sending node puts fixed signals into fixed messages and sends them periodically or when a value changes, and receivers pick out what they need.

This method works well in vehicles whose communication relationships are fixed at the design stage. However, as vehicles move toward the SDV of Section 1.9 of Week 2, that is, vehicles in which a few high-performance central computers handle most functions in software and functions change through OTA even after release, the following problems appear.

- **Communication relationships are fixed:** Who sends what and when is decided at design time, so adding a new function after release may require changing even the layout of messages.
- **Data is sent even when no one receives it:** A frame spreads to every node on the bus, so it takes up bandwidth even if no node uses that signal.
- **There is no frame for requests and responses:** A CAN message only announces a value. To express a request that passes arguments and gets a result back, such as "start route guidance to this destination," each application must define its own rules.

### 1.2 Service-Oriented Communication and SOME/IP

> **Definition:** **Service-oriented communication** is a communication method in which the side that provides a function (the server) publishes that function as an interface called a service, and the side that needs it (the client) finds the service at run time and calls it or subscribes to it.

In service-oriented communication, the unit of design is the interface, not the bit layout of data. A client does not need to know in advance which ECU hosts the server; it finds the service and connects at run time. Events are delivered only to subscribed clients, so data that no one uses does not go out on the network. The automotive Ethernet of Section 2.12 of Week 9 connects each node to a switch 1:1 instead of using a bus and forwards frames by destination address, so it suits this kind of one-to-one or one-to-many communication.

| Aspect | Signal-based communication (CAN) | Service-oriented communication (SOME/IP over Ethernet) |
|:-----|:-----|:-----|
| Unit of design | Messages and the bit layout of signals | Service interfaces (methods, events, fields) |
| Finding the peer | Fixed at design time. | Found at run time by service discovery. |
| Delivery scope | Every node on the bus (broadcast) | The requesting client or the subscribers |
| Requests and responses | No fixed frame. | Expressed as remote procedure calls. |
| Data in one message | 8 bytes in CAN, 64 bytes in CAN FD | Up to 1400 bytes over UDP, larger over TCP |

*Table 1. Comparison of signal-based and service-oriented communication*

The 64 bytes of CAN FD were covered in Section 3.20 of Week 9. **SOME/IP (Scalable service-Oriented MiddlewarE over IP)** is an automotive communication protocol defined by AUTOSAR that supports remote procedure calls, event notifications, and the underlying serialization (wire format) [1]. As reasons for defining SOME/IP instead of using an existing technology, the AUTOSAR specification lists meeting the hard resource constraints of the embedded world, scaling from tiny to large platforms, compatibility with AUTOSAR at least at the wire-format level, and providing the features required by automotive use cases [1].

> **Definition:** **AUTOSAR (AUTomotive Open System ARchitecture)** is a standard automotive software platform defined jointly by vehicle manufacturers and suppliers. It is divided into the Classic Platform (CP) for MCU-based ECUs, the Adaptive Platform (AP) for high-performance computers, and the Foundation (FO), which collects the protocols shared by the two platforms. The AP here only shares its abbreviation with the AP (application processor) of Section 1.9 of Week 2.

> **[Distributed Systems]** A remote procedure call (RPC) is a way of calling a function on another computer as if it were a function in one's own program. The caller serializes the function identifier and the arguments into a message and sends it, and the callee runs the function and returns the result in a response message. Method calls in SOME/IP work this way.

### 1.3 The Protocol Stacks of Service and Diagnostic Communication

The protocols in this chapter fall into two groups. One is SOME/IP and SOME/IP-SD, with which ECUs in the vehicle exchange services, and the other is UDS, with which a diagnostic tester reads the state of ECUs and rewrites their software, together with its transport protocols ISO-TP and DoIP. Figure 1 shows where these sit in the TCP/IP layer structure of Week 5.

```text
  service communication           diagnostic communication
+-----------+-------------+    +-------------------------------+
|  SOME/IP  | SOME/IP-SD  |    |       UDS (ISO 14229-1)       |
+-----------+-------------+    +---------------+---------------+
| UDP / TCP |     UDP     |    |               |     DoIP      |
+-----------+-------------+    |    ISO-TP     | (ISO 13400-2) |
|           IP            |    | (ISO 15765-2) +---------------+
+-------------------------+    |               | TCP/UDP + IP  |
|   Automotive Ethernet   |    +---------------+---------------+
|      (100BASE-T1)       |    |  CAN, CAN FD  |   Ethernet    |
+-------------------------+    +---------------+---------------+
```

*Figure 1. The protocol stacks of service communication and diagnostic communication*

On the right side of Figure 1, the same UDS message is carried by ISO-TP over CAN and by DoIP over Ethernet. Because the format of the diagnostic services stays the same and only the transport below it changes, the advantage of the layered structure seen in Week 5, namely that changing one layer does not affect the layers above, shows clearly.

---

<br>

## 2. SOME/IP

### 2.1 Services, Methods, Events, and Fields

A **service** in SOME/IP is a logical combination of zero or more methods, events, and fields [1]. The ECU that offers a service is called the server of that service, and the ECU that uses the service is called the client.

> **Definition:** A **method** is a remote procedure that runs on the server side when a client requests it. There is the request/response kind, which returns a response, and the fire&forget kind, which has no response message.

> **Definition:** An **event** is data that the server sends to subscribed clients periodically or when its value changes.

> **Definition:** A **field** is a single value held by the server and consists of one or more of a getter that reads the value, a setter that changes the value, and a notifier that announces the value.

> **Definition:** An **eventgroup** is a logical grouping of events and field notifiers within one service so that they can be subscribed to.

A getter receives a request with an empty payload and responds with the current value, and a setter receives a request that carries a new value and responds with the value that was set. Depending on the configuration, a notifier sends the value on change, on a change larger than a given amount (epsilon change), or cyclically. The major difference between a field notifier and an event is that the notifier also sends the current value directly after subscription [1]. A newly subscribed client can therefore learn the current value without waiting for the next change.

For example, a climate control service can consist of a method "set the target temperature to 22.5 degrees," an event "the cabin temperature has changed," and a field "the current blower level." Figure 2 shows the messages these three exchange. The names on the arrows are the message types of Section 2.3.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: REQUEST (method call and arguments)
    S-->>C: RESPONSE (result) or ERROR
    C->>S: REQUEST_NO_RETURN (fire&forget call)
    S-->>C: NOTIFICATION (event, to subscribers)
    C->>S: REQUEST (field getter, empty payload)
    S-->>C: RESPONSE (current value of the field)
```

*Figure 2. SOME/IP messages exchanged by methods, events, and fields*

The same service can exist several times in a vehicle (for example, front-seat climate control and rear-seat climate control). Each is called a **service instance**, and instances are distinguished by an instance ID. However, the SOME/IP header has no instance ID field. So when one ECU offers several instances of the same service, it distinguishes them by using a different port number for each instance [1]. As seen in Section 2.8 of Week 5, a port number is the address that distinguishes applications within one host, so the service ID combined with the IP address, the transport protocol, and the port number determines a single service instance.

### 2.2 Header Format

A SOME/IP message consists of a 16-byte header and a variable-length payload. All header fields are written in network byte order, that is, big endian [1]. Big endian is the same as the Motorola byte order of Section 1.4 of Week 10.

```text
 0               8               16              24            31
+---------------+---------------+---------------+---------------+
|          Service ID           |           Method ID           |
+---------------+---------------+---------------+---------------+
|                            Length                             |
+---------------+---------------+---------------+---------------+
|           Client ID           |          Session ID           |
+---------------+---------------+---------------+---------------+
| Protocol Ver. | Interface Ver.| Message Type  |  Return Code  |
+---------------+---------------+---------------+---------------+
|                    Payload (variable size)                    |
+---------------------------------------------------------------+
```

*Figure 3. Header format of a SOME/IP message*

| Field | Size | Meaning |
|:-----|:-----|:-----|
| Message ID | 32 bits | The Service ID (16 bits) and the Method ID (16 bits). It is common practice and recommended to split the Method ID space: 0x0000-0x7FFF for methods and 0x8000-0x8FFF, whose highest bit is 1, for events and notifications. |
| Length | 32 bits | The number of bytes from the Request ID to the end of the message. It is therefore 8 + the payload length. |
| Request ID | 32 bits | The Client ID (16 bits) and the Session ID (16 bits). A response copies the Request ID of the request unchanged. |
| Protocol Version | 8 bits | The version of the SOME/IP protocol, which is 1. |
| Interface Version | 8 bits | The major version of the service interface. |
| Message Type | 8 bits | The kind of message, such as request, response, or notification (Section 2.3). |
| Return Code | 8 bits | Shows whether the request succeeded and, if it failed, the reason (Section 2.3). |

*Table 2. Fields of the SOME/IP header*

The Session ID is 0x0000 when session handling is not used; when it is used, it starts at 0x0001, increases by one for each request, and returns to 0x0001 after 0xFFFF [1]. A client uses the Session ID of a response to match it with the request it answers and discards a response that does not match a request it sent. Even when several requests to the same service are outstanding, this number pairs them correctly.

> **Caution:** The Length field counts from the Request ID, not over the whole header. The 8 bytes of the Message ID and of the Length field itself are not included, so the Length of a message with a 4-byte payload is 12, not 20.

### 2.3 Message Types and Return Codes

| Value | Name | Meaning |
|:-----|:-----|:-----|
| 0x00 | REQUEST | A request that expects a response |
| 0x01 | REQUEST_NO_RETURN | A fire&forget request with no response |
| 0x02 | NOTIFICATION | A notification that expects no response (event, notifier) |
| 0x80 | RESPONSE | The response to a successful request |
| 0x81 | ERROR | The response to a request that failed |
| 0x20, 0x21, 0x22 | TP_REQUEST, TP_REQUEST_NO_RETURN, TP_NOTIFICATION | Segments produced by the SOME/IP-TP of Section 2.7 |
| 0xA0, 0xA1 | TP_RESPONSE, TP_ERROR | Segments produced by the SOME/IP-TP of Section 2.7 |

*Table 3. SOME/IP message types*

The types that begin with TP are the original type plus 0x20, the TP-Flag bit. For example, a segment of a RESPONSE (0x80) has type 0x80 + 0x20 = 0xA0 [1].

| Value | Name | Meaning |
|:-----|:-----|:-----|
| 0x00 | E_OK | No error occurred. |
| 0x01 | E_NOT_OK | An unspecified error occurred. |
| 0x02 | E_UNKNOWN_SERVICE | The requested Service ID is unknown. |
| 0x03 | E_UNKNOWN_METHOD | The requested Method ID is unknown. |
| 0x04 | E_NOT_READY | The application is not running. |
| 0x05 | E_NOT_REACHABLE | The system running the service is not reachable (internal error). |
| 0x06 | E_TIMEOUT | A timeout occurred (internal error). |
| 0x07 | E_WRONG_PROTOCOL_VERSION | The version of the SOME/IP protocol is not supported. |
| 0x08 | E_WRONG_INTERFACE_VERSION | The interface version does not match. |
| 0x09 | E_MALFORMED_MESSAGE | Deserialization failed, so the payload cannot be interpreted. |
| 0x0A | E_WRONG_MESSAGE_TYPE | An unexpected message type was received. |

*Table 4. Main SOME/IP return codes*

0x0B-0x0F are used for errors of end-to-end protection (E2E), 0x10-0x1F for future generic errors, and 0x20-0x5E for errors defined per service [1]. The return code of REQUEST, REQUEST_NO_RETURN, and NOTIFICATION is always 0x00, and the return code of an ERROR message cannot be 0x00 [1].

### 2.4 Choosing Between UDP and TCP

SOME/IP works over both UDP and TCP. The payload of a SOME/IP message sent over UDP is 0-1400 bytes. The limit of 1400 bytes leaves room for the headers to grow when the stack changes to IPv6 or adds security features in the future [1]. TCP segments data by itself, so it can also carry larger messages.

The AUTOSAR specification explains that many applications in a vehicle must react within very short timeouts, so UDP is often the better fit [1]. For data sent periodically, waiting for the next value is often better than having a lost value sent again. The guideline of the specification is shown in Table 5.

| Condition | Recommendation |
|:-----|:-----|
| Data larger than 1400 bytes is sent, and there are no hard latency requirements in the case of errors. | TCP |
| There are very hard latency requirements (under 100 ms) even in the case of errors. | UDP |
| Data larger than 1400 bytes is sent, and the latency requirements in the case of errors are also hard. | UDP with SOME/IP-TP |

*Table 5. Guideline for choosing the SOME/IP transport protocol*

When TCP is used, turning off Nagle's algorithm (TCP_NODELAY) is recommended to lower latency and reaction time [1]. Over both UDP and TCP, one PDU can carry several SOME/IP messages back to back, and the receiver finds their boundaries with the Length field of each message [1].

> **[Computer Networks]** Nagle's algorithm avoids producing many small TCP segments: while sent data remains unacknowledged, it collects newly produced small data and sends it all at once. It saves bandwidth but can delay small messages, so it is turned off for SOME/IP, which must exchange short requests and responses quickly.

### 2.5 Serialization

> **Definition:** **Serialization** is the process of turning structured data inside a program into a byte sequence that can be sent over a network. The reverse process is called deserialization.

The serialization rules of SOME/IP are as follows [1].

- **Basic types:** There are boolean (8 bits), uint8-uint64, sint8-sint64, and the IEEE 754 float32 and float64.
- **Structs:** The members are concatenated in their defined order. No padding for alignment is inserted after fixed-length data.
- **Dynamic-length arrays:** A length field of 8, 16, or 32 bits comes first, and the length field gives the number of bytes of the array excluding itself.
- **Strings:** They are written in UTF-8 or UTF-16, start with a byte order mark (BOM), and end with a zero.
- **Byte order:** Header fields and length fields are big endian, and the byte order of the parameters inside the payload is defined by configuration.

For example, a struct made of `uint16 speed = 1200` and `uint8 gear = 3`, and a uint8 dynamic array with the elements 1, 2, 3 (with a 32-bit length field), are serialized in big endian as follows.

```text
struct { uint16 speed = 1200; uint8 gear = 3; }
  -> 04 b0 03                  (3 bytes, no padding)
uint8 array {1, 2, 3} with a 32-bit length field
  -> 00 00 00 03 01 02 03      (length 3 = array bytes only)
```

A SOME/IP message does not contain the names or types of its fields. The receiver must know the definition of the service interface in advance to interpret the byte sequence, for the same reason that interpreting the CAN messages of Section 2.9 of Week 10 requires the DBC file. So when an interface is changed in an incompatible way, the Interface Version (major version) in the header is raised so that the receiver can notice it through E_WRONG_INTERFACE_VERSION.

### 2.6 Building and Parsing a Header

The following code builds and parses SOME/IP headers with the Python `struct` module. `>` means big endian, and `H`, `I`, and `B` mean 16-bit, 32-bit, and 8-bit unsigned integers. It builds, in order, a request that calls method 0x0421 of service 0x1234, the header of its response, and a notification of event 0x8001.

```python
import struct

# Service ID, Method ID, Length, Client ID, Session ID,
# Protocol Version, Interface Version, Message Type, Return Code
HDR = ">HHIHHBBBB"   # big-endian, 16 bytes

def build(srv, mth, cli, ses, mtype, rc, payload):
    length = 8 + len(payload)          # Request ID .. end
    head = struct.pack(HDR, srv, mth, length, cli, ses,
                       0x01, 0x01, mtype, rc)
    return head + payload

def parse(msg):
    srv, mth, length, cli, ses, pv, iv, mt, rc = \
        struct.unpack(HDR, msg[:16])
    print(f"  Message ID {srv:04x}:{mth:04x}  Length {length}")
    print(f"  Request ID {cli:04x}:{ses:04x}  Type 0x{mt:02x}"
          f"  RC 0x{rc:02x}")
    print(f"  payload    {msg[16:16 + length - 8].hex(' ')}")

# REQUEST (0x00): set a target temperature of 22.5 degrees
body = struct.pack(">f", 22.5)                # float32
req = build(0x1234, 0x0421, 0x0010, 7, 0x00, 0x00, body)
print("request :", req.hex(" "))
parse(req)

# RESPONSE (0x80): copy Message ID and Request ID, E_OK
rsp = build(0x1234, 0x0421, 0x0010, 7, 0x80, 0x00, body)
print("response:", rsp[:16].hex(" "))

# NOTIFICATION (0x02) of event 0x8001, Client ID 0x0000
ntf = build(0x1234, 0x8001, 0x0000, 1, 0x02, 0x00,
            struct.pack(">H", 215))
print("notify  :", ntf.hex(" "))
parse(ntf)
```

The output is as follows.

```text
request : 12 34 04 21 00 00 00 0c 00 10 00 07 01 01 00 00 41 b4 00 00
  Message ID 1234:0421  Length 12
  Request ID 0010:0007  Type 0x00  RC 0x00
  payload    41 b4 00 00
response: 12 34 04 21 00 00 00 0c 00 10 00 07 01 01 80 00
notify  : 12 34 80 01 00 00 00 0a 00 00 00 01 01 01 02 00 00 d7
  Message ID 1234:8001  Length 10
  Request ID 0000:0001  Type 0x02  RC 0x00
  payload    00 d7
```

The request payload `41 b4 00 00` is 22.5 written as an IEEE 754 float32, and because the payload is 4 bytes, the Length is 8 + 4 = 12 (0x0c). The response takes the Message ID and the Request ID (`00 10 00 07`) unchanged from the request, and only the Message Type changes to 0x80. A notification is not a response to the request of a particular client, so its Client ID is 0x0000 [1], and the highest bit of Method ID 0x8001 is 1. The payload `00 d7` is 215, which could be defined, for example, as a cabin temperature of 21.5 degrees written in units of 0.1 degrees.

### 2.7 SOME/IP-TP: Segmenting Large Messages

The payload of a SOME/IP message sent over UDP is limited to 1400 bytes, so to send a larger message such as camera configuration data over UDP, it is split and sent with **SOME/IP-TP (transport protocol)** [1]. The message before splitting is called the original message, and the pieces are called segments.

- **Header:** Every segment uses the same Message ID, Request ID, Protocol Version, Interface Version, and Return Code as the original message, and sets the TP-Flag (0x20) in the Message Type. Session handling must be used to tell original messages apart, and all segments of one message carry the same Session ID [1].
- **TP header:** A 4-byte TP header follows directly after the SOME/IP header. The upper 28 bits are the Offset, the next 3 bits are reserved, and the last bit is the More Segments flag. The Offset carries only the upper 28 bits of a uint32 and treats the lower 4 bits as 0, so it can only express positions in units of 16 bytes [1].
- **Segment length:** So that the Offset of the next segment is a multiple of 16, every segment except the last has a length that is a multiple of 16. The largest length that is at most 1400 bytes and a multiple of 16 is 1392 bytes [1].
- **More Segments flag:** Only the last segment has 0, and all others have 1.
- **Length field:** The Length of each segment is 8 + 4 (TP header) + the segment length.

The example in the AUTOSAR specification splits a message with a 5880-byte payload into five segments [1]. Table 6 shows the result. The value of the Offset field is in units of 16 bytes, so 1392 bytes is 87.

| Segment | Payload position (bytes) | Length | Offset field value | More Segments | Length field |
|:-----|:-----|:-----|:-----|:-----|:-----|
| 1 | 0 | 1392 | 0 | 1 | 1404 |
| 2 | 1392 | 1392 | 87 | 1 | 1404 |
| 3 | 2784 | 1392 | 174 | 1 | 1404 |
| 4 | 4176 | 1392 | 261 | 1 | 1404 |
| 5 | 5568 | 312 | 348 | 0 | 324 |

*Table 6. SOME/IP-TP segmentation of a 5880-byte payload*

The receiver puts each segment at its original position according to the Offset and rebuilds the original message. The receiver must accept segments that arrive in ascending or descending order, but it cancels the reassembly when it detects a missing segment, so the AUTOSAR specification states that reordering of out-of-order segments is not supported [1].

---

<br>

## 3. SOME/IP Service Discovery

> **Definition:** **SOME/IP-SD (SOME/IP Service Discovery)** is a protocol that locates service instances, detects whether service instances are running, and manages the publishing of and subscribing to events (publish/subscribe) [2].

### 3.1 Structure of an SD Message

SOME/IP-SD messages are sent only over UDP, and their format is a SOME/IP message itself [2]. The Message ID in the header is fixed to 0xFFFF8100 (Service ID 0xFFFF, Method ID 0x8100), the Client ID is 0x0000, the Message Type is NOTIFICATION (0x02), and the Return Code is 0x00. The Session ID starts at 1, increases by one for each message, and never becomes 0 [2]. The default UDP port is 30490 [2].

```text
+---------------------------------------------------------------+
|  SOME/IP header (Message ID 0xFFFF8100, Type 0x02, RC 0x00)   |
+---------------+-----------------------------------------------+
|  Flags (8)    |                 Reserved (24)                 |
+---------------+-----------------------------------------------+
|                 Length of Entries Array (32)                  |
+---------------------------------------------------------------+
|           Entries Array (16 bytes per entry)                  |
+---------------------------------------------------------------+
|                 Length of Options Array (32)                  |
+---------------------------------------------------------------+
|           Options Array (endpoints, multicast, ...)           |
+---------------------------------------------------------------+
```

*Figure 4. Structure of a SOME/IP-SD message*

The highest bit of the Flags is the Reboot flag, which stays 1 after a reboot until the Session ID wraps around. The receiver uses this flag and the Session ID to detect whether the peer ECU has rebooted. The second bit is the Unicast flag, which means that receiving by unicast is supported and is set to 1 in all SD messages [2].

### 3.2 Entries and Options

One SD message can carry several entries together. There are two kinds of entries, service entries for services and eventgroup entries for eventgroups, and both are 16 bytes [2].

```text
 Service entry (16 bytes)
+---------------+---------------+---------------+-------+-------+
|     Type      | Index 1st opt | Index 2nd opt | #opt1 | #opt2 |
+---------------+---------------+---------------+-------+-------+
|          Service ID           |          Instance ID          |
+---------------+---------------+---------------+---------------+
| Major Version |                  TTL (seconds)                |
+---------------+-----------------------------------------------+
|                         Minor Version                         |
+---------------------------------------------------------------+
```

*Figure 5. Format of a SOME/IP-SD service entry*

In its last 4 bytes, an eventgroup entry carries 12 reserved bits, a 4-bit counter, and a 16-bit eventgroup ID instead of the Minor Version [2].

| Type | Entry | When TTL is not 0 | When TTL is 0 |
|:-----|:-----|:-----|:-----|
| 0x00 | Service entry | FindService (find a service) | (not used) |
| 0x01 | Service entry | OfferService (offer a service) | StopOfferService (stop offering) |
| 0x06 | Eventgroup entry | SubscribeEventgroup (subscribe) | StopSubscribeEventgroup (stop subscribing) |
| 0x07 | Eventgroup entry | SubscribeEventgroupAck (accept subscription) | SubscribeEventgroupNack (reject subscription) |

*Table 7. Kinds of SOME/IP-SD entries*

The TTL (time to live) is a 24-bit value that gives the lifetime of the entry in seconds. A TTL of 0 means stop or reject, as in Table 7, and 0xFFFFFF means valid until the next reboot [2]. FindService does not use the TTL, and Instance ID 0xFFFF, Major Version 0xFF, and Minor Version 0xFFFFFFFF each mean "any value" [2].

An entry points to the options it uses in the options array at the end of the message by their position (index) and number. A typical option is the IPv4 Endpoint Option (Type 0x04), which carries an IPv4 address, a transport protocol, and a port number [2]. The transport protocol is written with the IANA number, 0x06 for TCP and 0x11 for UDP, which are the same numbers 6 and 17 seen in the Protocol field of the IP header in Section 2.10 of Week 5. With this option, OfferService announces the endpoint at which the service accepts requests, and SubscribeEventgroup announces the endpoint at which the client wants to receive events [2]. When the server sends events by multicast, SubscribeEventgroupAck announces the multicast address with the IPv4 Multicast Option (Type 0x14) [2].

### 3.3 The Flow of Offer, Find, and Subscribe

When a server is ready to offer a service, it sends OfferService, and when a client has no offer information for the service it wants, it sends FindService. The answer to a FindService received by multicast is a unicast OfferService, and when answering a multicast message like this, the sender waits for a time chosen at random within a configured range (REQUEST_RESPONSE_DELAY) before sending [2]. This avoids crowding the network when many ECUs answer at once. Figure 6 shows the flow in which a client subscribes to an eventgroup.

```mermaid
sequenceDiagram
    participant C as Client ECU
    participant S as Server ECU
    Note over C,S: SD messages are exchanged on UDP port 30490
    S->>C: OfferService (multicast, TTL, endpoint option)
    C->>S: SubscribeEventgroup (unicast, receiving endpoint)
    S->>C: SubscribeEventgroupAck (unicast)
    S-->>C: Current value of the field notifier (NOTIFICATION)
    S-->>C: Event (each time the value changes)
    S->>C: OfferService (sent again periodically)
    C->>S: SubscribeEventgroup (subscription renewal)
    S->>C: StopOfferService (TTL 0, at shutdown)
```

*Figure 6. Finding a service and subscribing to an eventgroup with SOME/IP-SD*

A subscription request (SubscribeEventgroup) is sent again each time the periodic OfferService arrives [2], so the subscription is also renewed before its TTL runs out. The server sends StopOfferService when it shuts down [2], and the client decides that the service can no longer be used when it receives this or when the TTL of the last offer expires. Even a server that could not send StopOfferService because its power was cut suddenly eventually disappears from the list thanks to the TTL.

### 3.4 Startup Phases and TTL

SD goes through three phases for each service instance [2].

1. **Initial wait phase:** It enters this phase when the link is up and the service is ready (for a client, when an application requests the service). It waits for a time chosen at random between the minimum and maximum of INITIAL_DELAY and then sends the first message.
2. **Repetition phase:** It waits REPETITIONS_BASE_DELAY, sends the message again, and doubles the waiting time after each message. It sends at most REPETITIONS_MAX times. When a client receives the OfferService it wants, it stops FindService and moves to the main phase.
3. **Main phase:** The server sends OfferService periodically every CYCLIC_OFFER_DELAY. FindService is not sent periodically in the main phase.

For example, if REPETITIONS_BASE_DELAY is 100 ms and REPETITIONS_MAX is 2, after the initial wait the first message is sent, then once more after $2^0 \times 100 = 100$ ms, and once more after $2^1 \times 100 = 200$ ms, before entering the main phase [2].

> **Key Point:** The random delay of the initial wait keeps SD messages from crowding together when many ECUs power up at the same time, and the exponentially growing intervals of the repetition phase find services quickly right after startup while reducing traffic over time. The periodic offers and the TTL of the main phase keep announcing that the server is still alive.

---

<br>

## 4. UDS: Diagnostic Services

> **Definition:** **UDS (Unified Diagnostic Services)** is the international standard ISO 14229-1, which defines the format and meaning of the diagnostic services exchanged between a tester and an ECU. It is independent of the transport, so the same services are used over ISO-TP on CAN and over DoIP on Ethernet.

In UDS, the tester is the client and the ECU is the server. On the AUTOSAR Classic Platform, the DCM (Diagnostic Communication Manager) module processes UDS requests according to ISO 14229-1 [3].

### 4.1 Format of Requests and Responses

The first byte of a UDS request is the service identifier (SID). This is the same structure as in the KWP2000 message of Section 2.6 of Week 3, where the first data byte was the SId. Many services put a sub-function in the byte after the SID to refine the operation. The response of the ECU is one of the following three.

- **Positive response:** The first byte is the request SID plus 0x40. This is the same rule as in the OBD-II of Section 2.4 of Week 10, where the response to service 0x01 was 0x41.
- **Negative response:** Three bytes: 0x7F, the request SID, and a negative response code (NRC).
- **Suppressed response:** Bit 7 of the sub-function byte (the second byte of the message) is the suppressPosRspMsgIndicationBit. When this bit is 1, the ECU does not send a positive response [3]. Negative responses are not suppressed.

The AUTOSAR DCM specification treats 0x40-0x7F and 0xC0-0xFF as the range of response identifiers and allows a configuration in which requests with an SID in this range are not answered [3]. In the example of the specification as well, the positive response to SID 0x2F starts with 0x6F, and the negative response with NRC 0x78 (responsePending) is `7F 2F 78` [3]. An example with ReadDataByIdentifier (0x22), which reads data by a 2-byte data identifier (DID), is shown below. DID 0x0102 is a value chosen for illustration.

```text
request            22 01 02           read DID 0x0102
positive response  62 01 02 xx ...    0x62 = 0x22 + 0x40, then data
negative response  7F 22 31           NRC 0x31 requestOutOfRange
```

The positive response repeats the requested DID because one request may contain several DIDs, so the response must state which DID each piece of data belongs to. According to the DCM specification, when several DIDs are requested, each DID is processed separately, and a positive response is sent if at least one succeeds [3].

### 4.2 Main Services

| SID | Service | What it does |
|:-----|:-----|:-----|
| 0x10 | DiagnosticSessionControl | Changes the diagnostic session (Section 4.4). |
| 0x11 | ECUReset | Restarts the ECU. |
| 0x14 | ClearDiagnosticInformation | Clears the error memory of the given DTC group (groupOfDTC). |
| 0x19 | ReadDTCInformation | Reads the DTCs stored in the ECU and their status. |
| 0x22 | ReadDataByIdentifier | Reads the data given by a DID. |
| 0x27 | SecurityAccess | Unlocks protected functions with a seed and a key (Section 4.4). |
| 0x2E | WriteDataByIdentifier | Writes the data given by a DID. |
| 0x31 | RoutineControl | Starts or stops the routine given by a 2-byte routine identifier, or reads its results. |
| 0x34 | RequestDownload | Requests the start of a process that downloads data into the ECU. |
| 0x36 | TransferData | Sends the data being downloaded or uploaded block by block. |
| 0x37 | RequestTransferExit | Ends the data transfer. |
| 0x3E | TesterPresent | Announces that the tester is still connected to keep a non-default session active. |

*Table 8. Main UDS services*

The service names and SIDs in Table 8 follow the list of UDS services in the AUTOSAR DCM specification [3]. There are also services that read and write by memory address (0x23, 0x3D), CommunicationControl (0x28), which turns communication on and off, Authentication (0x29) for authentication, and ControlDTCSetting (0x85), which turns DTC recording off and on [3].

### 4.3 Negative Response Codes

| NRC | Name | Meaning |
|:-----|:-----|:-----|
| 0x11 | serviceNotSupported | The service of that SID is not supported. |
| 0x12 | subFunctionNotSupported | That sub-function is not supported. |
| 0x13 | incorrectMessageLengthOrInvalidFormat | The length or format of the message is wrong. |
| 0x22 | conditionsNotCorrect | It cannot run in the current state of the ECU. |
| 0x24 | requestSequenceError | The order of the requests is wrong. |
| 0x31 | requestOutOfRange | A parameter (DID, address, and so on) is outside the allowed range. |
| 0x33 | securityAccessDenied | The security lock has not been released. |
| 0x35 | invalidKey | The key sent in SecurityAccess is wrong. |
| 0x36 | exceedNumberOfAttempts | The number of wrong keys has reached the limit. |
| 0x37 | requiredTimeDelayNotExpired | The required delay time has not yet passed. |
| 0x78 | responsePending | The request was received, but processing needs more time. |
| 0x7E | subFunctionNotSupportedInActiveSession | That sub-function cannot be used in the current session. |
| 0x7F | serviceNotSupportedInActiveSession | That service cannot be used in the current session. |

*Table 9. Main UDS negative response codes*

NRC 0x78 is not a failure. When the ECU can process a request but cannot finish within the response time limit (P2ServerMax), it first sends 0x78 so that the tester does not judge it a timeout, and it sends the final response after finishing the processing [3]. When the tester receives 0x78, it does not send the same request again but waits for the final response.

> **Note:** For requests sent to several ECUs at once by functional addressing (Section 5.3), NRCs 0x11, 0x12, 0x31, 0x7E, and 0x7F are not sent [3]. This keeps the tester from being buried in useless responses when every ECU that does not support the service sends a negative response.

### 4.4 Diagnostic Sessions and Security Access

An ECU is always in exactly one diagnostic session, and each session allows a different set of services.

| Value | Session | Use |
|:-----|:-----|:-----|
| 0x01 | Default session (defaultSession) | The session after power-up. Low-risk services such as reading DTCs and data are used. |
| 0x02 | Programming session (programmingSession) | Used for rewriting software. |
| 0x03 | Extended diagnostic session (extendedDiagnosticSession) | Extended functions such as writing data and running routines are used. |
| 0x04 | Safety system diagnostic session (safetySystemDiagnosticSession) | Used for diagnosing safety-related systems. |

*Table 10. UDS diagnostic sessions*

Session values 0x40-0x7E are configuration dependent, so a project can define its own sessions there [3]. If the tester sends `10 03` to change to the extended diagnostic session and then sends no request, the ECU returns to the default session when the S3 timer expires [3]. AUTOSAR DCM uses 5000 ms as the S3 time unless configured otherwise [3]. So during long operations, the tester sends TesterPresent (0x3E) periodically to keep the session. The purpose of TesterPresent is to keep a non-default session active and to restart the S3 timer [3]. It is commonly sent as `3E 80`, with the suppress bit (0x80) set on sub-function 0x00, so the ECU does not respond.

**Security access (SecurityAccess, 0x27)** is a service that opens access to data or services restricted for security, emissions, or safety reasons [3]. It proceeds in two steps.

1. **Seed request:** When the tester requests a seed with an odd sub-function (for example, `27 01`), the ECU returns a random value. If that security level is already unlocked, it returns a seed of zero [3].
2. **Send key:** The tester sends the key computed from the seed with the next even sub-function (for example, `27 02`), and the ECU compares it with the key it computed itself and unlocks if they match.

If the key is wrong, the ECU returns NRC 0x35; if the number of wrong keys reaches the limit, 0x36; if a new attempt comes before the required delay has passed, 0x37; and if the access type at send key is not valid, the sequence error 0x24 [3]. An unlocked security level is locked again when DiagnosticSessionControl is processed in a non-default session, even for the same session, or when the S3 time expires and the ECU returns to the default session [3].

> **[Information Security]** The seed and key method is challenge-response authentication. If the verifier sends a different random number (the challenge) each time and the prover returns a response computed with a secret value, the prover can show that it knows the secret without sending the secret itself over the network. Because the challenge changes each time, it also blocks replay attacks that resend an overheard response. However, if the key computation is simple or becomes known, the protection collapses.

As seen in Section 2.5 of Week 11, the OBD-II port was a physical port that was often hacked. Diagnostic services are a powerful path that can change the data and software of an ECU, so sessions and security access keep dangerous services unusable in the default state.

### 4.5 Trouble Codes and Reprogramming

> **Definition:** A **DTC (diagnostic trouble code)** is a code that an ECU stores in its error memory when it detects a fault, to indicate the kind of fault.

ReadDTCInformation (0x19) reads the status information of the DTCs stored in the ECU, and ClearDiagnosticInformation (0x14) clears the error memory of the given DTC group [3]. The statement in Section 2.4 of Week 10 that DTCs can be read over OBD-II concerns emissions-related diagnostics, while UDS handles the fault information of every ECU defined by the manufacturer in the same way.

Reprogramming (flashing), which rewrites the software of an ECU, uses several services in turn. RequestDownload (0x34) requests the start of a download, TransferData (0x36) sends the data block by block, and RequestTransferExit (0x37) ends the transfer [3]. TransferData runs only if a RequestDownload or RequestUpload was received before it; otherwise a sequence error (NRC 0x24) occurs [3]. Viewed from the roles of the services, the flow of reprogramming is roughly as follows. The routines actually run and the detailed order are defined by the manufacturer.

1. Enter the programming session with DiagnosticSessionControl (0x10).
2. Unlock with SecurityAccess (0x27).
3. Run a preparation routine, such as erasing memory, with RoutineControl (0x31).
4. Send the new software with RequestDownload (0x34), repeated TransferData (0x36), and RequestTransferExit (0x37).
5. Run a routine that checks the written content with RoutineControl (0x31).
6. Restart the ECU with ECUReset (0x11).

As seen in Section 2.8 of Week 9, sending 1 GB through this process at the effective HS-CAN speed of about 200 kbps takes about 11 hours. So reprogramming of large software is done over Ethernet with the DoIP of Section 6.

---

<br>

## 5. ISO-TP: Diagnostic Transport over CAN

### 5.1 Why Segmentation Is Needed

One classical CAN frame carries 8 bytes of data, but UDS messages are often longer. For example, a response that reads several DIDs or a data block of TransferData is tens to thousands of bytes. **ISO-TP (ISO 15765-2)** is a transport layer protocol that splits a long message into several CAN frames (segmentation), adjusts the sending speed to the processing capacity of the receiver (flow control), and joins the received frames back into the original message (reassembly) [4]. ISO-TP is a transport protocol defined for diagnostic communication on CAN, and it can be used on both classical CAN and CAN FD [5].

> **Definition:** **N_PCI (network protocol control information)** is the control information that ISO-TP puts at the front of the CAN frame data, carrying values such as the frame type, the length, and the sequence number.

### 5.2 The Four Frame Types

ISO-TP frames are distinguished by the upper 4 bits of the first N_PCI byte. Table 11 shows the format on classical CAN (8 data bytes) with normal addressing, in which the N_PCI starts at the first data byte; with extended or mixed addressing the first byte holds an address, so each frame carries one byte less [4].

| Frame | Upper 4 bits | Rest of the N_PCI | Data it can carry |
|:-----|:-----|:-----|:-----|
| Single frame (SF) | 0 | The lower 4 bits are the data length (SF_DL) | Up to 7 bytes |
| First frame (FF) | 1 | The lower 4 bits and the second byte form the 12-bit total length (FF_DL) | The first 6 bytes |
| Consecutive frame (CF) | 2 | The lower 4 bits are the sequence number (SN) | 7 bytes each |
| Flow control (FC) | 3 | The lower 4 bits are the flow status (FS), the second byte is BS, and the third byte is STmin | None |

*Table 11. N_PCI of ISO-TP frames on classical CAN*

A message of 7 bytes or less is sent in one SF. A longer message sends the total length and the first 6 bytes in an FF and the rest in CFs of 7 bytes each. FF_DL is 12 bits, so it can express up to 4095 bytes; for a longer message, the first two bytes of the FF are set to `10 00`, and the following 4 bytes carry a 32-bit length [4]. When frames are longer than 8 bytes, as in CAN FD, the SF also sets its first byte to `00` and puts the length in the second byte [4].

The sequence number (SN) of a CF is 1 for the first CF, increases by 1 for each CF, and is taken modulo 16, so 0 follows 15 [6]. If the SN differs from what is expected, the receiver assumes that a frame was lost or reordered and aborts the reception [4].

### 5.3 Flow Control: BS and STmin

The side that receives an FF uses an FC to report whether it is ready to receive and how fast to send. The flow status (FS) of an FC has three values: CTS (clear to send, 0), which allows sending to continue, WAIT (1), which asks the sender to wait for a while, and OVFLW (overflow, 2), which reports that the receive buffer is too small [6].

- **BS (block size):** The number of CFs the sender may send without waiting for the next FC. The receiver sends an FC after every block made of BS CFs [4]. If BS is 0, the sender no longer waits for FCs and sends all remaining CFs [6].
- **STmin (separation time minimum):** The minimum time the sender must wait between two CFs [4]. 0x00-0x7F mean 0-127 ms, 0xF1-0xF9 mean 100-900 μs, and the other values are reserved [5].

> **Definition:** **Functional addressing** is one-to-many communication used when the tester does not know the physical address of the ECU that should respond or requests several ECUs at once. One-to-one communication that designates a single ECU is called physical addressing.

Flow control works through the FC sent by the receiver, so it cannot be used with functional addressing, which has several receivers. Functional addressing is therefore sent only in SFs [4]. In addition, there are upper limits on the time the sender waits for an FC (N_Bs) and on the time the receiver waits for the next CF (N_Cr) [4], and if the peer does not respond within that time, the transfer ends with an error [6].

### 5.4 An Example of Segmentation and Flow Control

The following code splits messages into ISO-TP frames on classical CAN and prints the flow in which the receiver sends an FC (CTS) after the FF and after every BS CFs. The STmin of the FC is set to 0x0A (10 ms). It sends the 3-byte request `22 01 02` and a 34-byte response, made of the response SID and DID (3 bytes) followed by 31 bytes of data, with BS 2.

```python
# ISO-TP segmentation on classic CAN (8 data bytes per frame)

def segment(data):
    n = len(data)
    if n <= 7:                                  # Single Frame
        return [bytes([0x00 | n]) + data]
    assert n <= 4095                            # 12-bit FF_DL
    frames = [bytes([0x10 | n >> 8, n & 0xFF]) + data[:6]]
    sn, pos = 1, 6
    while pos < n:                              # Consecutive Frames
        frames.append(bytes([0x20 | sn]) + data[pos:pos + 7])
        sn, pos = (sn + 1) % 16, pos + 7
    return frames

def send(data, bs):
    frames = segment(data)
    print(f"{len(data)} bytes, BS={bs}")
    for i, f in enumerate(frames):
        print("  S->R", f.hex(" "))
        # FC(CTS) after the FF and after every BS CFs
        if len(frames) > 1 and i < len(frames) - 1 and \
                (i == 0 or (bs and i % bs == 0)):
            print("  R->S", bytes([0x30, bs, 0x0A]).hex(" "))

send(bytes([0x22, 0x01, 0x02]), bs=0)           # request
rsp = bytes([0x62, 0x01, 0x02]) + bytes(range(0x41, 0x60))
send(rsp, bs=2)                                 # long response
```

The output is as follows. `S->R` is a frame sent by the sender, and `R->S` is an FC sent by the receiver.

```text
3 bytes, BS=0
  S->R 03 22 01 02
34 bytes, BS=2
  S->R 10 22 62 01 02 41 42 43
  R->S 30 02 0a
  S->R 21 44 45 46 47 48 49 4a
  S->R 22 4b 4c 4d 4e 4f 50 51
  R->S 30 02 0a
  S->R 23 52 53 54 55 56 57 58
  S->R 24 59 5a 5b 5c 5d 5e 5f
```

The request is 3 bytes, so it fits in one SF (`03 22 01 02`). The upper 4 bits 0 of the first byte 0x03 mean SF, and the lower 4 bits 3 are the data length. The response is 34 bytes (0x22), so the N_PCI of the FF is `10 22`; the FF carries 6 bytes and the four CFs carry 7 bytes each, 28 bytes, for a total of 6 + 28 = 34 bytes. The receiver sends the FC `30 02 0a` (CTS, BS 2, STmin 10 ms) after receiving the FF and after receiving two CFs (BS = 2). The fourth CF is the last, so no FC follows it. The first bytes 0x21-0x24 of the CFs are the upper 4 bits 2 (CF) and SN 1-4.

> **Note:** The SF in this example uses only 4 bytes. Whether the remaining bytes are filled so that frames are always 8 bytes long (padding) is set by configuration; OBD requires the data length to always be 8 bytes, but UDS does not [4].

### 5.5 Relation to OBD-II Communication

The OBD-II request `02 01 0C 00 00 00 00 00` and response `04 41 0C 1A F8 00 00 00` of Section 2.4 of Week 10 are ISO-TP SFs. The upper 4 bits 0 of the first bytes 0x02 and 0x04 mean SF, and the lower 4 bits give the length of the data that follows, so the value called "the number of valid bytes that follow" in Week 10 is exactly the N_PCI of the SF. The remaining 0x00 bytes are padding to meet the 8-byte length that OBD requires.

The request identifier 0x7DF is a functional address sent not to the engine ECU alone but to every ECU that can respond. The AUTOSAR CanTp specification also states that OBD communication is always performed with functional addressing [4]. Functional addressing can use only SFs (Section 5.3), so an OBD-II request has a short form that fits in one SF. The responses, however, are one-to-one communication that each ECU sends with its own identifier (0x7E8-0x7EF, Week 10 Section 2.4), so a response that does not fit in one SF can be split into an FF and CFs.

---

<br>

## 6. DoIP: Diagnostics over IP

### 6.1 Why DoIP Is Needed

As seen in Section 2.8 of Week 9, BMW considered Ethernet when introducing the central gateway because the bandwidth of CAN was insufficient for updating the software of all ECUs in the vehicle through the diagnostic port (OBD). The generational development in Section 2.13 of Week 9 also lists diagnostics and ECU programming among the applications of first-generation automotive Ethernet, with IP-based diagnostics (ISO 13400) as a related technology.

> **Definition:** **DoIP (Diagnostic communication over Internet Protocol)** is a protocol that carries diagnostic messages between a tester and a vehicle over TCP/IP, and ISO 13400-2 defines its transport layer and network layer services.

> **Definition:** A **DoIP entity** is a device on the vehicle side that implements DoIP, and it is configured as one of two types, a DoIP gateway or a DoIP node [7]. A gateway forwards diagnostic messages received over Ethernet to ECUs on a lower network such as CAN.

In DoIP, testers and ECUs are distinguished by 2-byte logical addresses. The address of the tester is the source address (SA), and the address of the ECU to be diagnosed is the target address (TA). The AUTOSAR DoIP specification lists as DoIP services vehicle identification and announcement (finding who takes part in DoIP communication), routing activation (opening the path for diagnostic messages), providing node information, and the alive check [7].

### 6.2 Generic Header and Payload Types

Every DoIP message starts with an 8-byte generic header [7].

```text
+---------------+---------------+-------------------------------+
| Protocol Ver. | Inverse Ver.  |         Payload Type          |
+---------------+---------------+-------------------------------+
|                    Payload Length (32 bits)                   |
+---------------------------------------------------------------+
|              Payload (type-specific content)                  |
+---------------------------------------------------------------+
```

*Figure 7. Format of the DoIP generic header*

The protocol version is 0x02 for ISO 13400-2:2012 and 0x03 for ISO 13400-2:2019, and the second byte holds the version with all bits inverted (0xFD for 0x02) [7]. The pair of the version and its inverse acts as a synchronization pattern that confirms the start of a message. The Payload Length is the length of the payload, excluding the 8 header bytes.

| Payload type | Name | Transport |
|:-----|:-----|:-----|
| 0x0000 | Generic header negative acknowledge (generic header NACK) | UDP, TCP |
| 0x0001 | Vehicle identification request | UDP |
| 0x0002, 0x0003 | Vehicle identification request with EID or VIN | UDP |
| 0x0004 | Vehicle announcement, vehicle identification response | UDP |
| 0x0005 | Routing activation request | TCP |
| 0x0006 | Routing activation response | TCP |
| 0x0007, 0x0008 | Alive check request, response | TCP |
| 0x4001, 0x4002 | DoIP entity status request, response | UDP |
| 0x4003, 0x4004 | Diagnostic power mode information request, response | UDP |
| 0x8001 | Diagnostic message (request and response) | TCP |
| 0x8002 | Diagnostic message positive acknowledge (ACK) | TCP |
| 0x8003 | Diagnostic message negative acknowledge (NACK) | TCP |

*Table 12. DoIP payload types*

Messages that find vehicles are sent over UDP, and diagnostic messages over a TCP connection. IANA has registered port 13400 as doip-data for TCP and doip-disc (discovery) for UDP [8].

### 6.3 Vehicle Identification and Routing Activation

The process until a tester exchanges diagnostic messages with a vehicle is shown in Figure 8.

```mermaid
sequenceDiagram
    participant T as Tester
    participant G as DoIP entity (gateway)
    participant E as ECU (CAN)
    G->>T: Vehicle announcement 0x0004 (UDP, when socket is up)
    T->>G: Vehicle identification request 0x0001 (UDP)
    G->>T: Identification response 0x0004 (VIN, logical address)
    T->>G: TCP connection (port 13400)
    T->>G: Routing activation request 0x0005 (SA)
    G->>T: Routing activation response 0x0006 (code 0x10)
    T->>G: Diagnostic message 0x8001 (SA, TA, UDS request)
    G->>T: Diagnostic message ACK 0x8002
    G->>E: UDS request (ISO-TP)
    E->>G: UDS response (ISO-TP)
    G->>T: Diagnostic message 0x8001 (from TA to SA, UDS response)
```

*Figure 8. Finding a vehicle and exchanging diagnostic messages with DoIP*

1. **Vehicle identification:** The DoIP entity sends a vehicle announcement when its UDP connection becomes available [7]. The tester can also send a vehicle identification request and receive a response. The payload of the vehicle announcement and of the identification response consists of the VIN (17 bytes), the logical address (2 bytes), the EID (6 bytes), the GID (6 bytes), a further-action-required field (1 byte), and, only when configured, the VIN/GID synchronization status (1 byte), which ISO 13400-2 makes optional [7].
2. **TCP connection:** The tester opens a TCP connection to port 13400 of the IP address it found.
3. **Routing activation:** The tester sends a routing activation request carrying its own logical address (SA), an activation type (1 byte), 4 bytes reserved by ISO (0x00000000), and optionally 4 bytes of manufacturer-specific data. So the payload length of this message is 7 or 11 [7]. If the SA is not the address of a configured tester, the entity answers with response code 0x00 and closes the connection, and if all checks pass, it sends response code 0x10 and puts the connection into the routing active state (Registered [Routing Active]) [7].

> **Definition:** The **VIN (vehicle identification number)** is a 17-character number assigned to each vehicle.

Routing activation is needed so that, before diagnostic messages are forwarded to ECUs, the tester on the connection is registered and the entity decides for each tester which target addresses it may reach. Diagnostic messages are processed only when the connection is in the routing active state, and diagnostic messages that arrive on any other connection are discarded without a response [7]. The AUTOSAR DoIP specification also covers routing activations that require a secure connection such as TLS [7].

### 6.4 Diagnostic Messages

The payload of a diagnostic message (0x8001) is the SA (2 bytes), the TA (2 bytes), and the UDS message (user data). At least 1 byte of UDS data is required, so the payload length is 5 bytes or more [7]. When the DoIP entity receives a diagnostic message, it sends an ACK (0x8002) or a NACK (0x8003). The ACK uses the TA of the received message as its SA and the SA of the received message as its TA, and carries the ACK code 0x00 and the original request up to a configured number of bytes [7]. The UDS response of the ECU comes back as another 0x8001 message with the SA and TA swapped.

The following code builds a routing activation request and a diagnostic message that carries the UDS request `22 01 02`. The tester logical address 0x0E00, the ECU logical address 0x1001, and the activation type 0x00 are values chosen for illustration.

```python
import struct

def doip(ptype, payload, ver=0x02):
    # version, inverse version, payload type, payload length
    head = struct.pack(">BBHI", ver, ver ^ 0xFF, ptype,
                       len(payload))
    return head + payload

TESTER, ECU = 0x0E00, 0x1001        # logical addresses

# 0x0005 routing activation request: SA, type, reserved
ra = doip(0x0005, struct.pack(">HBI", TESTER, 0x00, 0))
print("routing activation:", ra.hex(" "))

# 0x8001 diagnostic message: SA, TA, UDS request 22 01 02
uds = bytes([0x22, 0x01, 0x02])
dm = doip(0x8001, struct.pack(">HH", TESTER, ECU) + uds)
print("diagnostic message:", dm.hex(" "))

ver, inv, ptype, plen = struct.unpack(">BBHI", dm[:8])
sa, ta = struct.unpack(">HH", dm[8:12])
print(f"type 0x{ptype:04x} len {plen} SA 0x{sa:04x}"
      f" TA 0x{ta:04x} UDS {dm[12:].hex(' ')}")
```

The output is as follows.

```text
routing activation: 02 fd 00 05 00 00 00 07 0e 00 00 00 00 00 00
diagnostic message: 02 fd 80 01 00 00 00 07 0e 00 10 01 22 01 02
type 0x8001 len 7 SA 0x0e00 TA 0x1001 UDS 22 01 02
```

`ver ^ 0xFF` inverts all bits of the version, so 0x02 becomes 0xFD. The payload of the routing activation request is 7 bytes: the SA (2 bytes), the activation type (1 byte), and the reserved field (4 bytes). The payload of the diagnostic message is 7 bytes: the SA and TA (4 bytes) plus the UDS data (3 bytes).

Compared with the ISO-TP of Section 5.4, the same UDS request `22 01 02` becomes the SF `03 22 01 02` with a 1-byte N_PCI on CAN, and a 15-byte message with an 8-byte header and 4 address bytes on DoIP. In DoIP, TCP takes care of segmentation, retransmission, and flow control, so mechanisms like the FF, CF, and FC of ISO-TP are not needed. On the other hand, where the CAN identifier served as the address in ISO-TP, DoIP carries logical addresses in every message to point to the many ECUs beyond the IP network.

| Aspect | ISO-TP (CAN) | DoIP (Ethernet) |
|:-----|:-----|:-----|
| Lower layer | CAN, CAN FD | TCP (diagnostic messages), UDP (finding vehicles), IP |
| Segmentation and reassembly | Done directly with FF and CF. | Handled by TCP. |
| Flow control | BS and STmin of the FC | Flow control of TCP |
| Identifying ECUs | CAN identifier | 2-byte logical addresses (SA, TA) |
| Connection setup | None. | TCP connection and routing activation |

*Table 13. Comparison of ISO-TP and DoIP*

### 6.5 Relation to Software Updates

The OTA of Section 3.4 of Week 14, and in particular FOTA, which changes the firmware of controllers, replaces the reprogramming that a workshop tester used to perform (Section 4.5) with software downloaded to the vehicle wirelessly. The AUTOSAR DoIP specification also covers, in an extension still marked as a draft, the case in which the tester resides inside the vehicle network rather than outside the vehicle [7], so a configuration in which a device inside the vehicle takes the role of the tester and rewrites other ECUs is possible.

UN R156 of Section 3.6 of Week 14 requires that the impact on security be checked before an update and that the integrity of the update be protected. The diagnostic sessions and security access of Section 4.4 are one layer of defense that keeps arbitrary parties from accessing reprogramming services inside the vehicle, and the integrity and origin of the update file itself must be ensured together with management systems such as SUMS and CSMS.

---

<br>

## Concept Application

| Statement | Judgment and Reason |
|:-----|:-----|
| If the payload of a SOME/IP message is 4 bytes, the Length field is 20, including the 16-byte header. | **F.** The Length is the number of bytes from the Request ID to the end of the message, so it is 8 + 4 = 12. The 8 bytes of the Message ID and of the Length field itself are not counted. |
| A field notifier and an event behave the same way directly after subscription. | **F.** An event is sent according to its own rule (on change or cyclically), but a field notifier also sends the current value directly after subscription. |
| An OfferService entry with a TTL of 0 means that the offer of that service stops. | **T.** In a Type 0x01 entry, a TTL of 0 means StopOfferService. The server sends this entry when it shuts down. |
| The UDS response `7F 22 31` means that a ReadDataByIdentifier request was rejected because a parameter was out of range. | **T.** A negative response consists of 0x7F, the request SID (0x22), and the NRC, and NRC 0x31 is requestOutOfRange. |
| A tester that receives NRC 0x78 must send the same request again immediately because the request failed. | **F.** 0x78 (responsePending) means that processing needs more time. The tester does not resend but waits for the final response. |
| In ISO-TP, a request sent by functional addressing can also be split into an FF and CFs. | **F.** Flow control depends on the FC of a single receiver, so functional addressing, which is one-to-many, is sent only in SFs. |
| A sender that receives an FC with BS 0 sends all remaining CFs without waiting for further FCs. | **T.** BS is the number of CFs to send between FCs, and 0 means no limit. The sender still keeps STmin between CFs. |
| DoIP diagnostic messages are sent over UDP, like vehicle identification requests. | **F.** Vehicle identification and announcement use UDP, but diagnostic messages (0x8001) are sent only over a TCP connection on which routing has been activated. |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Signal-based communication | On CAN, a sending node broadcasts fixed signals in fixed messages, and the communication relationships are fixed at design time. |
| Service-oriented communication | A server publishes a service as an interface, and clients find it at run time and call it or subscribe to it. |
| SOME/IP | An automotive protocol for RPC, event notification, and serialization defined by AUTOSAR that works over UDP and TCP. |
| Methods, events, fields | A method is a remote call, an event is a notification sent to subscribers, and a field is a value with one or more of a getter, setter, and notifier. |
| SOME/IP header | 16 big-endian bytes: the Message ID, Length, Request ID, two versions, Message Type, and Return Code. |
| Length field | The number of bytes from the Request ID to the end of the message, which is 8 + the payload length. |
| Choosing UDP or TCP | The UDP payload is up to 1400 bytes; UDP is used when latency requirements are hard, and TCP for large data without hard latency requirements. |
| SOME/IP-TP | Splits large messages for UDP with an Offset in units of 16 bytes and a More Segments flag, with segments of at most 1392 bytes. |
| SOME/IP-SD | Exchanges OfferService, FindService, and SubscribeEventgroup entries on UDP port 30490 to find services and subscribe. |
| TTL | The lifetime of an entry; 0 means stop offering, stop subscribing, or reject a subscription. |
| The three SD phases | A random initial wait, a repetition phase whose interval doubles each time, and a main phase that offers periodically. |
| UDS | The diagnostic services of ISO 14229-1, whose first byte is the SID, with positive responses SID + 0x40 and negative responses 7F, SID, NRC. |
| Diagnostic session | There are default, programming, extended diagnostic, and other sessions, and a non-default session returns to the default session after the S3 time unless kept by TesterPresent. |
| SecurityAccess | Opens protected services by challenge-response: a seed is received with an odd sub-function and a key is sent with an even sub-function. |
| Reprogramming | After the programming session and security access, software is sent with RequestDownload, TransferData, and RequestTransferExit. |
| ISO-TP | The CAN transport protocol of ISO 15765-2, which splits long messages and controls the flow with four frames: SF, FF, CF, and FC. |
| BS and STmin | BS is the number of CFs to send between FCs (0 means no limit), and STmin is the minimum gap between two CFs. |
| DoIP | IP-based diagnostics of ISO 13400-2, which puts the payload after an 8-byte generic header and uses port 13400. |
| Routing activation | The procedure by which a tester registers its logical address on a TCP connection; diagnostic messages are processed only after it succeeds. |

---

<br>

## Self-Check Questions

1. **Interpreting a SOME/IP header:** Interpret the following 18-byte SOME/IP message. (a) What are the Service ID and the Method ID, and judging from the Method ID, what is the message for? (b) Find the payload length from the Length field. (c) State the meaning of the Message Type and the Return Code. (d) Explain why the Client ID is 0.

   ```text
   12 34 80 05 00 00 00 0a 00 00 00 03 01 02 02 00 00 64
   ```

   <details>
   <summary>Answer</summary>

   (a) The first 4 bytes `12 34 80 05` are the Message ID, so the Service ID is 0x1234 and the Method ID is 0x8005. The highest bit of the Method ID is 1, so it is in the range recommended for events and field notifiers. (b) The Length is 0x0000000A = 10, which is the 8 bytes from the Request ID plus the payload, so the payload is 10 - 8 = 2 bytes (`00 64`, that is, 100). Indeed, the whole message is 16 + 2 = 18 bytes. (c) Message Type 0x02 is NOTIFICATION, and Return Code 0x00 is E_OK. The Interface Version in the 14th byte is 0x02. (d) A notification is not a response to a request of a particular client but a message sent to all subscribers, so the Client ID is set to 0x0000. The Session ID is 0x0003.

   </details>

2. **SOME/IP-TP segmentation:** A SOME/IP response with a 3000-byte payload is sent over UDP with SOME/IP-TP. Each segment is filled with as many as 1392 bytes. (a) Find the number of segments and the payload length of each segment. (b) Find the Offset field value (in units of 16 bytes) and the More Segments flag of each segment. (c) Find the Length field value and the Message Type of each segment.

   <details>
   <summary>Answer</summary>

   (a) 3000 = 1392 + 1392 + 216, so there are three segments with payload lengths of 1392, 1392, and 216 bytes. The length 1392 of every segment but the last is a multiple of 16 (16 × 87). (b) The positions at which the segments start in the original payload are 0, 1392, and 2784 bytes, so the Offset field values are 0, 87, and 174. The More Segments flags are 1, 1, and 0. (c) The Length is 8 + 4 (TP header) + the segment length, so it is 1404, 1404, and 228. The Message Type is TP_RESPONSE (0xA0), which is RESPONSE (0x80) with the TP-Flag (0x20) set.

   </details>

3. **TTL and loss of a service:** A server in the main phase sends an OfferService with a TTL of 3 seconds every second. A client is subscribed to an eventgroup of this service. (a) If the server sends its last OfferService at t = 10.0 seconds and right after that goes through a normal shutdown and sends StopOfferService, when does the client decide that the service can no longer be used? (b) What if the power of the server is cut suddenly at the same moment? (c) When the server comes back up, what lets the client notice the reboot?

   <details>
   <summary>Answer</summary>

   (a) As soon as it receives StopOfferService (TTL 0), that is, right after t = 10.0 seconds. (b) A server whose power was cut cannot send any message, so the client decides that the service is gone at t = 10.0 + 3 = 13.0 seconds, when the TTL of the last OfferService expires. During those 3 seconds the client may wrongly believe that the server is alive; a shorter TTL shortens this time but increases the SD messages sent periodically. (c) The SD messages of the restarted server have the Reboot flag set to 1 and a Session ID that starts again from 1, so the client can tell from them that the server has rebooted.

   </details>

4. **Interpreting a UDS dialogue:** A tester and an ECU exchanged messages in the following order. Explain the meaning of each response and state why the last request was rejected.

   ```text
   tester -> ECU   10 03            ECU -> tester   50 03 ...
   tester -> ECU   27 01            ECU -> tester   67 01 a3 5c
   tester -> ECU   27 02 11 22      ECU -> tester   7F 27 35
   (no request for 6 seconds)
   tester -> ECU   2E 01 02 05      ECU -> tester   7F 2E 7F
   ```

   <details>
   <summary>Answer</summary>

   `50 03` is the positive response of DiagnosticSessionControl (0x10) (0x10 + 0x40 = 0x50), meaning that the ECU entered the extended diagnostic session (0x03). `67 01 a3 5c` is the positive response of SecurityAccess (0x27) (0x67), returning the seed `a3 5c` for sub-function 0x01 (seed request). `7F 27 35` is a negative response meaning that the key `11 22` that was sent is wrong (invalidKey). After that, the tester sent no request, including TesterPresent, for 6 seconds, so the default S3 time of 5000 ms passed and the ECU returned to the default session. In this example, WriteDataByIdentifier (0x2E) is not allowed in the default session, so it was rejected with serviceNotSupportedInActiveSession (0x7F). The tester should have kept the session by sending TesterPresent periodically.

   </details>

5. **OBD-II frames and ISO-TP:** Interpret the OBD-II request `02 01 0C 00 00 00 00 00` and response `04 41 0C 1A F8 00 00 00` of Section 2.4 of Week 10 from the point of view of ISO-TP. (a) Which field of which frame is the first byte? (b) What are the 0x00 bytes at the end? (c) Why can a request sent with request identifier 0x7DF not be split into several frames?

   <details>
   <summary>Answer</summary>

   (a) The upper 4 bits of 0x02 and 0x04 are 0, so both frames are single frames (SF), and the lower 4 bits are the data length (SF_DL). The request carries the 2 bytes `01 0C`, and the response carries the 4 bytes `41 0C 1A F8`. (b) OBD requires the data length of a frame to always be 8 bytes, so they are padding that fills the remaining positions. (c) 0x7DF is a functional address sent to every ECU that can respond. Splitting into several frames would require the receiver to control the flow with FCs, but with several receivers it cannot be decided whose FC to follow, so functional addressing is sent only in SFs.

   </details>

6. **Calculating ISO-TP frames:** A 100-byte UDS response is sent with ISO-TP on classical CAN. (a) Write the two N_PCI bytes of the FF in hexadecimal. (b) How many CFs are needed? (c) What is the first byte of the last CF? (d) If the FC sent by the receiver is `30 04 14`, how many FCs does the sender receive in total? What is STmin? (e) For a 200-byte response, what are the first bytes of the 15th and 16th CFs?

   <details>
   <summary>Answer</summary>

   (a) 100 = 0x064, so the N_PCI of the FF is `10 64`. (b) The FF carries 6 bytes, so the remaining 94 bytes divided into 7-byte pieces give 94 / 7 = 13.4, which rounds up to 14 CFs (13 with 7 bytes and the last one with 3 bytes). (c) The SN starts at 1 and increases, so the SN of the 14th CF is 14 (0xE), and its first byte is 0x2E. (d) BS is 4, so the sender receives one FC after the FF and one each after sending 4, 8, and 12 CFs, 4 in total. The remaining 2 CFs are the last, so no FC follows them. STmin 0x14 is 20 ms. (e) The SN is taken modulo 16, so the SN of the 15th CF is 15 and that of the 16th CF is 0. The first bytes are 0x2F and 0x20.

   </details>

7. **Building a DoIP message:** A tester with logical address 0x0E80 follows ISO 13400-2:2019 (protocol version 0x03) and sends the UDS request `22 01 02` to an ECU with logical address 0x1010. (a) Write the 8 bytes of the DoIP generic header and the payload in hexadecimal. (b) What happens if the tester sends this message right after opening the TCP connection, without routing activation? (c) Compared with sending the same request with ISO-TP on CAN, explain why DoIP has no frames like the FF, CF, and FC.

   <details>
   <summary>Answer</summary>

   (a) The inverse version is 0xFC, the bits of 0x03 inverted; the payload type is 0x8001; and the payload length is SA 2 + TA 2 + UDS 3 = 7. The header is `03 FC 80 01 00 00 00 07`, and the payload is `0E 80 10 10 22 01 02`. (b) Diagnostic messages are processed only when the connection is in the routing active state, so this message is discarded without a response. The tester must first send a routing activation request (0x0005) and receive response code 0x10. (c) DoIP diagnostic messages are sent over TCP, and TCP takes care of segmenting the byte stream, putting it in order, retransmission, and flow control. The receiver finds the message boundaries with the Payload Length of the DoIP header, so there is no need to attach a sequence number to each frame or adjust the speed with FCs as in ISO-TP.

   </details>

---

<br>

## References

1. AUTOSAR, "SOME/IP Protocol Specification," AUTOSAR FO R23-11, Doc. ID 696, Nov. 2023. [Online]. Available: https://www.autosar.org/fileadmin/standards/R23-11/FO/AUTOSAR_FO_PRS_SOMEIPProtocol.pdf
2. AUTOSAR, "SOME/IP Service Discovery Protocol Specification," AUTOSAR FO R23-11, Doc. ID 802, Nov. 2023. [Online]. Available: https://www.autosar.org/fileadmin/standards/R23-11/FO/AUTOSAR_FO_PRS_SOMEIPServiceDiscoveryProtocol.pdf
3. AUTOSAR, "Specification of Diagnostic Communication Manager," AUTOSAR CP R23-11, Doc. ID 18, Nov. 2023. [Online]. Available: https://www.autosar.org/fileadmin/standards/R23-11/CP/AUTOSAR_CP_SWS_DiagnosticCommunicationManager.pdf
4. AUTOSAR, "Specification of CAN Transport Layer," AUTOSAR CP R23-11, Doc. ID 14, Nov. 2023. [Online]. Available: https://www.autosar.org/fileadmin/standards/R23-11/CP/AUTOSAR_CP_SWS_CANTransportLayer.pdf
5. The Linux Kernel Documentation, "ISO 15765-2 (ISO-TP)." Accessed: Dec. 20, 2026. [Online]. Available: https://docs.kernel.org/networking/iso15765-2.html
6. Volkswagen Group Electronic Research, "isotp.c: ISO 15765-2 CAN transport protocol for protocol family CAN," Linux kernel source, net/can/isotp.c. Accessed: Dec. 20, 2026. [Online]. Available: https://github.com/torvalds/linux/blob/master/net/can/isotp.c
7. AUTOSAR, "Specification of Diagnostic over IP," AUTOSAR CP R23-11, Doc. ID 418, Nov. 2023. [Online]. Available: https://www.autosar.org/fileadmin/standards/R23-11/CP/AUTOSAR_CP_SWS_DiagnosticOverIP.pdf
8. IANA, "Service Name and Transport Protocol Port Number Registry." Accessed: Dec. 20, 2026. [Online]. Available: https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml?search=13400
