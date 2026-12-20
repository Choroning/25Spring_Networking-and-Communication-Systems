# Chapter 16 — Vehicle Network Security: SecOC and Intrusion Detection

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-20

> **Learning Objectives:**
> 1. Explain which attacks are made possible by the broadcast structure of CAN, the absence of sender information, bitwise arbitration, and error handling, and classify the entry paths used in published attack studies
> 2. Explain the layers of defense in depth made of domain separation, gateway filtering, secure boot, and diagnostic access control
> 3. Explain the structure of a SecOC Secured I-PDU, the freshness value, and MAC truncation, and calculate the bytes SecOC occupies on CAN and CAN FD and the probability of a successful forgery
> 4. Explain the principles of timing-based, specification-based, fingerprinting, and learning-based intrusion detection, and evaluate the false positives and false negatives of an interval-based detector
> 5. Compare MACsec, TLS, and firewalls for automotive Ethernet by layer, and explain how the requirements of UN R155 and ISO/SAE 21434 connect to technical countermeasures

---

## Table of Contents

- [1. Threat Model of In-Vehicle Networks](#1-threat-model-of-in-vehicle-networks)
  - [1.1 Security Goals and Attacker Model](#11-security-goals-and-attacker-model)
  - [1.2 Weaknesses Inherent in the CAN Design](#12-weaknesses-inherent-in-the-can-design)
  - [1.3 Attack Surfaces and Entry Paths](#13-attack-surfaces-and-entry-paths)
  - [1.4 Published Vehicle Attack Studies](#14-published-vehicle-attack-studies)
  - [1.5 Three Types of CAN Message Attacks](#15-three-types-of-can-message-attacks)
  - [1.6 Bus-Off Attack](#16-bus-off-attack)
- [2. Defense in Depth and the Gateway](#2-defense-in-depth-and-the-gateway)
  - [2.1 Layers of Defense in Depth](#21-layers-of-defense-in-depth)
  - [2.2 Domain Separation and Central Gateway Filtering](#22-domain-separation-and-central-gateway-filtering)
  - [2.3 Secure Boot and Diagnostic Access Control](#23-secure-boot-and-diagnostic-access-control)
- [3. AUTOSAR SecOC](#3-autosar-secoc)
  - [3.1 Goals and Scope of SecOC](#31-goals-and-scope-of-secoc)
  - [3.2 Authentic I-PDU and Secured I-PDU](#32-authentic-i-pdu-and-secured-i-pdu)
  - [3.3 Authenticator Computation](#33-authenticator-computation)
  - [3.4 Freshness Value and Replay Protection](#34-freshness-value-and-replay-protection)
  - [3.5 MAC Truncation and Forgery Probability](#35-mac-truncation-and-forgery-probability)
  - [3.6 Verification and Freshness Synchronization](#36-verification-and-freshness-synchronization)
  - [3.7 SecOC Profiles](#37-secoc-profiles)
  - [3.8 Overhead on CAN and CAN FD](#38-overhead-on-can-and-can-fd)
  - [3.9 Key Management](#39-key-management)
  - [3.10 Building and Verifying a Secured I-PDU in Python](#310-building-and-verifying-a-secured-i-pdu-in-python)
  - [3.11 What SecOC Does Not Prevent](#311-what-secoc-does-not-prevent)
- [4. CAN Intrusion Detection](#4-can-intrusion-detection)
  - [4.1 Why Intrusion Detection Is Needed](#41-why-intrusion-detection-is-needed)
  - [4.2 Timing-Based Detection](#42-timing-based-detection)
  - [4.3 An Interval-Based Detector in Python](#43-an-interval-based-detector-in-python)
  - [4.4 False Positives and False Negatives](#44-false-positives-and-false-negatives)
  - [4.5 Specification-Based Detection](#45-specification-based-detection)
  - [4.6 ECU Fingerprinting and Learning-Based Detection](#46-ecu-fingerprinting-and-learning-based-detection)
  - [4.7 Response After Detection](#47-response-after-detection)
- [5. Security of Automotive Ethernet](#5-security-of-automotive-ethernet)
  - [5.1 How Ethernet Changes the Threats](#51-how-ethernet-changes-the-threats)
  - [5.2 MACsec](#52-macsec)
  - [5.3 Service Communication and TLS](#53-service-communication-and-tls)
  - [5.4 Comparing Protection by Layer and Firewalls](#54-comparing-protection-by-layer-and-firewalls)
- [6. Regulation and Cybersecurity Engineering](#6-regulation-and-cybersecurity-engineering)
  - [6.1 Threats and Mitigations in UN R155](#61-threats-and-mitigations-in-un-r155)
  - [6.2 Threat Analysis and Risk Assessment in ISO/SAE 21434](#62-threat-analysis-and-risk-assessment-in-isosae-21434)
  - [6.3 Security Operations Over the Vehicle Lifecycle](#63-security-operations-over-the-vehicle-lifecycle)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Threat Model of In-Vehicle Networks

This chapter revisits CAN and automotive Ethernet from Week 3 and Week 9 from the point of view of an attacker. It first fixes what is to be protected and what an attacker can do (the threat model), and then examines countermeasures in the order of defense in depth, SecOC, intrusion detection, Ethernet security, and regulation.

### 1.1 Security Goals and Attacker Model

The basic goals of information security are confidentiality, integrity, and availability. In in-vehicle networks two more goals become important. One is **data origin authentication**, which confirms that a message really came from the ECU it claims to come from, and the other is **freshness**, which confirms that a message is not a recorded old message sent again.

| Security Goal | Meaning in an In-Vehicle Network | Example When It Is Broken |
|:-----|:-----|:-----|
| Confidentiality | A third party cannot read message contents. | Personal information such as location or driving habits is exposed. |
| Integrity | Contents do not change in transit. | A manipulated speed value reaches the instrument cluster and controllers. |
| Data origin authentication | Only the designated sending ECU can create the message. | The infotainment unit imitates a message of the brake controller. |
| Freshness | The message was created just now. | A recorded door-unlock command is sent again later. |
| Availability | Needed messages arrive on time. | The bus is occupied or an ECU is removed from the bus, stopping a function. |

*Table 1. Security goals of in-vehicle networks*

Control messages such as braking or steering rarely need secret contents, but if they are forged or delayed, they immediately become a safety problem. In-vehicle communication security therefore handles integrity, data origin authentication, freshness, and availability before confidentiality. SecOC in Section 3 also serves the first three, and it sends message contents as they are, without encryption.

> **Definition:** An **attacker model** is the part of a security design that fixes where an attacker is assumed to have access and what the attacker is assumed to be able to do.

Cho and Shin divided compromised ECUs inside a vehicle into two kinds according to attack capability [1].

- **Weak attacker:** can stop the compromised ECU from sending certain messages or keep that ECU in listen-only mode, but cannot inject fabricated messages.
- **Strong attacker:** has full control of the compromised ECU and access to its memory. In addition to what a weak attacker can do, it can inject arbitrary messages and can read data used by security mechanisms, such as shared secret keys stored in memory.

The distinction matters when choosing countermeasures. The message authentication of Section 3 stops an attacker who does not know the key, but a strong attacker who has read the key can attach valid authentication information in the name of that ECU. Secure key storage (Section 3.9) and intrusion detection that also watches the behavior of messages that pass authentication (Section 4) are therefore both needed.

### 1.2 Weaknesses Inherent in the CAN Design

CAN was designed on the assumption that ECUs that trust each other communicate inside a closed vehicle. It therefore has many mechanisms for reliability (error detection, automatic retransmission, fault confinement) but none that stop a malicious participant. Koscher et al. analyzed a real vehicle experimentally and summarized the security weaknesses of CAN as the following four [2].

| Weakness | CAN Property That Causes It | Attack Made Possible |
|:-----|:-----|:-----|
| Broadcast nature | Every frame reaches every node on the bus, and each node selects frames with its acceptance filter (Week 3, Section 1.7). | One compromised node on the bus can eavesdrop on every message and send any message to all other nodes. |
| Fragility to denial of service | Bitwise arbitration in which a dominant bit beats a recessive bit (Week 3, Section 1.8; Week 9, Section 3.14). | Sending the highest-priority identifier continuously or holding the bus dominant blocks the transmission of other nodes. |
| No authenticator fields | A frame consists of fields such as identifier, control, data, CRC, and ACK (Week 3, Section 1.6) and has no field that indicates the sender. | Any node can send a frame with any identifier and can imitate another ECU. |
| Weak access control | The seed-key challenge-response that protects diagnostics and reprogramming uses short keys. | Exhaustive search of the key switches an ECU into reprogramming mode. |

*Table 2. Security weaknesses of CAN and the attacks they make possible*

> **Key Point:** A CAN identifier indicates only the type and priority of a message, not its sender. A receiving ECU merely believes that "a frame with identifier 0x0B0 is sent by the brake controller" and has no way to confirm it, and the message authentication of Section 3 fills this gap.

The CRC does not fill this gap. The CRC is a mechanism for detecting accidental bit errors caused by noise; its calculation method is public and it has no key. An attacker who changes data simply calculates a new CRC that matches the changed data and attaches it, and the receiver detects no CRC error.

The weakness of access control is clear in numbers. In the protocol standards of the car analyzed by Koscher et al., the seed and key for diagnostic security access were 16 bits, and ECUs were required to allow a key attempt every 10 seconds [2]. The time to try the whole key space is as follows.

$$2^{16} \times 10\ \text{s} = 655{,}360\ \text{s} \approx 7.6\ \text{days}$$

The study reported that, because several ECUs can be attacked in parallel, this value is an upper bound on the time to crack the key of every ECU in the vehicle, and that removing an ECU and power-cycling it every two key attempts cuts the time to about three and a half days [2]. The same study also confirmed that real ECUs accepted a command to disable communication and a reprogramming request that should be rejected while the vehicle is moving. It is an example of a safety rule written in a standard that gives no protection when the implementation does not follow it.

### 1.3 Attack Surfaces and Entry Paths

> **Definition:** An **attack surface** is the set of all points at which an attacker can put input into a system or interact with it.

The 2010 study by Koscher et al. assumed that the attacker already had access to the in-vehicle network. The 2011 study by Checkoway et al. removed that assumption and systematically analyzed the paths by which an outside attacker can reach the in-vehicle network [3]. The study divided the external attack surface into three classes: indirect physical access, short-range wireless access, and long-range wireless access. The table below adds direct physical access, the premise of the 2010 study, to these three.

| Class | Examples | What the Attacker Needs |
|:-----|:-----|:-----|
| Direct physical access | Connecting a device to the OBD-II port | Entering the cabin and plugging a device into the port. |
| Indirect physical access | Service tools (PassThru devices), CDs, USB, connected portable devices | Instead of going to the car, the attacker contaminates media or tools that the driver or a mechanic plugs in. |
| Short-range wireless access | Bluetooth, remote keyless entry (RKE), RFID, tire pressure monitoring (TPMS), DSRC | Coming within a wireless range of a few meters to a few hundred meters. |
| Long-range wireless access | Broadcast channels (GPS, satellite radio), addressable channels (cellular telematics) | Sending data to the vehicle from more than 1 km away, or from any distance over cellular. |

*Table 3. Classes of vehicle attack surfaces*

The OBD-II port, the typical case of direct physical access, is connected directly to the in-vehicle network for diagnostics (Week 3, Section 2.6; Week 10, Section 2.4). The analysis of connected car hacking points in Week 11, Section 2.5 shows the same picture: wireless interfaces, physical ports, and the in-vehicle network all become entry points.

```mermaid
flowchart LR
    subgraph EXT["Outside the vehicle"]
        CELL["Cellular network"]
        SR["Bluetooth, Wi-Fi"]
        MEDIA["CD, USB media"]
        TOOL["Service tool"]
    end
    subgraph CAR["Inside the vehicle"]
        TCU["Telematics unit"]
        IVI["Infotainment unit"]
        OBD["OBD-II port"]
        GW["Central gateway"]
        PT["Powertrain CAN"]
        CH["Chassis CAN"]
        BD["Body CAN"]
    end
    CELL --> TCU
    SR --> IVI
    MEDIA --> IVI
    TOOL --> OBD
    TCU --> GW
    IVI --> GW
    OBD --> GW
    GW --> PT
    GW --> CH
    GW --> BD
```

*Figure 1. Entry paths from outside the vehicle to the in-vehicle control buses*

In Figure 1, every device that faces the outside (telematics, infotainment, OBD-II) reaches the control buses through the gateway. The attacker's goal is first to take over one device that faces the outside and then to advance to a control bus using the messages that device can send. What the gateway lets through therefore becomes the first gate of defense (Section 2.2).

### 1.4 Published Vehicle Attack Studies

Three studies that changed the course of vehicle security are summarized in chronological order.

| Study | Premise | Key Result |
|:-----|:-----|:-----|
| Koscher et al. (2010) [2] | Already has access to the in-vehicle network | Controlled functions such as the instrument cluster, brakes, and engine by injecting CAN messages, and, from the low-speed bus, reprogrammed the telematics unit, which is connected to both buses, so that it sent messages onto the high-speed bus. |
| Checkoway et al. (2011) [3] | Starts from outside | Showed that code can be executed on in-vehicle ECUs through each of the paths of CDs, service tools, Bluetooth, and cellular. |
| Miller and Valasek (2015) [4] | Unaltered production vehicle, remote | Took over the head unit of a 2014 Jeep Cherokee through the cellular network and controlled physical functions with CAN messages. |

*Table 4. Representative vehicle attack studies*

Among the results of Koscher et al., the gateway bypass is especially important. The gateway was separating the buses, but once a device connected to both buses (the telematics unit) was reprogrammed, that device acted as a bridge [2]. Separating buses is not enough by itself; the devices that span several buses must themselves be protected.

The attack by Miller and Valasek shows that a remote attack consists of a chain of several stages [4].

```mermaid
flowchart LR
    A["Attacker"] -->|"Cellular network"| B["Head unit<br/>D-Bus service on port 6667"]
    B --> C["Command execution<br/>on the ARM processor<br/>(OMAP)"]
    C -->|"Internal SPI"| D["Modified firmware<br/>written to the<br/>V850 processor"]
    D --> E["Messages sent on<br/>CAN-IHS and CAN-C"]
    E --> F["Control of physical<br/>functions such as<br/>steering and braking"]
```

*Figure 2. Chain of the 2015 remote attack on the Jeep Cherokee*

The head unit (Uconnect) in Figure 2 runs its applications on the ARM processor of a Texas Instruments OMAP-DM3730 chip, and this processor has no direct access to CAN. The part connected to CAN is a Renesas V850 processor on the same board [4]. The attackers executed commands on the ARM side through a D-Bus service (port 6667) that was open on the cellular network, and then replaced the V850 firmware with a modified version so that it sent CAN messages. The researchers also pointed out that in this vehicle the steering-related ECUs were not even on a physically separate bus [4].

> **Note:** According to the disclosure timeline of this study, Chrysler released a patch on July 16, 2015, the carrier Sprint blocked traffic to port 6667 on July 24, and on the same day Chrysler voluntarily recalled 1.4 million vehicles [4]. This case, in which one remote attack led to a large recall, became part of the background of vehicle cybersecurity regulation (Section 6).

### 1.5 Three Types of CAN Message Attacks

Building on the attacker model of Section 1.1, Cho and Shin organized attacks on CAN messages into three types [1]. As an example, consider the message with identifier 0x0B0 that a legitimate ECU B sends every 10 ms.

| Type | Attacker Required | What Appears on the Bus |
|:-----|:-----|:-----|
| Fabrication | One strong attacker | Fabricated messages with the same identifier are inserted at a high frequency between legitimate messages. Receiving ECUs receive the fabricated messages more often. |
| Suspension | One weak attacker | The messages of ECU B disappear. Other ECUs that need the information (for example, a stability controller that needs the steering angle) malfunction. |
| Masquerade | One weak attacker and one strong attacker | The weak attacker stops B from sending, and from the same moment the strong attacker sends messages with the same identifier and period as B. The visible period does not change. |

*Table 5. Three types of CAN message attacks*

The three types differ in how hard they are for the intrusion detection of Section 4 to detect. Fabrication increases the message frequency and suspension removes messages, so both show up when the period is monitored. Masquerade keeps the period and identifier unchanged, so it does not show up in period monitoring and needs another method that looks at the physical characteristics of the sending ECU (Section 4.6).

### 1.6 Bus-Off Attack

The fault confinement of CAN (Week 3, Section 1.9; Week 9, Section 3.17) is a mechanism that removes a faulty node from the bus to protect the rest. Cho and Shin turned this mechanism around and demonstrated a **bus-off attack**, which makes a healthy ECU judge itself faulty and withdraw from the bus [5].

The attack message must satisfy the following three conditions with respect to the target message M [5].

1. **Identifier:** It uses the same identifier as M, so that both win arbitration and continue sending up to the data field together.
2. **Timing:** It is sent at the same time as M.
3. **Contents:** All preceding bits are the same as in M, and at one bit position M is recessive (1) while the attack message is dominant (0).

When the three conditions hold, the two nodes keep sending bits together after arbitration, and at the bit of condition 3 the victim sends recessive but reads dominant on the bus. The victim detects a bit error and increases its TEC by 8 (Week 9, Section 3.17). The attacker sent dominant and read dominant, so it has no error at this bit.

| Phase | What Happens | Change of TEC |
|:-----|:-----|:-----|
| Phase 1 | Both the victim and the attacker are error active. The victim's active error flag also breaks the attacker's frame, so both nodes see errors, both retransmit automatically, and the same collision repeats. | Both +8 per (re)transmission; after 16 (re)transmissions both reach 128 and become error passive. |
| Phase 2 | Only the victim sees errors. The passive error flag (recessive) of the error-passive victim cannot break the attacker's frame, so the attacker succeeds in sending and the victim succeeds in the following retransmission. This first happens in the 17th (re)transmission, which follows Phase 1 automatically. | At the transition the victim goes 128 → 136 → 135 and the attacker 128 → 127; after that, in each period of the target message the victim goes +8 then -1, and the attacker -1. |
| Bus off | The victim's TEC exceeds 255. | The victim is disconnected from the bus. |

*Table 6. Phases of the bus-off attack and the error counters*

The 17th (re)transmission, which moves the attack from Phase 1 to Phase 2, happens within the same chain of automatic retransmissions. In it the victim's TEC rises from 128 to 136 and becomes 135 after the successful retransmission, while the attacker drops to 127 and returns to error active [5]. After that, in Phase 2 the victim's TEC increases by 7 in each period of the target message, and right after the error in the $k$-th period it is $135 + 7(k-1) + 8 = 143 + 7(k-1)$. The smallest $k$ for which this value exceeds 255 is found as follows.

$$143 + 7(k-1) > 255 \;\Rightarrow\; k - 1 > 16 \;\Rightarrow\; k = 18$$

In other words, one attack message causes the 16 (re)transmissions of Phase 1 and the transition to Phase 2 through the automatic retransmissions of the CAN controller alone [5], and continuing the attack for 18 periods of the target message after that forces the victim ECU into bus off (the TEC is then $143 + 119 = 262$). For a message with a 10 ms period, Phase 2 takes about 0.18 seconds.

The way the attacker meets the timing of condition 2 also comes from a CAN property. Nodes that were waiting to send while the bus was busy all start sending as soon as the bus becomes idle, so if the attacker finds a message that always appears right before the target message (a preceded ID) and queues the attack message behind it, the transmission starts at the same time as the target [5].

> **Caution:** The bus-off attack does not forge message contents but exploits the error-handling rules, so it cannot be prevented by the message authentication (MAC) of Section 3 [5]. It also looks like an ordinary bit error from the outside, so it is hard to distinguish from a system fault. Detection that watches for errors repeating on the same identifier within a short time (Section 4) is needed.

---

<br>

## 2. Defense in Depth and the Gateway

### 2.1 Layers of Defense in Depth

> **Definition:** **Defense in depth** is a design principle that stacks several independent layers of countermeasures so that, when one countermeasure is breached, the next one stops or slows the attack.

Every attack in Section 1 was a chain of several stages. If a countermeasure is placed at each link of the chain, the attacker must break every link to reach the goal.

| Layer | Countermeasures | Attack Stage to Be Stopped |
|:-----|:-----|:-----|
| External interfaces | Closing unneeded services and ports, authentication and encryption of wireless communication (Section 5.3) | Remote entry (port 6667 in Figure 2) |
| Network architecture | Domain separation, filtering and firewalls in the central gateway (Section 2.2) | Spreading from a domain that faces the outside to a control domain |
| ECU platform | Secure boot, firmware signature verification, hardware security modules (Sections 2.3 and 3.9) | Firmware replacement (rewriting the V850 in Figure 2) |
| Messages | Authentication and freshness of SecOC (Section 3), MACsec and TLS for Ethernet (Section 5) | Fabrication, modification, replay |
| Monitoring and response | Intrusion detection, collection and analysis of security events (Sections 4 and 6.3) | Attacks that passed the earlier layers, availability attacks |

*Table 7. Defense in depth for vehicle networks*

### 2.2 Domain Separation and Central Gateway Filtering

As seen in Week 2, Section 1.9, the E/E architecture has changed from a function-by-function distributed structure to a domain structure and then to a structure centered on central computers. In a domain structure, domains such as infotainment, body, chassis, and powertrain are on different buses, and the central gateway forwards messages between them (Week 9, Section 2.8).

From the security point of view, the gateway is the boundary between buses. What the gateway can do is as follows.

- **Routing whitelist:** a table fixes the identifiers to be forwarded from bus A to bus B, and identifiers not in the table are discarded. If a message from the infotainment bus uses a brake control identifier, it is not forwarded.
- **Direction restriction:** information that goes out from the control domain to infotainment, such as vehicle speed, is forwarded, while in the opposite direction only strictly necessary commands are allowed.
- **Rate limiting:** an allowed period is fixed for each identifier, and messages more frequent than that are reduced or discarded so that a denial of service in one domain does not spread to another.
- **Control of the diagnostic path:** diagnostic requests from the OBD-II port pass through the gateway, and the allowed range changes with the vehicle state (for example, driving) or the result of authentication (the same as the gateway taking the diagnostic and programming interface in Week 9, Section 2.8).

> **[Computer Networks]** A routing whitelist corresponds to a stateless packet filter, which applies its rules to each packet independently. A filter that remembers the state of earlier communication, for example allowing only the response to a request that was sent, is called a stateful firewall. A vehicle gateway also uses stateful rules for communication that has state, such as a diagnostic session.

The limits of gateway filtering are also clear. First, an attack inside the same bus does not pass the gateway. Second, as in the telematics case of Section 1.4, taking over a device connected to both buses bypasses the gateway. Third, the filter looks only at identifiers, so an attack that sends bad values with an allowed identifier passes as it is. Message authentication (Section 3) and content monitoring (Section 4) are therefore added on top of filtering.

### 2.3 Secure Boot and Diagnostic Access Control

Both attacks in Section 1.4 went through a stage that changed ECU firmware. **Secure boot** is a method in which an ECU, when it starts, checks the digital signature or MAC attached to the software of the next stage and does not run it if the check fails. The verification code and key of the first stage are kept in storage that cannot be modified and serve as the root of trust. Software received by over-the-air update (Week 14, Section 3.4) has its signature checked the same way before installation. Diagnostic access control allows dangerous diagnostic functions such as reprogramming or memory writes only for authenticated tools, and the UDS SecurityAccess service (0x27) plays this role with a seed-key exchange (Chapter 15). As the 16-bit key case of Section 1.2 shows, it is meaningful only when the key length, a delay after failures, and rejection rules based on the vehicle state are provided together.

---

<br>

## 3. AUTOSAR SecOC

### 3.1 Goals and Scope of SecOC

> **Definition:** **SecOC (Secure Onboard Communication)** is the message authentication scheme for in-vehicle communication defined by AUTOSAR, which adds authentication information and freshness information to each PDU.

The AUTOSAR SecOC protocol specification states its goal as "resource-efficient and appropriate authentication mechanisms for critical data on the level of PDUs" and requires that resource consumption be as small as possible so that protection can be added to legacy systems [6]. The same specification mainly assumes symmetric MACs, because they achieve the same level of security with much shorter keys than asymmetric approaches and can be implemented compactly and efficiently in software and hardware. It is still abstracted so that asymmetric approaches (digital signatures) can also be used [6].

> **Definition:** A **MAC (message authentication code)** is a short value calculated from a message with a secret key shared by the sender and receiver; since nobody without the key can produce a valid MAC, it is used to confirm the integrity and origin of the message.

> **[Information Security]** A hash has no key, so anyone can recompute it and it does not prevent forgery; a MAC can be produced by anyone who holds the shared key; a digital signature can be produced only by the one party that holds the private key. The CAN CRC is a keyless check value like a hash, and SecOC uses MACs by default, so ECUs that share the same key cannot tell each other apart.

### 3.2 Authentic I-PDU and Secured I-PDU

> **Definition:** An **I-PDU (interaction layer PDU)** is the data unit in the AUTOSAR communication stack that collects application signals and sends them to the bus; on CAN it usually corresponds to the data field of one frame.

SecOC names the I-PDU to be protected and the protected result as follows [6].

- **Authentic I-PDU:** the original I-PDU that must be protected against unauthorized manipulation and replay attacks.
- **Secured I-PDU:** an I-PDU that adds authentication information to the Authentic I-PDU. The authentication information consists of an authenticator (usually a MAC) and, optionally, a freshness value.

```text
Secured I-PDU
+--------+-------------------+------------------+------------------+
| Header | Authentic I-PDU   | Freshness Value  | Authenticator    |
| (opt.) | (payload, plain)  | (truncated, opt.)| (truncated MAC)  |
+--------+-------------------+------------------+------------------+
```

*Figure 3. Structure of a Secured I-PDU*

In Figure 3 the Authentic I-PDU is carried as it is without encryption, so a receiving ECU can read the contents even before verification. The header is optional, and when used it indicates the length of the Authentic I-PDU in bytes [6]. The freshness value and authenticator are usually carried only in part rather than in full (truncation, Sections 3.4 and 3.5), which is why the figure says "truncated". All data that SecOC exchanges (freshness value, authenticator, data identifier, and so on) is encoded in big-endian order [6].

If space is short, the authentication information can also be sent in a separate I-PDU. The one carrying the authentication information is then called a Cryptographic I-PDU, and part of the Authentic I-PDU is repeated in the Cryptographic I-PDU as a Message Linker so that the two I-PDUs can be paired [6]. The receiving side verifies after both I-PDUs have arrived.

### 3.3 Authenticator Computation

The sending SecOC computes the authenticator from the following data [6].

$$\text{DataToAuthenticator} = \text{DataId} \,\Vert\, \text{AuthenticIPDU} \,\Vert\, \text{FreshnessValue}$$

Here $\Vert$ denotes concatenation. The role of each item is as follows.

| Item | Length | Role |
|:-----|:-----|:-----|
| Data identifier (SecOCDataId) | 16 bits | A unique number fixed for each protected I-PDU. It prevents an attack that moves the MAC of another message using the same key onto this message. |
| Authentic I-PDU | Varies by message | The content to be protected itself. If even one bit changes, the MAC changes. |
| Freshness value | Full length (for example, 64 bits) | A value that changes with every message. It makes the MAC different each time even for the same content, preventing replay. |

*Table 8. Data that goes into the authenticator computation*

It is important that the freshness value used in the computation is the full value, not the truncated part. Even if only a few low-order bits of the freshness value are carried on the bus, the MAC is computed over the full freshness value, so the receiving side must also reconstruct the full value exactly in order to verify successfully (Section 3.6).

The sending procedure is to generate the authenticator, construct the Secured I-PDU, and then increment the freshness counter [6]. In an AUTOSAR implementation the SecOC module does not perform cryptographic operations itself but calls the MAC generation and verification interfaces of the crypto service manager (CSM) [7].

> **Definition:** **CMAC (cipher-based MAC)** is a method of calculating a MAC with a block cipher such as AES, standardized by NIST SP 800-38B [8].

### 3.4 Freshness Value and Replay Protection

With a MAC alone, an attacker can record a past message that carries a valid MAC and send it again unchanged, without any key. Messages whose contents are always the same, such as a door-unlock command, are especially at risk. A **freshness value (FV)** prevents this by putting a value that changes with every message into the MAC computation.

The freshness value takes two basic forms [6]. The annex of the SWS builds four construction use cases on them: a single counter, a single timestamp, and two schemes that combine multiple counters [7].

- **Counter method:** a monotonically increasing counter that the sender increments by 1 for every message it sends. The receiver accepts only values larger than the last accepted value.
- **Timestamp method:** the synchronized time inside the vehicle is used as the freshness value. The receiver also knows the same time, so the freshness value need not be sent on the bus.

Management of the freshness value is handled by the Freshness Value Manager (FvM) outside the SecOC module, and SecOC obtains values from that manager when it creates or verifies a message [7].

With a 64-bit counter, overflow practically never happens. However, carrying 64 bits in every frame would fill the whole 8-byte data field of CAN, so only the low-order bits are carried on the bus. This is **freshness value truncation**, and SecOC carries the least significant bits (LSBs) of the freshness value up to a configured length [6].

> **Caution:** In the counter method, if the sending ECU returns its counter to the initial value after a restart, the receiver treats all later messages as old values and rejects them. Conversely, if the receiving ECU forgets the last value, it may accept a replay of old messages. The counter must persist when power is off, and a procedure to resynchronize when the values diverge is needed.

### 3.5 MAC Truncation and Forgery Probability

Like the freshness value, the MAC can also be carried in part. SecOC keeps the most significant bits (MSBs) of the MAC up to a configured length, which is called **MAC truncation** [6]. Truncation saves space but lowers the security level against forgery [6].

If an attacker who does not know the key guesses a $t$-bit MAC at random, the probability of a correct guess in one try is $2^{-t}$ [8]. The probability of succeeding at least once in $n$ tries is as follows.

$$P_{\text{forge}} = 1 - (1 - 2^{-t})^{n} \approx n \cdot 2^{-t} \quad (n \cdot 2^{-t} \ll 1)$$

| MAC Length $t$ | Probability per Try | Time to Reach the Expected Number of Tries at 100 Tries per Second |
|:-----|:-----|:-----|
| 24 bits | About $6.0 \times 10^{-8}$ | $2^{24} / 100 \approx 1.7 \times 10^{5}$ s (about 47 hours) |
| 32 bits | About $2.3 \times 10^{-10}$ | $2^{32} / 100 \approx 4.3 \times 10^{7}$ s (about 1.4 years) |
| 64 bits | About $5.4 \times 10^{-20}$ | Practically impossible |

*Table 9. MAC length and the forgery probability of random guessing*

For example, if forgery of a 24-bit MAC is attempted 100 times per second for one hour, $n = 360{,}000$, so the success probability is about $360000 \times 2^{-24} \approx 0.021$, that is, about 2%.

NIST SP 800-38B considers a MAC length of at least 64 bits sufficient against guessing attacks for most applications, and recommends that a MAC shorter than 64 bits be used only after a careful analysis of the risks, and only when the system sufficiently restricts the number of times verification can fail for a given key [8]. The same document gives the low bandwidth of a communication channel, which precludes many repeated trials, as an example of such a restriction [8]. The short MACs on CAN are justified on top of this condition.

> **Key Point:** The security of a short MAC is not determined by its length alone. Bus bandwidth limits the number of tries, the freshness value changes with every message so that a MAC guessed once cannot be reused, and verification failures are recorded as security events so that repeated tries are detected (Sections 3.6 and 4.7). A 24-bit MAC is acceptable only when these conditions hold together.

### 3.6 Verification and Freshness Synchronization

Verification on the receiving SecOC has three steps [6].

1. From the received truncated freshness value and the last freshness value it remembers, reconstruct the full freshness value that the sender must have used.
2. Concatenate the data identifier, the received Authentic I-PDU, and the reconstructed full freshness value, compute the MAC, and compare it with the received truncated MAC over the same length.
3. If they match, pass the Authentic I-PDU to the upper layer and update the freshness value. If not, discard the message.

The reconstruction rule is as follows [7]. Let $FV_{last}$ be the last accepted full freshness value and $L$ the received low-order bits.

- If the full freshness value is carried, use it as it is, but accept it only if it is larger than $FV_{last}$.
- If $L$ is larger than the low-order bits of $FV_{last}$, keep the high-order bits of $FV_{last}$ and replace the low-order bits with $L$.
- Otherwise, treat the low-order bits as having wrapped around, increase the high-order bits by 1, and then replace the low-order bits with $L$.

For example, with 8 low-order bits carried and $FV_{last} = \text{0x1FF}$, if $L = \text{0x00}$ arrives, 0x00 is not larger than 0xFF, so the high-order bits are increased from 0x1 to 0x2 and the value is reconstructed as 0x200. This rule assumes that fewer messages than one wrap of the low-order bits are lost in a row (at most 255 for 8 bits). If 256 or more are lost, the receiver reconstructs a wrong value and even legitimate messages fail verification.

When verification fails, SecOC may retry verification with the next candidate freshness values up to a configured number of attempts (SecOCAuthenticationVerifyAttempts), and it discards the message if those also fail [6]. A MAC verification failure can also be reported to the intrusion detection system manager (IdsM) as the security event SEV_SECOC_MAC_VERIFICATION_FAILED [7]. This is the link from verification failures to the intrusion detection of Section 4.

```mermaid
sequenceDiagram
    participant S as Sending ECU
    participant B as CAN bus
    participant R as Receiving ECU
    S->>S: FV = 0x1FF, compute MAC(DataId, data, FV)
    S->>B: data, FV low 8 bits 0xFF, MAC high 24 bits
    S->>S: increment FV to 0x200
    B->>R: deliver frame
    R->>R: reconstruct FV 0x1FF, recompute and compare MAC
    R->>R: accept on match, FV_last = 0x1FF
    Note over B,R: If the attacker sends the same frame again
    B->>R: data, 0xFF, same MAC
    R->>R: reconstruct FV 0x2FF, discard on MAC mismatch
```

*Figure 4. Sending, verification, and replay rejection in SecOC*

### 3.7 SecOC Profiles

The specification defines several profiles so that ECUs from different manufacturers use the same configuration [6].

| Profile | MAC Algorithm | Carried Freshness Value | Carried MAC | Remarks |
|:-----|:-----|:-----|:-----|:-----|
| 1 (24Bit-CMAC-8Bit-FV) | AES-128 CMAC | Low 8 bits | High 24 bits | The full length of the freshness value is not specified. |
| 2 (24Bit-CMAC-No-FV) | AES-128 CMAC | Not used | High 24 bits | Used only when no synchronized freshness value is established. |

*Table 10. SecOC profiles 1 and 2*

In profile 1, one byte of freshness value and three bytes of MAC add up to four bytes. Note that profile 2 has no freshness value and therefore does not prevent replay. The specification also has a profile 3 that follows the scheme of JASPAR, a Japanese automotive industry organization [6].

### 3.8 Overhead on CAN and CAN FD

The data field of a classic CAN frame is at most 8 bytes, and that of CAN FD is at most 64 bytes (Week 9, Sections 3.20-3.22). The share that the same SecOC information takes on the two buses is very different.

```text
Classic CAN, 8-byte data field, SecOC profile 1
+----+----+----+----+----+----+----+----+
| D0 | D1 | D2 | D3 | FV | M0 | M1 | M2 |
+----+----+----+----+----+----+----+----+
 payload: 4 bytes    FV: 1 byte  MAC: 3 bytes

CAN FD, 64-byte data field, 8-bit FV and 64-bit MAC
+------------------------------+----+---------------------------+
| D0 ... D54  (55 bytes)       | FV | M0 ... M7  (8 bytes)      |
+------------------------------+----+---------------------------+
```

*Figure 5. Places that SecOC occupies in CAN and CAN FD frames*

| Configuration | Data Field | SecOC Information | Remaining Application Data | SecOC Share |
|:-----|:-----|:-----|:-----|:-----|
| CAN, profile 1 | 8 bytes | FV 1 + MAC 3 = 4 bytes | 4 bytes | 50% |
| CAN FD, 8 data bytes + profile 1 | 12 bytes (DLC 9) | 4 bytes | 8 bytes | 33% |
| CAN FD, 8 data bytes + FV 1 + MAC 8 | 20 bytes (DLC 11), 3 padding bytes | 9 bytes | 8 bytes | 45% |
| CAN FD, 64 bytes + FV 1 + MAC 8 | 64 bytes (DLC 15) | 9 bytes | 55 bytes | About 14% |

*Table 11. Share of SecOC information on CAN and CAN FD*

The third row of Table 11 shows that the data length of CAN FD cannot be any value. To send 8 + 9 = 17 bytes, the smallest allowed length of at least 17, 20 bytes (DLC 11), must be used, and the remaining 3 bytes become padding (Week 9, Section 3.22). On classic CAN, adding SecOC to a message that used all 8 bytes either increases it to two frames (the Cryptographic I-PDU of Section 3.2) or requires a redesign of the signal layout. Moving to CAN FD makes room even for the 64-bit MAC that NIST recommends, so the introduction of SecOC becomes one of the reasons for the transition to CAN FD.

### 3.9 Key Management

The security of a MAC holds only while the key stays secret. Key management is the work of answering the following questions.

- **Who shares a key:** every ECU that receives a message must know the same key. The wider the group sharing a key, the more messages can be forged when only one ECU in the group is compromised. Keys are therefore divided by message group or communication pair to reduce the extent of damage.
- **Where the key is kept:** a key in ordinary memory is read out by a strong attacker (Section 1.1). It is kept in a device such as a hardware security module that never exports the key and computes the MAC internally. UN R155 also lists security controls for storing cryptographic keys (for example, the use of hardware security modules) among its mitigations [9].
- **When keys are installed and changed:** the first keys are installed in the production line, a workshop that replaces an ECU installs keys in the new ECU, and keys are changed when a leak is suspected. This process itself must go through authenticated tools and secure servers.
- **How freshness values are aligned:** in the counter method, a procedure is needed to realign the counters of the sender and receiver after restarts and message loss (the caution in Section 3.4).

> **Definition:** A **hardware security module (HSM)** is dedicated hardware that stores cryptographic keys and performs cryptographic operations; because it never exports keys from the module, keys are not exposed even if the main processor is compromised.

### 3.10 Building and Verifying a Secured I-PDU in Python

The following code builds and verifies Secured I-PDUs with the same layout as profile 1 (4 data bytes, low 8 bits of the freshness value, high 24 bits of the MAC). Profile 1 uses AES-128 CMAC, but this example uses HMAC-SHA256 instead so that it runs with the Python standard library only. Truncation, freshness value reconstruction, and replay rejection behave the same regardless of the MAC algorithm. The full length of the freshness value is set to 64 bits in the example.

```python
import hashlib
import hmac

# HMAC-SHA256 stands in for AES-128 CMAC (standard library only).
KEY = bytes.fromhex("000102030405060708090a0b0c0d0e0f")
DATA_ID = 0x0123                # SecOCDataId, 16 bits
FV_LEN, FV_TRUNC = 64, 8        # full and truncated freshness, bits
MAC_TRUNC = 24                  # truncated authenticator, bits
MASK = (1 << FV_TRUNC) - 1


def authenticator(pdu, fv):
    data = (DATA_ID.to_bytes(2, "big") + pdu
            + fv.to_bytes(FV_LEN // 8, "big"))
    tag = hmac.new(KEY, data, hashlib.sha256).digest()
    return tag[:MAC_TRUNC // 8]          # keep the MSBs


def build(pdu, fv):
    return pdu + bytes([fv & MASK]) + authenticator(pdu, fv)


class Receiver:
    def __init__(self, last_fv):
        self.last = last_fv              # last accepted full FV

    def verify(self, spdu, pdu_len):
        pdu = spdu[:pdu_len]
        rx_lsb = spdu[pdu_len]
        rx_mac = spdu[pdu_len + 1:]
        msb = self.last & ~MASK
        if rx_lsb > (self.last & MASK):
            fv = msb | rx_lsb
        else:
            fv = (msb + MASK + 1) | rx_lsb
        ok = hmac.compare_digest(authenticator(pdu, fv), rx_mac)
        if ok:
            self.last = fv
        return ok, fv


tx_fv = 0x01FD
rx = Receiver(last_fv=0x01FC)
sent = []
for speed in (60, 61, 62, 63):
    pdu = bytes([0x00, speed, 0x00, 0x00])
    spdu = build(pdu, tx_fv)
    tx_fv += 1                           # increment after building
    sent.append(spdu)
    ok, fv = rx.verify(spdu, 4)
    print(spdu.hex(" "), "FV", hex(fv), ok)

ok, fv = rx.verify(sent[2], 4)           # replay an old frame
print("replay  ", sent[2].hex(" "), "FV", hex(fv), ok)

fake = bytearray(build(bytes([0, 63, 0, 0]), tx_fv))
fake[1] = 120                            # tamper with the speed
ok, fv = rx.verify(bytes(fake), 4)
print("tampered", bytes(fake).hex(" "), "FV", hex(fv), ok)
```

The output is as follows.

```text
00 3c 00 00 fd 1d d3 a9 FV 0x1fd True
00 3d 00 00 fe 69 3b 70 FV 0x1fe True
00 3e 00 00 ff c7 da f3 FV 0x1ff True
00 3f 00 00 00 37 89 fb FV 0x200 True
replay   00 3e 00 00 ff c7 da f3 FV 0x2ff False
tampered 00 78 00 00 01 17 8f c7 FV 0x201 False
```

Reading the output line by line gives the following.

- Each frame is 8 bytes. The first 4 bytes are data (the second byte is the speed 60-63, hexadecimal 3c-3f), the fifth byte is the low 8 bits of the freshness value, and the last 3 bytes are the truncated MAC.
- The low-order bits 0x00 of the fourth frame are smaller than the previous value 0xff, so the receiver treated them as a wrap and reconstructed 0x200 (the rule of Section 3.6). The sender's actual value is also 0x200, so the MAC matches.
- If the third frame is sent again unchanged, the receiver reconstructs 0x2ff from the low-order bits 0xff. The value the sender used to compute the MAC was 0x1ff, so the MAC does not match and the frame is rejected. The attacker cannot make a MAC that matches 0x2ff without the key.
- The frame whose speed byte was changed in transit from 0x3f to 0x78 (120) has a correct freshness value, but its data differ, so the MAC does not match and it is rejected.

> **Note:** A real SecOC implementation retries with other candidate freshness values up to a configured number when verification fails (Section 3.6), and reports the failure as a security event. This example tries only one candidate. Also, comparing MACs requires a function whose running time does not depend on the contents, such as `hmac.compare_digest`, to prevent an attack that learns the MAC one byte at a time from response times.

### 3.11 What SecOC Does Not Prevent

SecOC prevents fabrication, modification, and replay by an attacker who does not know the key. However, it does not prevent the following.

| Attack | Why SecOC Cannot Prevent It | Other Countermeasure Needed |
|:-----|:-----|:-----|
| Bus occupation and the bus-off attack (Section 1.6) | It exploits the arbitration and error-handling rules, not message contents. | Monitoring of error patterns and bus load (Section 4), rate limiting in the gateway |
| Suspension attack (Section 1.5) | Not sending a message is not a subject of authentication. | Timing-based detection that watches for missing messages (Section 4.2) |
| Strong attacker with the key | It produces valid MACs with the key of the compromised ECU. | Key storage in an HSM (Section 3.9), behavior-based detection (Section 4) |
| Eavesdropping | The Authentic I-PDU is not encrypted. | Encryption for data that needs confidentiality (Section 5) |

*Table 12. Limits of SecOC and complementary countermeasures*

---

<br>

## 4. CAN Intrusion Detection

### 4.1 Why Intrusion Detection Is Needed

> **Definition:** An **intrusion detection system (IDS)** is a device or software that monitors the activity of a network or system and finds and reports activity that looks like an attack or a policy violation.

SecOC is a preventive countermeasure, and intrusion detection is a detective countermeasure that finds attacks that passed prevention and attacks that prevention cannot handle. As the table in Section 3.11 shows, suspension, bus-off, and attackers with keys cannot be handled by SecOC alone. Also, SecOC needs new ECUs and new message designs, so it is hard to apply to vehicles already on the road or to old ECUs, while intrusion detection only needs to listen to the bus and can even be added to a single gateway. UN R155 also requires the vehicle manufacturer to implement measures to detect and prevent cyber-attacks and to provide data forensic capability to enable analysis of attacks [9].

CAN intrusion detection is divided by what it looks at as follows.

| Method | What It Looks At | Attacks It Finds Well | Weaknesses |
|:-----|:-----|:-----|:-----|
| Timing-based (Section 4.2) | Arrival interval and frequency per identifier | Fabrication, suspension, bus occupation | Aperiodic messages, masquerade |
| Specification-based (Section 4.5) | Ranges in the DBC definition, allowed identifiers, protocol rules | Values and identifiers outside the definition | Attacks that use values inside the definition |
| Sending ECU fingerprint (Section 4.6) | Physical characteristics such as clock skew and voltage waveform | Masquerade | Changes of characteristics with temperature and aging |
| Learning-based (Section 4.6) | Time patterns of payloads and signals | Combinations of values that differ from normal | Obtaining training data, managing false positives, explainability |

*Table 13. Comparison of CAN intrusion detection methods*

### 4.2 Timing-Based Detection

Most CAN messages in a vehicle repeat at a fixed period. For example, wheel speed or steering angle is sent every 10 ms or 20 ms. This regularity becomes a clue for detection.

- **Fabrication:** when fabricated messages are inserted between legitimate ones, the arrival interval of the identifier becomes much shorter than the period, and the number of messages in a given time increases.
- **Suspension:** when messages do not arrive, the interval becomes much longer than the period.
- **Bus occupation:** when high-priority messages take over the bus, the intervals of other identifiers all grow and the bus load soars.

The simplest interval-based rule fixes a normal interval range $[\,T_{low}, T_{high}\,]$ for each identifier and raises an alarm when the interval $\Delta t$ from the previous message falls outside the range.

$$\text{alarm} \iff \Delta t < T_{low} \;\text{or}\; \Delta t > T_{high}$$

A wide range reduces alarms caused by normal jitter but misses attacks, and a narrow range catches attacks well but raises alarms even on normal jitter. As seen in Week 9, jitter on CAN grows as the bus load rises (messages that lost arbitration wait longer), so the range must be set from real driving data of the vehicle.

### 4.3 An Interval-Based Detector in Python

The following code creates a normal log of 60 arrivals of identifier 0x0B0 with a 10 ms period and jitter with a standard deviation of 0.2 ms, then applies rules with three ranges to logs containing four kinds of attacks. Alarms in the normal log are false positives, and an alarm in an attack log that did not occur in the normal log counts as a detection.

```python
import random

random.seed(7)
PERIOD = 10.0                       # ms, nominal period of ID 0x0B0
JITTER = 0.2                        # ms, standard deviation


def legit_times(n):
    t, out = 0.0, []
    for _ in range(n):
        t += PERIOD + random.gauss(0, JITTER)
        out.append(t)
    return out


def alarms(log, low, high):
    found = []
    for prev, cur in zip(log, log[1:]):
        gap = cur - prev
        if not low <= gap <= high:
            found.append((round(cur, 1), round(gap, 1)))
    return found


base = legit_times(60)
traces = {
    "fabrication": sorted(base + [203.0, 204.5]),
    "midpoint": sorted(base + [(base[19] + base[20]) / 2]),
    "suspension": [t for t in base if not 400 < t < 440],
    "masquerade": base[:29]
                  + [base[28] + PERIOD * k for k in range(1, 31)],
}
rules = {"loose": (5.0, 15.0), "medium": (8.0, 12.0),
         "tight": (9.7, 10.3)}
for name, rule in rules.items():
    normal = alarms(base, *rule)
    print(f"{name}: {len(normal)} false alarms in 59 gaps")
    for kind, log in traces.items():
        new = [a for a in alarms(log, *rule) if a not in normal]
        print(f"  {kind:11} {new}")
```

The four attack logs are as follows.

- **fabrication:** inserts two fabricated messages at 203.0 ms and 204.5 ms.
- **midpoint:** inserts one fabricated message exactly halfway between the 20th and 21st legitimate messages.
- **suspension:** deletes the legitimate messages between 400 ms and 440 ms.
- **masquerade:** legitimate sending stops after the 29th message, and the attacker sends with the same identifier exactly every 10 ms.

The output is as follows. Each pair in parentheses is the arrival time of the message that raised the alarm and its interval from the previous message (ms).

```text
loose: 0 false alarms in 59 gaps
  fabrication [(203.0, 3.5), (204.5, 1.5)]
  midpoint    []
  suspension  [(449.6, 49.7)]
  masquerade  []
medium: 0 false alarms in 59 gaps
  fabrication [(203.0, 3.5), (204.5, 1.5), (209.5, 5.0)]
  midpoint    [(204.5, 5.0), (209.5, 5.0)]
  suspension  [(449.6, 49.7)]
  masquerade  []
tight: 5 false alarms in 59 gaps
  fabrication [(203.0, 3.5), (204.5, 1.5), (209.5, 5.0)]
  midpoint    [(204.5, 5.0), (209.5, 5.0)]
  suspension  [(449.6, 49.7)]
  masquerade  []
```

### 4.4 False Positives and False Negatives

> **Definition:** A **false positive** is judging normal activity to be an attack, and a **false negative** is judging an attack to be normal.

The results of Section 4.3 in terms of false positives and false negatives are as follows.

| Rule (Normal Range) | False Positives | False Negatives | Interpretation |
|:-----|:-----|:-----|:-----|
| loose (5-15 ms) | 0/59 | midpoint, masquerade | The midpoint injection, which splits the interval into halves of about 5.0 ms, falls inside the bounds and is missed. |
| medium (8-12 ms) | 0/59 | masquerade | It also catches the midpoint injection, and at this jitter level it has no false positives. |
| tight (9.7-10.3 ms) | 5/59 (about 8.5%) | masquerade | Its detection ability is the same as medium, but it raises alarms on normal jitter. |

*Table 14. False positives and false negatives of interval-based rules*

Three things can be read from this. First, if the range is widened, the attacker can inject so as to fit inside it. The midpoint injection split the interval exactly in half and sat right on the bound of the loose rule. Second, if the range is narrowed, false positives increase quickly. A false positive rate of 8.5% looks small, but for an identifier that arrives 100 times per second, $360000 \times 0.085 \approx 30{,}600$ alarms would sound in one hour, so it cannot be used in practice. Third, no range finds the masquerade attack. When the attacker sends with the same identifier at the same period, no trace is left in the intervals.

The interval rule also does not tell whether the message that raised the alarm is fabricated. Under the medium rule, the alarm at 209.5 ms was raised not on a fabricated message but on the legitimate message that came after it. The rule knows only that the interval was broken, not which message is fake, and the response stage (Section 4.7) must take this into account.

> **[Machine Learning]** Attacks are rare and normal messages are extremely numerous, so the precision of a detector (the share of real attacks among alarms) depends heavily on the false positive rate. If there are millions of normal messages per attack, even a 0.1% false positive rate makes most alarms false. This is called the base rate fallacy, and it is the reason vehicle intrusion detection must keep its false positive rate extremely low.

### 4.5 Specification-Based Detection

Specification-based detection does not learn "normal" from data but takes it from design documents. On CAN, the DBC file (Week 10, Section 2.8) is that document. A DBC defines, for each identifier, the message length, the position and length of signals, Factor and Offset, and the minimum and maximum (Week 10, Sections 2.9-2.11), so rules such as the following can be made directly.

- **Allowed identifiers:** raise an alarm when an identifier not defined for this bus appears.
- **Length:** raise an alarm when the DLC differs from the defined message length.
- **Range:** raise an alarm when the physical value converted from the raw value with Factor and Offset falls outside the defined minimum and maximum.
- **Rate of change:** raise an alarm on a physically impossible change (for example, the vehicle speed changing by 50 km/h within 10 ms). This rule is not in the DBC but comes from the physical characteristics of the vehicle.
- **Protocol rules:** raise an alarm when a diagnostic request arrives while driving, or when a reprogramming request arrives without a diagnostic session.

For example, the signal longitudinal_acceleration in Week 10, Section 2.8 is defined as 16 bits, Factor 0.01, Offset -10.23, and range -10.23 to 10.23 m/s². The meaningful raw values are 0 to 2046, so the range rule raises an alarm when a raw value is larger than 2046. The raw value 17313 seen in Week 10, Section 2.10 converts to 162.9 m/s² and is caught by this rule. In that example the cause was a mismatched definition, but the range rule raises the same alarm whether the cause is a configuration error or an attack.

Specification-based detection has the advantages of almost no false positives and clear reasons for alarms. However, if the attacker sends values inside the defined range (for example, sending 80 km/h when the real speed is 50 km/h), it does not find them. It is therefore used together with timing-based and learning-based detection.

### 4.6 ECU Fingerprinting and Learning-Based Detection

To find a masquerade attack, it is necessary to confirm "from which ECU" a message came using clues outside the message. CIDS (clock-based IDS) by Cho and Shin uses as a fingerprint the **clock skew** that arises from the tiny frequency differences of the crystal oscillator in each ECU [1]. Observing the arrival intervals of periodic messages over a long time reveals, as a constant slope, how much faster or slower the clock of the sending ECU is than that of the receiver, and when the sending ECU changes in a masquerade attack, this slope changes. The study found changes in the slope with recursive least squares (RLS) estimation and a cumulative sum (CUSUM) test, and reported a false positive rate of 0.055% [1]. The same study's analysis showed that existing IDSs that monitor message frequency find fabrication and suspension but not masquerade [1].

The masquerade log of Section 4.3 is exactly this case. The attacker in the example sent exactly every 10.0 ms, but real ECU clocks are each slightly fast or slow. Even if the mean interval looks the same, the accumulated offset over a long time reveals a different ECU.

Learning-based detection builds a model of signal values and time patterns from normal driving data and judges data that deviate strongly from the model to be anomalous. For example, vehicle speed, wheel speed, and engine speed are related to each other, so a case in which only the vehicle speed changes suddenly while the wheel speed stays the same can be found. It finds the "false values inside the range" that specification-based detection misses by using relations to other signals. However, false positives arise in normal situations absent from the training data (new driving conditions, changes after a software update), the reasons for alarms are hard to explain, and it must run on the limited computing resources of an ECU.

### 4.7 Response After Detection

Detection is meaningful only when it leads to a response. In AUTOSAR, basic software modules such as SecOC report security events to the intrusion detection system manager (IdsM), and SecOC defines events to report MAC verification failure (SEV_SECOC_MAC_VERIFICATION_FAILED) and failure to obtain a freshness value (SEV_SECOC_FRESHNESS_NOT_AVAILABLE) [7]. The collected events are processed in the following stages.

```mermaid
flowchart LR
    S["Sensors<br/>SecOC, gateway,<br/>CAN IDS"] --> M["In-vehicle<br/>event management<br/>(IdsM)"]
    M --> L["In-vehicle response<br/>logging, function limits,<br/>safe mode"]
    M -->|"Telematics"| C["Off-board<br/>security operations<br/>(VSOC)"]
    C --> U["After analysis<br/>software update,<br/>rule update"]
    U -->|"OTA"| S
```

*Figure 6. Event flow of vehicle intrusion detection*

The in-vehicle response in Figure 6 must be cautious. As seen in Section 4.4, alarms include false positives and it is unclear which message is fake, so turning off braking or steering on a single alarm would itself be a denial of service. The usual arrangement is therefore that the vehicle responds only by logging and limiting auxiliary functions, while the judgment is made by an off-board vehicle security operation center (VSOC) that collects data from many vehicles. The results of the analysis are fed back to vehicles through over-the-air updates (Week 14, Section 3.4).

---

<br>

## 5. Security of Automotive Ethernet

### 5.1 How Ethernet Changes the Threats

Automotive Ethernet connects nodes one to one around switches rather than on a bus (Week 9, Section 2.12). This structure has both advantages and disadvantages for security.

- **Advantage:** a switch sends a frame only to the port of its destination address, so one node cannot eavesdrop on every frame as on CAN. Allowed addresses and VLANs can also be set per port on the switch to separate domains.
- **Disadvantage:** with IP, TCP, UDP, and the service protocols on top of them (SOME/IP in Chapter 15), the attack techniques of ordinary IT networks (address spoofing, port scanning, attacks on service vulnerabilities) come into the vehicle unchanged. The remote attack of Section 1.4 also started from an IP service of the head unit.

Automotive Ethernet therefore takes security protocols proven in ordinary networks and uses them layer by layer. The representative ones are MACsec at layer 2 and TLS above the transport layer.

### 5.2 MACsec

> **Definition:** **MACsec (IEEE 802.1AE)** is a layer 2 security standard that provides confidentiality, integrity, and origin authentication of data for each Ethernet frame [10].

IEEE 802.1AE defines MAC security as providing connectionless user data confidentiality, data integrity, and data origin authenticity [10]. The MACsec frame (MPDU) defined by 802.1AE adds to an ordinary Ethernet frame a security tag (SecTAG), which begins with the MACsec EtherType, and an integrity check value (ICV), a message authentication code at the end of the frame [11].

```text
Ethernet frame protected by MACsec
+-----+-----+--------+---------------------------+-----+-----+
| DA  | SA  | SecTAG | Secure Data               | ICV | FCS |
|     |     |        | (EtherType + payload,     |     |     |
|     |     |        |  encrypted or plain)      |     |     |
+-----+-----+--------+---------------------------+-----+-----+
```

*Figure 7. An Ethernet frame protected by MACsec*

The main concepts of MACsec are as follows [11], [12].

- **Secure channels and connectivity associations:** each station sends frames on its own transmit secure channel (SC), and the secure channels of the participating stations together form a secure connectivity association (CA). Each frame is assigned to a security association (SA) within a channel and is protected with the key of that SA (SAK, secure association key).
- **Packet number (PN):** a number that increases with each frame; it protects against replay attacks and makes the initialization vector of the encryption and authentication algorithms unique. It plays the same role as the freshness value of SecOC.
- **Cipher suites:** the default is GCM-AES-128, and GCM-AES-256 with a 256-bit key was added later. There are also XPN suites that extend the packet number to 64 bits.
- **Key management:** it is outside the scope of 802.1AE and is specified by the MACsec Key Agreement protocol (MKA) of IEEE 802.1X.

MACsec operates at layer 2, so its protection covers one link. When a frame passes a switch, the switch checks it and protects it again on the next link, so the switch must also be trusted. In return, it protects frames that do not use IP (for example, time synchronization or AVB streams) the same way, and in hardware it can process traffic at line rate.

### 5.3 Service Communication and TLS

> **Definition:** **TLS (Transport Layer Security)** is a protocol that creates a channel with guaranteed confidentiality and integrity between two applications; in the handshake the parties authenticate and agree on session keys, and the data is then protected with those keys.

The latest specification of TLS 1.3 is RFC 9846, published in July 2026, which obsoletes RFC 8446 from 2018 [13]. In vehicles, TLS is used for service communication running over IP. SOME/IP service communication and IP-based diagnostics (DoIP) in Chapter 15 run over TCP or UDP, so TLS can be placed on top of them, and over UDP the datagram variant DTLS is used. For communication with the outside of the vehicle (telematics and servers, OTA servers), TLS is effectively the default.

> **[Computer Networks]** TLS sits between the transport layer (Week 5, Section 2.6) and the application layer (Week 5, Section 2.7) of the five TCP/IP layers (Week 5, Section 2.1). It does not protect the TCP and IP headers, so port numbers and addresses remain visible and only the application data is protected by encryption and authentication. MACsec, by contrast, protects the whole content of the frame including the IP header at layer 2.

The advantage of TLS is that it protects end to end between the two communicating applications. The switches and routers in between need not be trusted. The disadvantages are that the handshake that sets up a connection includes public key operations and takes time, and that a system for issuing, renewing, and revoking certificates is needed. It is heavy for control messages with periods of a few milliseconds and suits long-lived service connections.

### 5.4 Comparing Protection by Layer and Firewalls

| Item | SecOC | MACsec | TLS |
|:-----|:-----|:-----|:-----|
| Operating layer | PDU (upper part of the communication stack) | Layer 2 (Ethernet frame) | Above the transport layer |
| Applicable buses | CAN, CAN FD, FlexRay, Ethernet | Ethernet | IP networks |
| Protection scope | From sending ECU to receiving ECU | One link | End to end between two applications |
| Confidentiality | None by default | Optional | Yes |
| Replay protection | Freshness value | Packet number | Record sequence number |
| Keys | Symmetric keys (pre-distributed) | Symmetric keys (agreed through 802.1X) | Session keys agreed by a public key handshake |
| Suitable targets | Short-period control messages | Whole backbone links, non-IP traffic | Service connections, off-board communication |

*Table 15. Comparison of SecOC, MACsec, and TLS*

The three are not substitutes for one another but are used together, divided by layer. For example, control messages in a CAN domain are protected by SecOC, the Ethernet backbone between domain controllers by MACsec, and the link between telematics and servers by TLS.

Ethernet gateways and switches also use firewall rules by layer. At layer 2 they fix allowed MAC addresses and VLANs per port, at layers 3 and 4 allowed IP addresses and port numbers, and at the service layer allowed services and methods. The attack of Section 1.4 began because port 6667 of the head unit was reachable from outside the vehicle, and that path closed when the carrier blocked traffic to the port [4]. The principle of keeping the ports of devices that face the outside closed by default and opening only what is needed is the first firewall rule.

---

<br>

## 6. Regulation and Cybersecurity Engineering

### 6.1 Threats and Mitigations in UN R155

UN R155, seen in Week 14, Section 3.5, requires a vehicle manufacturer to have a cyber security management system (CSMS) and to show that the system has been applied to each vehicle type. The regulation defines a CSMS as a systematic risk-based approach defining organisational processes, responsibilities, and governance [9]. The part directly connected to the technical countermeasures of this chapter is Annex 5 of the regulation. Annex 5 presents a list of threats together with a list of mitigations, and the correspondence of threats and mitigations for communication channels is as follows [9].

| Threat in Annex 5 | Mitigation (Number and Gist) | Technique in This Chapter |
|:-----|:-----|:-----|
| 4. Spoofing of messages or data received by the vehicle | M10 (4.1): the vehicle verifies the authenticity and integrity of messages it receives. M11 (4.2, Sybil attack): security controls for storing cryptographic keys (for example, hardware security modules) | SecOC (Section 3), MACsec and TLS (Section 5), HSM (Section 3.9) |
| 6.3 Replay attack (for example, attacking a gateway to downgrade ECU software) | (checking message freshness) | Freshness value (Section 3.4), secure boot and version checks (Section 2.3) |
| 8. Denial of service via communication channels | M13: measures to detect and recover from a denial of service attack are employed. | Gateway rate limiting (Section 2.2), timing-based detection (Section 4.2) |
| 11.1 Malicious internal (for example, CAN) messages | M15: measures to detect malicious internal messages or activity are considered. | CAN intrusion detection (Section 4) |
| 11.3 Malicious diagnostic messages | (control of diagnostic access) | Control of the diagnostic path in the gateway (Section 2.2), SecurityAccess (Section 2.3) |

*Table 16. Communication channel threats in Annex 5 of UN R155 and the techniques of this chapter*

The entries in parentheses in Table 16 mark threats for which the regulation's mitigation table gives no numbered mitigation; a suitable technique from this chapter has been filled in instead. The regulation's threat list also gives a denial of service by flooding a CAN bus with messages as an example [9]. The regulation further requires, for the vehicle type, measures to detect and prevent cyber-attacks, measures to support the manufacturer's monitoring capability, and data forensic capability to enable analysis of attacks (paragraph 7.3.7) [9]. The event flow and security operations of Section 4.7 answer this requirement.

> **[Information Security]** The "verification of authenticity and integrity" in M10 is implemented by the MACs or digital signatures of Section 3.1, and the "protection of confidential data transmitted to or from the vehicle" in M12 by encryption [9]. The distinction that security requirements say "what" to protect while protocols and algorithms fix "how" to protect it is the basis for reading the regulation.

### 6.2 Threat Analysis and Risk Assessment in ISO/SAE 21434

ISO/SAE 21434 (Week 14, Section 3.5) is the standard that fixes the process of vehicle cybersecurity engineering, and its central activity is **threat analysis and risk assessment (TARA)**. According to literature that describes the standard, TARA consists of the following six activities [14].

> **Definition:** **TARA (threat analysis and risk assessment)** is an analysis procedure that identifies the assets to be protected, evaluates the impact and feasibility of scenarios that threaten those assets, and determines a risk value.

1. **Asset identification:** find assets such as ECUs, sensors, actuators, applications, and communication data, and the damage scenarios when an asset is compromised.
2. **Threat scenario identification:** find the causes by which a security property of an asset (for example, the integrity of a brake message) can be broken.
3. **Impact rating:** rate damage scenarios in the four categories of safety, financial, operational, and privacy, on the four levels of severe, major, moderate, and negligible.
4. **Attack path analysis:** find the paths that lead to a threat scenario with a top-down method such as attack trees or a bottom-up method that starts from vulnerabilities.
5. **Attack feasibility rating:** rate each attack path on the four levels of high, medium, low, and very low.
6. **Risk value determination:** combine impact and feasibility to determine an integer risk value from 1 (minimum) to 5 (maximum).

Putting the content of this chapter into a TARA gives the following. If the asset is "the integrity of the brake request message", the threat scenario is "an attacker who has taken over the infotainment unit forges a brake request", and the attack path is "Bluetooth, Wi-Fi, infotainment unit, gateway, chassis CAN" from Figure 1. The impact is severe in the safety category, and the feasibility would be rated high without gateway filtering and SecOC and low with both. If the risk value is at an unacceptable level, countermeasures are added and the evaluation is repeated.

> **Note:** Week 14, Section 3.5 explains the relationship in which R155 fixes "what must be managed" and ISO/SAE 21434 fixes "how it is carried out as engineering". The TARA of this section is the starting point of that "how", and the results of a TARA become the grounds for design decisions in this chapter such as the scope of SecOC, the MAC length, and intrusion detection rules.

### 6.3 Security Operations Over the Vehicle Lifecycle

Vehicle security does not end at release. A vehicle stays on the road for more than ten years, and new vulnerabilities and attack techniques keep appearing during that time. Security operations over the lifecycle continue as follows.

- **Development:** evaluate risks with a TARA and put countermeasures (SecOC, gateway rules, secure boot) into the design.
- **Production:** install keys in ECUs securely (Section 3.9) and lock debug ports.
- **Operation:** monitor attacks and anomalies with intrusion detection and security operations (Section 4.7).
- **Response and update:** fix newly found vulnerabilities with software updates. UN R156 and the software update management system (SUMS) cover this process (Week 14, Section 3.6).
- **Disposal:** erase keys and personal information when a vehicle or ECU is disposed of.

In the case of Section 1.4, the patch, the carrier's port block, and the recall followed within a few weeks as a response made before this operating process was established by regulation. Today, this whole process must be in place in advance as part of the CSMS for a vehicle to receive type approval.

---

<br>

## Concept Applications

| Situation | Concept to Connect and Reason |
|:-----|:-----|
| You want to keep a compromised infotainment unit from forging brake messages. | **Gateway whitelist and SecOC.** The gateway blocks brake identifiers coming over from the infotainment bus, and SecOC also rejects fabrication within the same bus through MAC verification. |
| You are worried about an attack that records a door-unlock command and sends it again. | **Freshness value.** A counter or timestamp goes into the MAC computation, so when the same frame is sent again, the receiver verifies it with a different freshness value and rejects it. |
| SecOC must be applied to a classic CAN message that uses all 8 bytes. | **Moving to CAN FD or a Cryptographic I-PDU.** Even profile 1 needs 4 bytes, so move to a 12-byte CAN FD frame or send the authentication information in a separate I-PDU. |
| A healthy ECU suddenly went bus off while driving, and bit errors repeated on the same identifier. | **Bus-off attack.** It may be an attack that induces errors by overlapping a dominant bit with the same identifier at the same time; a MAC cannot stop it, so error pattern monitoring is needed. |
| The steering angle value looks wrong although the timing-based IDS raised no alarm. | **Masquerade attack and learning-based detection.** A masquerade attack that sends with the same identifier and period leaves no trace in the intervals, so detection that looks at clock skew fingerprints or relations between signals is needed. |
| You want to protect the whole Ethernet backbone between domain controllers regardless of whether traffic uses IP. | **MACsec.** It works per frame at layer 2, so it protects non-IP traffic too, and in hardware it can reach line rate. |

*Table 17. Concepts to connect in each situation*

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| The CAN CRC detects an attacker changing data. | **F.** The CRC is a keyless check value with a public calculation method, so the attacker recalculates a CRC that matches the changed data and attaches it. |
| The SecOC MAC is computed over the full freshness value, not the few low-order bits carried on the bus. | **T.** The receiver must therefore reconstruct the full value from the low-order bits and the remembered last value in order to verify. |
| Applying SecOC also prevents the bus-off attack. | **F.** The bus-off attack exploits the error-handling rules rather than message contents, so a MAC cannot prevent it. |
| A timing-based IDS has difficulty finding a masquerade attack. | **T.** A masquerade attack keeps the identifier and period the same as normal, leaving no trace in the arrival intervals. |
| MACsec protects end to end between two applications like TLS. | **F.** MACsec protects per link at layer 2, and the frame is checked and protected again at every switch it passes. |
| SecOC profile 2 does not prevent replay attacks. | **T.** Profile 2 does not use a freshness value, so when the same frame is sent again, the MAC still matches. |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Security goals | In-vehicle communication handles integrity, data origin authentication, freshness, and availability before confidentiality. |
| Attacker model | A weak attacker can only stop transmissions, while a strong attacker injects arbitrary messages and also reads keys in memory. |
| Weaknesses of CAN | The broadcast nature, denial of service through arbitration, the absence of sender and authenticator fields, and weak seed-key access control make attacks possible. |
| Attack paths | Through direct physical, indirect physical, short-range wireless, and long-range wireless paths, the attacker takes over a device that faces the outside and then advances over the gateway to the control buses. |
| Attack types | Fabrication increases the frequency, suspension removes messages, and masquerade swaps the sender while keeping the same identifier and period. |
| Bus-off attack | It raises the victim's TEC by overlapping a dominant bit with the same identifier and timing, and one attack message causes the 16 (re)transmissions of Phase 1 and the transition to Phase 2, after which 18 periods of the target message bring bus off. |
| Defense in depth | Independent countermeasures are placed in several layers: external interfaces, network architecture, ECU platform, messages, and monitoring and response. |
| Gateway | Routing whitelists, direction and rate limits, and control of the diagnostic path stop spreading between domains, but do not stop attacks within one bus or bad values with allowed identifiers. |
| SecOC | It computes a MAC over the data identifier, the Authentic I-PDU, and the full freshness value, and appends the truncated freshness value and MAC to make a Secured I-PDU. |
| Freshness value | It changes with every message through a counter or synchronized time to prevent replay, and the receiver reconstructs the full value from the low-order bits and the last value. |
| MAC truncation | The guessing success probability of a $t$-bit MAC is $2^{-t}$, and a 24-bit MAC is acceptable together with bandwidth limits, freshness, and failure monitoring. |
| CAN and CAN FD | Profile 1 occupies 4 of the 8 CAN bytes, while CAN FD has room for a 64-bit MAC. |
| Key management | Narrow the group sharing each key, store keys in an HSM, and provide procedures for installing and changing keys in production, service, and after leaks. |
| Intrusion detection | Timing-based, specification-based, clock skew fingerprint, and learning-based methods find different attacks, and the false positive rate must be kept extremely low. |
| Response after detection | Security events are collected in the IdsM, the vehicle logs and limits functions, and a security operation center analyzes and updates through OTA. |
| Ethernet security | MACsec protects per link at layer 2, TLS protects end to end between applications above the transport layer, and firewall rules are set per layer. |
| UN R155 | Annex 5 connects threats such as spoofing, replay, denial of service, and malicious internal messages to mitigations such as M10, M13, and M15. |
| TARA | The six activities of asset identification, threat scenarios, impact, attack paths, feasibility, and risk value determine the need for and strength of countermeasures. |

---

<br>

## Self-Check Questions

1. **Weakness of CAN:** Explain why a receiving ECU cannot confirm the sender even though a CAN frame has an identifier, and state why the CRC does not solve this problem.

   <details>
   <summary>Answer</summary>

   A CAN identifier indicates only the type and priority of a message, not the sending node, and the frame has no field for a sender address or authentication information. Any node can send a frame with any identifier, so the receiving ECU only believes the sender from the identifier without confirming it. The CRC is a keyless check value for detecting accidental errors caused by noise, so when an attacker recalculates a CRC that matches the changed data and attaches it, the receiver detects no error.

   </details>

2. **Exhaustive search of seed-key:** The key for diagnostic security access is 16 bits, and the ECU allows only one key attempt every 10 seconds. Find the maximum time to try the whole key space, and state two ways to shorten this time.

   <details>
   <summary>Answer</summary>

   $2^{16} \times 10 = 655{,}360$ seconds, about 7.6 days. Attacking several ECUs in parallel reduces the time for the whole vehicle to the time for one ECU, and removing an ECU and power-cycling it to reset the delay reduces the time for one ECU as well. Countermeasures are to lengthen the key, increase the delay after each failure, and add rules that reject requests depending on the vehicle state.

   </details>

3. **Bus-off attack calculation:** In the automatic retransmission that moves the attack from Phase 1 to Phase 2, the victim's TEC goes 128 → 136 → 135, and in Phase 2 it changes by +8 then -1 in each period of the target message. Find the period of Phase 2 in which bus off occurs. If the period of the target message is 20 ms, about how many seconds does Phase 2 take?

   <details>
   <summary>Answer</summary>

   Right after the error in the $k$-th period, the TEC is $135 + 7(k-1) + 8 = 143 + 7(k-1)$. The bus-off condition is TEC > 255, so $7(k-1) > 112$, that is, $k - 1 > 16$, and the smallest integer is $k = 18$. The TEC is then $143 + 119 = 262$. With a 20 ms period, Phase 2 takes about $18 \times 20 = 360$ ms, about 0.36 seconds.

   </details>

4. **Secured I-PDU layout:** Find the number of bytes left for application data when SecOC profile 1 is applied to a classic 8-byte CAN frame. If the same message originally used all 8 data bytes, find the minimum data field length and the DLC value needed when moving it to CAN FD.

   <details>
   <summary>Answer</summary>

   Profile 1 carries the low 8 bits of the freshness value (1 byte) and the high 24 bits of the MAC (3 bytes), so it needs 4 bytes, and $8 - 4 = 4$ bytes remain for application data. Adding 4 bytes to 8 data bytes gives 12 bytes, and 12 bytes is one of the allowed CAN FD lengths, so a 12-byte data field with DLC 9 is used (Week 9, Section 3.22).

   </details>

5. **Freshness value reconstruction:** In a system that carries only the low 8 bits of the freshness value, the last full value accepted by the receiver is 0x3A7F. Find the full value reconstructed when the low-order bits received are (a) 0x80 and (b) 0x10. What must have happened for situation (b) to occur legitimately?

   <details>
   <summary>Answer</summary>

   (a) 0x80 is larger than the low-order bits 0x7F of the last value, so the high-order bits 0x3A are kept and the value is reconstructed as 0x3A80. (b) 0x10 is not larger than 0x7F, so it is treated as a wrap, the high-order bits are increased to 0x3B, and the value is reconstructed as 0x3B10. If (b) is legitimate, the sender's counter sent 144 messages from 0x3A80 to 0x3B0F and the receiver received none of them. If 256 or more are lost, the reconstruction is wrong and even legitimate messages fail verification.

   </details>

6. **MAC length and forgery probability:** An attacker tries random forgeries of a 24-bit MAC 50 times per second for 10 hours. Approximate the probability of succeeding at least once, and explain what happens if the MAC is lengthened to 64 bits.

   <details>
   <summary>Answer</summary>

   The number of tries is $n = 50 \times 36000 = 1{,}800{,}000$, and the success probability is about $n \times 2^{-24} = 1800000 / 16777216 \approx 0.107$, about 11% (the exact value $1 - (1 - 2^{-24})^{n}$ is about 10.2%). With a 64-bit MAC, $n \times 2^{-64} \approx 9.8 \times 10^{-14}$, practically zero. In a real vehicle, however, so many verification failures should be reported as security events so that the attack is detected first, and this is the condition under which short MACs can be used.

   </details>

7. **Interval-based detection:** Explain why the loose rule (5-15 ms) in the example of Section 4.3 missed the midpoint attack. State the problem that arises when the range is narrowed to 9.7-10.3 ms, and why no range finds the masquerade attack.

   <details>
   <summary>Answer</summary>

   Inserting a fabricated message exactly halfway between two legitimate messages splits the interval into two of about 5.0 ms each, and these values were above the lower bound of 5 ms of the loose rule, so no alarm sounded. Narrowing to 9.7-10.3 ms produces false positives in 5 of the 59 intervals from normal jitter with a standard deviation of 0.2 ms alone. In the masquerade attack, the attacker sends with the same identifier at the same 10 ms period, so the intervals do not change, and a rule that looks only at intervals cannot find it regardless of the range. A physical fingerprint of the sending ECU, such as clock skew, must be examined.

   </details>

8. **Specification-based detection:** A signal is defined as 16 bits, Factor 0.01, Offset -10.23, and range -10.23 to 10.23. Find the range of raw values for which the range rule raises no alarm, and give an example of an attack this rule cannot find.

   <details>
   <summary>Answer</summary>

   For the physical value $y = 0.01x - 10.23$ to satisfy $-10.23 \le y \le 10.23$, $0 \le x \le 2046$ is required. Raw values from 2047 to 65535 raise an alarm. However, if the attacker sends a value inside this range, for example the raw value 1523 corresponding to 5 m/s² when the real acceleration is 0, the range rule does not find it. Learning-based detection that looks at relations to other signals, or SecOC, is needed.

   </details>

9. **Protection by layer:** Choose a suitable protection method for each of the following and give the reason: communication between the vehicle's telematics unit and the manufacturer's server, the Ethernet backbone between domain controllers, and brake messages on the chassis CAN.

   <details>
   <summary>Answer</summary>

   TLS suits the link between telematics and the server. It crosses several networks outside the vehicle, so end-to-end protection that does not trust intermediate equipment and certificate-based mutual authentication are needed. MACsec suits the Ethernet backbone. It operates at layer 2, protects even non-IP traffic per link, and reaches line rate in hardware. SecOC suits brake messages on the chassis CAN. CAN has no Ethernet frames, and SecOC adds authentication and freshness to short-period messages with small overhead.

   </details>

10. **Connecting UN R155 and techniques:** State which techniques of this chapter can implement the mitigations M10, M13, and M15 of Annex 5 of UN R155, and explain why SecOC alone cannot satisfy all three.

    <details>
    <summary>Answer</summary>

    M10 (verification of the authenticity and integrity of received messages) is implemented by SecOC, MACsec, and TLS; M13 (detection of and recovery from denial of service) by gateway rate limiting and timing-based detection; and M15 (detection of malicious internal messages and activity) by CAN intrusion detection. SecOC only prevents fabrication and replay by attackers who do not know the key, so it does not handle denial of service such as bus occupation or bus-off, or malicious messages with valid MACs sent by a compromised ECU that holds the key.

    </details>

---

<br>

## References

1. K.-T. Cho and K. G. Shin, "Fingerprinting electronic control units for vehicle intrusion detection," in *Proc. 25th USENIX Security Symposium*, Austin, TX, USA, Aug. 2016, pp. 911-927. https://www.usenix.org/conference/usenixsecurity16/technical-sessions/presentation/cho
2. K. Koscher et al., "Experimental security analysis of a modern automobile," in *Proc. 2010 IEEE Symposium on Security and Privacy*, Oakland, CA, USA, May 2010. https://www.autosec.org/pubs/cars-oakland2010.pdf
3. S. Checkoway et al., "Comprehensive experimental analyses of automotive attack surfaces," in *Proc. 20th USENIX Security Symposium (USENIX Security 11)*, San Francisco, CA, USA, Aug. 8-12, 2011. https://www.usenix.org/conference/usenix-security-11/comprehensive-experimental-analyses-automotive-attack-surfaces
4. C. Miller and C. Valasek, "Remote exploitation of an unaltered passenger vehicle," white paper, Aug. 2015. https://illmatics.com/Remote%20Car%20Hacking.pdf
5. K.-T. Cho and K. G. Shin, "Error handling of in-vehicle networks makes them vulnerable," in *Proc. 2016 ACM SIGSAC Conference on Computer and Communications Security (CCS)*, Vienna, Austria, Oct. 2016, doi: 10.1145/2976749.2978302. https://rtcl.eecs.umich.edu/rtclweb/assets/publications/2016/ktcho_busoff_CCS_16.pdf
6. AUTOSAR, *Specification of Secure Onboard Communication Protocol*, Document ID 969, AUTOSAR FO R23-11, Nov. 2023. https://www.autosar.org/fileadmin/standards/R23-11/FO/AUTOSAR_FO_PRS_SecOcProtocol.pdf
7. AUTOSAR, *Specification of Secure Onboard Communication*, Document ID 654, AUTOSAR CP R23-11, Nov. 2023. https://www.autosar.org/fileadmin/standards/R23-11/CP/AUTOSAR_CP_SWS_SecureOnboardCommunication.pdf
8. M. Dworkin, *Recommendation for Block Cipher Modes of Operation: The CMAC Mode for Authentication*, NIST Special Publication 800-38B, May 2005 (updated Oct. 2016), doi: 10.6028/NIST.SP.800-38B. https://csrc.nist.gov/pubs/sp/800/38/b/upd1/final
9. UN Regulation No. 155, *Uniform provisions concerning the approval of vehicles with regards to cyber security and cyber security management system*, Official Journal of the European Union, OJ L 2025/5, Jan. 2025. https://eur-lex.europa.eu/eli/reg/2025/5/oj/eng
10. IEEE 802.1 Working Group, "802.1AE-2018: MAC Security (MACsec, Revision of 802.1AE-2006)," IEEE 802.1 Security Task Group. https://1.ieee802.org/security/802-1ae-2018/
11. M. Seaman, "Media Access Control (MAC) Security - Amendment: MAC privacy protection," IEEE 802.1 individual contribution new-seaman-mac-privacy-0519-v00, May 18, 2019. https://www.ieee802.org/1/files/public/docs2019/new-seaman-mac-privacy-0519-v00.pdf
12. IEEE 802.1 Working Group, "802.1AE: MAC Security (MACsec)," IEEE 802.1 Security Task Group. https://1.ieee802.org/security/802-1ae/
13. E. Rescorla, "The Transport Layer Security (TLS) Protocol Version 1.3," RFC 9846, Jul. 2026. https://www.rfc-editor.org/rfc/rfc9846
14. M. Abouelnaga and C. Jakobs, "Security risk analysis methodologies for automotive systems," arXiv:2307.02261, Jul. 2023. https://arxiv.org/abs/2307.02261
