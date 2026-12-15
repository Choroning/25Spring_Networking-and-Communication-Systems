# Week 11 Lecture — Overview and Applications of Connected Automated Driving, and V2X Messages

[Repository Guide](../../README.md) | [English](Concepts_Lecture.md) | [한국어](Concepts_Lecture.ko.md)

> **Last Updated:** 2026-12-16

> **Learning Objectives:**
> 1. Explain the relationships among smart cars, connected cars, automated vehicles, CAVs, ITS, and C-ITS, and compare the Day phases of the European C2C-CC with the cooperation classes of the US SAE J3216
> 2. Explain the composition and communication requirements of connected automated driving applications such as Korean C-ITS services, truck platooning, and remote driving
> 3. Explain the classification of connected car services and the issues of HMI and security
> 4. Compare the strengths and weaknesses of onboard sensor-based and V2X-based object recognition, and explain with position error figures why the two are fused
> 5. Explain where V2X messages sit in the protocol stack and the three exchange methods: information broadcast, localized data exchange, and cloud-based exchange
> 6. Explain the purpose, key fields, and transmission timing of major SAE J2735 messages such as BSM, SPaT, MAP, and PVD, and convert integer field values into physical quantities

---

## Table of Contents

- [1. Overview and Technical Classification of Connected Automated Driving](#1-overview-and-technical-classification-of-connected-automated-driving)
  - [1.1 Terminology of Connected Automated Driving](#11-terminology-of-connected-automated-driving)
  - [1.2 Technical Classification by the European C2C-CC](#12-technical-classification-by-the-european-c2c-cc)
  - [1.3 Cooperation Classes of the US SAE J3216](#13-cooperation-classes-of-the-us-sae-j3216)
  - [1.4 C-ITS Services in Korea](#14-c-its-services-in-korea)
  - [1.5 The Automotive Industry and the ITS Industry](#15-the-automotive-industry-and-the-its-industry)
  - [1.6 Definition and Traditional Classification of ITS](#16-definition-and-traditional-classification-of-its)
  - [1.7 Cooperative Intelligent Transport Systems (C-ITS)](#17-cooperative-intelligent-transport-systems-c-its)
  - [1.8 The Need for V2X from a Safety Perspective](#18-the-need-for-v2x-from-a-safety-perspective)
  - [1.9 The Need for Connected Automated Driving](#19-the-need-for-connected-automated-driving)
  - [1.10 ISO Truck Platooning Systems](#110-iso-truck-platooning-systems)
  - [1.11 Platooning Cases](#111-platooning-cases)
  - [1.12 ADAS Packages of Major Automakers](#112-adas-packages-of-major-automakers)
  - [1.13 Component Configuration by Automation Level](#113-component-configuration-by-automation-level)
  - [1.14 Remote Driving](#114-remote-driving)
- [2. Applications and Characteristics of Connected Automated Driving](#2-applications-and-characteristics-of-connected-automated-driving)
  - [2.1 Telematics](#21-telematics)
  - [2.2 Connected Cars and Smart Cars](#22-connected-cars-and-smart-cars)
  - [2.3 Classification of Connected Car Services](#23-classification-of-connected-car-services)
  - [2.4 Connected Car HMI](#24-connected-car-hmi)
  - [2.5 Connected Car Security](#25-connected-car-security)
  - [2.6 Classification of Vehicle Safety Systems and Autonomous Shuttles](#26-classification-of-vehicle-safety-systems-and-autonomous-shuttles)
  - [2.7 Autonomous Driving Based on Onboard Sensors](#27-autonomous-driving-based-on-onboard-sensors)
  - [2.8 Connected Automated Driving Services: Safety and Convenience](#28-connected-automated-driving-services-safety-and-convenience)
  - [2.9 Sensor-Based and V2X-Based Object Recognition](#29-sensor-based-and-v2x-based-object-recognition)
  - [2.10 Accuracy of Fusion-Based Relative Positioning](#210-accuracy-of-fusion-based-relative-positioning)
  - [2.11 Comparison of US and EU V2V and V2I Standards](#211-comparison-of-us-and-eu-v2v-and-v2i-standards)
  - [2.12 Cooperative Driving Phases and Services of the European C2C-CC](#212-cooperative-driving-phases-and-services-of-the-european-c2c-cc)
- [3. V2X Messages for Connected Automated Vehicles](#3-v2x-messages-for-connected-automated-vehicles)
  - [3.1 From Sensor-Based Autonomous Driving to Connected Automation](#31-from-sensor-based-autonomous-driving-to-connected-automation)
  - [3.2 Feature Examples of SAE J3216 Cooperative Driving Automation](#32-feature-examples-of-sae-j3216-cooperative-driving-automation)
  - [3.3 Position of V2X Messages in the Protocol Stack](#33-position-of-v2x-messages-in-the-protocol-stack)
  - [3.4 Message Exchange Methods of Connected Vehicles](#34-message-exchange-methods-of-connected-vehicles)
  - [3.5 Connected Vehicle Message Standards: US, Europe, and Korea](#35-connected-vehicle-message-standards-us-europe-and-korea)
  - [3.6 SAE J2735 Message List](#36-sae-j2735-message-list)
  - [3.7 Basic Safety Message (BSM)](#37-basic-safety-message-bsm)
  - [3.8 Probe Vehicle Data (PVD)](#38-probe-vehicle-data-pvd)
  - [3.9 Signal Phase and Timing (SPaT) and Map Data (MAP)](#39-signal-phase-and-timing-spat-and-map-data-map)
  - [3.10 Laws on Remote Management](#310-laws-on-remote-management)
- [Concept Applications](#concept-applications)
- [Summary](#summary)
- [Self-Check Questions](#self-check-questions)
- [References](#references)

---

<br>

## 1. Overview and Technical Classification of Connected Automated Driving

### 1.1 Terminology of Connected Automated Driving

The literature on connected automated driving uses several terms that look alike. Figure 1 shows as sets how these terms overlap.

![Figure 1. Relationships among terms related to connected automated driving](../../images/Week11_11-1_p03.png)

*Figure 1. Relationships among terms related to connected automated driving*

> **Definition:** A **smart car** is the broadest concept, covering vehicles equipped with advanced sensors, electronic control, and information and communication technology to improve safety and convenience.

> **Definition:** An **automated vehicle** is a vehicle in which a system performs part or all of the driving task.

> **Definition:** A **connected car** is a vehicle that exchanges data with external networks, other vehicles, and road infrastructure through communication.

Automated driving and connected functions are independent of each other, so a vehicle may have only one of them, and a vehicle that has both is given a name of its own.

> **Definition:** A **connected automated vehicle (CAV)** is a vehicle that has both automated driving and connected functions.

In Figure 1, the smart car set contains most of the automated vehicle and connected car sets, and the CAV lies where automated vehicles and connected cars overlap. The ITS set on the right is the program of making the whole transportation system intelligent, and **C-ITS (Cooperative ITS)** inside it is a cooperative transportation system in which vehicles and infrastructure share information in real time. Because the CAV also overlaps C-ITS, connected automated driving sits where vehicle technology and transportation system technology meet. ITS and C-ITS are defined in detail in Sections 1.6 and 1.7.

> **Note:** The levels of driving automation (Levels 0-5) and the definition of the driving task are covered in Week 2. The **dynamic driving task (DDT)** means all the real-time operations of steering, accelerating, and decelerating the vehicle and of monitoring and responding to the surrounding environment [1].

### 1.2 Technical Classification by the European C2C-CC

> **Definition:** The **CAR 2 CAR Communication Consortium (C2C-CC)** is a consortium formed by European vehicle manufacturers, suppliers, and research organizations to standardize and deploy vehicle-to-vehicle communication and C-ITS.

The C2C-CC classifies connected automated driving technologies by two criteria. The first criterion is time measured relative to a crash.

![Figure 2. Roles of safety technologies and communication methods in the time phases before and after a crash](../../images/Week11_11-1_p04.png)

*Figure 2. Roles of safety technologies and communication methods in the time phases before and after a crash*

The horizontal axis of Figure 2 is time, and the star in the middle is the moment of the crash. Before the crash is the domain of **preventive and active safety**, and after the crash is the domain of **passive safety**. The pre-crash period is divided again into three phases, and the crash probability grows toward the right.

| Period | Phase | Content | Example applications |
|:-----|:-----|:-----|:-----|
| Before the crash | Information | Information that supports foresighted driving | Traffic information, road conditions, traffic efficiency |
| Before the crash | Support | Warning and assistance systems | Hazard warning, lane merging, traffic adaptive cruise control |
| Before the crash | Intervention | Active vehicle control | Stop sign violation response, emergency braking |
| After the crash | Safety systems | Occupant protection | Restraint systems, airbags, materials that absorb crash energy |
| After the crash | Rescue systems and services | Rescue after the accident | Clearing the way for emergency vehicles, eCall |

*Table 1. Safety technologies in each phase before and after a crash*

The curves at the bottom of Figure 2 show how useful each communication method is in each phase. **Car-to-car communication** plays its largest role in the support and intervention phases, when a crash is imminent, because nearby vehicles must then exchange information with short latency. **Cellular communication** plays a large role in the information phase, which gathers wide-area information, and in the eCall phase, which contacts a rescue center after the accident. In other words, the suitable communication method depends on the time remaining before a crash.

The second criterion is the maturity of the technology. Europe deploys C-ITS services step by step, dividing them into Day 1, Day 2, and Day 3+ [2].

| Item | Day 1: awareness driving | Day 2: sensing driving | Day 3+: cooperative driving |
|:-----|:-----|:-----|:-----|
| Use cases | Warning applications (e.g., collision avoidance), information from infrastructure (e.g., road and intersection signage) | Advanced warnings, protection of vulnerable road users (VRUs) (pedestrians, two-wheelers, infrastructure support), semi-automated driving (cooperative emergency brake assistance, cooperative ACC), cooperation with traffic light controllers | Cooperative automated driving (CACC strings, cooperative lane merging), cooperation with infrastructure for automated driving (intersection crossing, assisted transition of control) |
| Communication services | CAM, DENM (status, dynamics, notifications), SPAT/MAP, IVI (static and dynamic signage) | Extended CAM and DENM (two-wheelers, ASIL qualifiers), CPM (detected objects), RTCMEM (position corrections), SREM and SSEM (priority and preemption) | Extended CAM (supported automation level, planned maneuvers and routes), extended IVI (signage for automated driving), MCM and extensions (planned and desired trajectories, infrastructure support), VAM (dedicated VRU awareness) |
| Supporting functions | Security support (use of the EU CCMS) | Functional safety support (certification of ASIL qualifiers for transmitted data), misbehavior detection, improved positioning (GNSS corrections from infrastructure) | Automated coordination (objective matching, automated driving coordination rules) |

*Table 2. Use cases, communication services, and supporting functions in the C2C-CC Day 1, Day 2, and Day 3+ phases*

From left to right, Table 2 progresses from disseminating risk information to coordinated automation. The items that improve are trustworthiness (functional safety), accuracy (position and time), and timeliness (update frequency), and the final goals are accident-free road transport and optimal traffic flow.

> **Definition:** A **vulnerable road user (VRU)** is a road user who has no vehicle body for protection, such as a pedestrian, a cyclist, or a rider of a powered two-wheeler (PTW).

> **Definition:** **CACC (cooperative adaptive cruise control)** adds vehicle-to-vehicle communication to ACC, which keeps the gap to the preceding vehicle with radar, so that shorter and more stable gaps can be kept.

The supporting-functions row of Table 2 deals with the means that let a receiver trust the messages it receives. Its two pillars are security, which guarantees that a message has not been forged, and functional safety, which guarantees the safety of the function that produced the message.

> **Definition:** The **EU CCMS** is the European Union's security credential management system that issues and manages the certificates used to sign European C-ITS messages.

> **Definition:** **ASIL (automotive safety integrity level)** is the safety integrity level (A-D) defined by ISO 26262, the functional safety standard for road vehicles.

The European messages in Table 2 are as follows. European standards append M (for message) to the message name (the SPAT message is SPATEM).

| Message | Name | Content | Standard |
|:-----|:-----|:-----|:-----|
| CAM | Cooperative Awareness Message | Periodically announces the vehicle's status such as position, speed, and heading. | ETSI EN 302 637-2 [3] |
| DENM | Decentralized Environmental Notification Message | Announces an event such as an accident, a traffic jam, or a road hazard when it occurs. | ETSI EN 302 637-3 [4] |
| CPM | Collective Perception Message | Shares the surrounding objects detected by the sender's own sensors. | ETSI TS 103 324 [5] |
| VAM | VRU Awareness Message | Announces the position and motion of a VRU. | ETSI TS 103 300-3 [6] |
| SPATEM, MAPEM, IVIM, SREM, SSEM, RTCMEM | Signal Phase and Timing, Map, In-Vehicle Information, Signal Request, Signal Status, RTCM corrections | Announce signal phases and intersection geometry, road sign information, requests for signal priority and their status, and corrections to satellite navigation (GNSS) positions. | ETSI TS 103 301 [7] |
| MCM | Maneuver Coordination Message | Shares planned trajectories and coordinates maneuvers. | Under standardization as of the 2021 roadmap [2] |

*Table 3. Types of European C-ITS messages*

> **Note:** A CAM is generated according to the vehicle's motion rather than at a fixed period. A new CAM is generated when, compared with the previous CAM, the heading has changed by more than 4°, the position by more than 4 m, or the speed by more than 0.5 m/s, and the generation interval is at least 100 ms and at most 1,000 ms [3]. A fast-moving vehicle therefore sends up to 10 CAMs per second, and a stationary vehicle sends 1 CAM per second. The US BSM is covered in Section 3.7.

### 1.3 Cooperation Classes of the US SAE J3216

In SAE J3216, SAE International defines **cooperative driving automation (CDA)** and divides the ways in which a vehicle cooperates with other vehicles or infrastructure into four classes (Class A-D) [8]. Whereas the levels of driving automation (Levels 0-5) describe how much of the driving task the vehicle takes on by itself, the cooperation classes describe what it exchanges with other parties. The two classifications are independent criteria, so they are combined into a matrix as in Table 4.

> **Definition:** An **automated driving system (ADS)** performs the entire driving task at Levels 3-5.

> **Definition:** A **cooperative ADS (C-ADS)** is an ADS with CDA features.

> **Definition:** A **traffic control device (TCD)** is a traffic safety facility such as a traffic light, a sign, or a road marking.

| Cooperation class | Example at Level 0 (no automation) | Level 1 (driver assistance: longitudinal or lateral control) | Level 2 (partial automation: longitudinal and lateral control) | Levels 3-5 (ADS) |
|:-----|:-----|:-----|:-----|:-----|
| No cooperative automation | Signage, TCD | The driver completes the driving task and supervises the feature's performance in real time. | The driver completes the driving task and supervises the feature's performance in real time. | The ADS performs the complete driving task under defined conditions (fallback performance varies between levels). |
| Class A: status-sharing ("Here I am and what I see") | Brake lights, traffic signal | Limited cooperation: a human drives, supervises the CDA features, and may intervene at any time. Sensing capabilities may be limited compared with a C-ADS. | Same as Level 1. | The C-ADS has full authority to decide actions. Situational awareness extends beyond its onboard sensing, and surrounding road users and road operators become more aware of the C-ADS state. |
| Class B: intent-sharing ("This is what I plan to do") | Turn signal, merge | Limited cooperation: only longitudinal or lateral intent is shared, and the human may override it. | Limited cooperation: both longitudinal and lateral intent are shared, and the human may override them. | The C-ADS has full authority. Knowing others' plans increases the reliability of prediction. |
| Class C: agreement-seeking ("Let's do this together") | Hand signals, merge | Not applicable | Not applicable | The C-ADS has full authority. It suggests or accepts actions to attain mutual goals with surrounding road users and road operators. |
| Class D: prescriptive ("I will do as directed") | Hand signals, lane assignment by police | Not applicable | Not applicable | The C-ADS has full authority, except in very specific circumstances in which it is designed to accept and adhere to prescriptive communication. |

*Table 4. Relationship between the SAE J3216 cooperation classes and the levels of automation*

Classes C and D are "Not applicable" at Levels 1 and 2 in Table 4 because, when a human drives, the system cannot guarantee that an agreed or directed action will be carried out. Concrete feature examples of each class are covered in Section 3.2.

> **Key Point:** The European Day phases classify services by when they are deployed, and the US Classes A-D classify cooperation by its depth. Both classifications point in the same direction: from sharing status (awareness), through sharing intent (sensing and sharing plans), to agreement and coordination (cooperative driving).

### 1.4 C-ITS Services in Korea

The existing services that the Korean Ministry of Land, Infrastructure and Transport (MOLIT) provides through C-ITS are the following 15 [9]. In each service, a roadside unit (RSU) or an on-board unit (OBU) delivers the information, and a warning is shown on the terminal screen in the vehicle.

![Figure 3. Concept diagrams and terminal screens of location-based vehicle data collection, location-based traffic information, and smart tolling services](../../images/Week11_11-1_p07.png)

*Figure 3. Concept diagrams and terminal screens of location-based vehicle data collection, location-based traffic information, and smart tolling services*

| No. | Service | Content |
|:-----|:-----|:-----|
| 1 | Location-based vehicle data collection | Collects the vehicle's position and status, such as speed and hard acceleration, in real time. |
| 2 | Location-based traffic information | Provides traffic flow, travel time, and incident information tailored to each vehicle's position (e.g., comparing route travel times of 10 and 5 minutes). |
| 3 | Smart toll collection (WAVE-based tolling) | Settles tolls electronically without slowing down or stopping. |
| 4 | Road hazard section information | Detects fallen objects and wrong-way vehicles in hazardous sections such as sharp curves with roadside detectors and warns drivers. |
| 5 | Road surface and weather information | Detects obstacles such as local fog, icing, and water films with sensors and provides cautionary driving information. |
| 6 | Driving support in road work zones | Prevents accidents caused by road work such as construction and cleaning. |
| 7 | Intersection signal violation warning | Provides the signal phase information of the intersection and warns of the risk of running a red light. |
| 8 | Right-turn safety support | Warns of conflicts with vehicles approaching the intersection that the driver has not noticed while turning right. |
| 9 | Bus operation management | Provides bus operating situations such as departing with doors open. |
| 10 | Yellow bus (school bus) operation guidance | When a school bus stops, sends its position and whether children are boarding or alighting to the vehicles behind. |
| 11 | Speed control in school zones and silver zones | Provides school zone and senior zone information and speed limits to approaching vehicles. |
| 12 | Pedestrian collision warning | Detects pedestrians and cyclists on crosswalks and warns entering vehicles. |
| 13 | Vehicle rear-end collision prevention support | Sends the speed of the vehicle ahead and its accidents, sudden stops, and hard decelerations to the vehicles behind. |
| 14 | Emergency vehicle approach warning | Sends the driving situation of emergency vehicles such as fire trucks and ambulances to the vehicles ahead. |
| 15 | Vehicle emergency warning | When a vehicle breaks down or crashes, the driver sends hazard information with a button in the vehicle. |

*Table 5. The 15 C-ITS services of MOLIT*

> **Definition:** A **signal phase** is the state of a signal that gives the right of way to vehicles or pedestrians in a particular direction at an intersection (green, yellow, red, and so on) and its sequence.

> **Definition:** A **roadside unit (RSU)** is a device installed at the roadside that communicates with vehicles. Roadside equipment (RSE) is used with the same meaning as RSU.

> **Definition:** An **on-board unit (OBU)** is a communication terminal installed in a vehicle.

Most services in Table 5 show on the terminal screen the distance to the event (e.g., 300 m), the speed limit, and the vehicle's speed together. How the services were operated in actual pilot projects is covered in Week 12.

### 1.5 The Automotive Industry and the ITS Industry

Connected automated driving is a technology built jointly by the automotive industry and the ITS industry, but the two industries differ greatly in size. Material from the Korea Automotive Technology Institute (KATECH) put the Korean automotive industry at about 250 trillion won per year and the ITS industry at about 1 trillion won per year [10]. Because the automotive industry is far larger, it needs many workers at every stage of research and development, mass production, and manufacturing.

![Figure 4. Cost decision ratio and cost incurrence ratio over the product life cycle, and the annual sizes of the automotive and ITS industries](../../images/Week11_11-1_p12.png)

*Figure 4. Cost decision ratio and cost incurrence ratio over the product life cycle, and the annual sizes of the automotive and ITS industries*

The graph in Figure 4 shows how two ratios accumulate over the life cycle of vehicle development (concept, design, testing, production preparation, production). The **cost decision ratio** is the share of the total cost that has been decided by that point, and the **cost incurrence ratio** is the share that has actually been spent. By the end of the design stage, about 85% of the cost is already decided, yet only about 5% has been spent. Cost reduction is therefore most effective in the design and development stages, and connected components such as communication modules likewise need their structure and specifications settled well in the design stage to lower mass production costs.

### 1.6 Definition and Traditional Classification of ITS

> **Definition:** **Intelligent Transport Systems (ITS)** are informatization programs in the transportation sector that apply advanced electronics, information, and communication technologies to the components of the existing transportation system, such as roads, vehicles, and signal systems, to raise the efficiency of the whole transportation system.

ITS is part of everyday life. Electronic toll collection on expressways, traffic information on variable message signs, arrival information at bus stops, and speed enforcement cameras are all ITS services. ITS in Korea is divided into five areas.

| Area | Name | Example services |
|:-----|:-----|:-----|
| ATMS | Advanced Traffic Management Systems | Real-time traffic control, incident management, automated traffic enforcement, automatic toll collection, heavy vehicle management |
| ATIS | Advanced Traveler Information Systems | Optimal route guidance, integrated travel information, traffic information provision |
| APTS | Advanced Public Transportation Systems | Public transportation information, public transportation management |
| CVO | Commercial Vehicle Operations | Hazardous materials vehicle management, freight vehicle management |
| AVHS | Advanced Vehicle and Highway Systems | Advanced highway systems, advanced vehicle systems |

*Table 6. The five areas of ITS in Korea and their services*

In the early technical classification of ITS, vehicle technology belonged to the advanced vehicle systems under AVHS, and ADAS was one of its subtechnologies.

> **Definition:** An **advanced driver assistance system (ADAS)** is a system that assists the driver's perception, judgment, and operation, such as adaptive cruise control, lane departure warning, and emergency braking.

### 1.7 Cooperative Intelligent Transport Systems (C-ITS)

In the 2010s, ITS evolved into C-ITS. Figure 5 compares the two concepts.

![Figure 5. Comparison of the concepts of ITS and C-ITS](../../images/Week11_11-1_p15.png)

*Figure 5. Comparison of the concepts of ITS and C-ITS*

| Item | ITS | C-ITS |
|:-----|:-----|:-----|
| Target | Transportation system (vehicles, signal systems, roads) | Smart cars and roadside infrastructure |
| Core technology | Electronics, information, and communication technologies | Real-time information sharing |
| Goal | Traffic efficiency and user convenience | Traffic safety, efficiency, and user convenience |
| Information flow | Mostly collected by infrastructure, processed at a center, and provided one way through signs or navigation | Exchanged immediately in both directions between vehicles and between vehicles and infrastructure |

*Table 7. Comparison of ITS and C-ITS*

Conventional ITS collects and processes traffic information with detectors and centers and provides it on a scale of minutes, so it helps efficiency and convenience but is hard to use for accident prevention, which requires a response within seconds. C-ITS makes safety services possible because vehicles and infrastructure exchange information in real time.

![Figure 6. C-ITS services based on V2V and V2I](../../images/Week11_11-1_p16.png)

*Figure 6. C-ITS services based on V2V and V2I*

The left side of Figure 6 shows V2V services: a vehicle involved in an accident ahead sends a "Warning: Accident at (x, y)" message to the vehicle behind, which relays it to the next vehicle. Examples of V2V services are intersection collision warning, cooperative forward collision warning, emergency electronic brake lights, and blind spot warning. The right side shows V2I services: RSUs upload congestion information from vehicles ("Traffic Update: Congestion at (x, y)") to a traffic operation center (TOC), which sends congestion warnings and detours back through other RSUs. All of these services work only when V2X communication is reliable.

### 1.8 The Need for V2X from a Safety Perspective

![Figure 7. Concept of the reduction in traffic accidents as safety technologies advance](../../images/Week11_11-1_p17.png)

*Figure 7. Concept of the reduction in traffic accidents as safety technologies advance*

Figure 7, taken from an automaker's data, stacks the percentage reduction in traffic accidents by safety technology from 2000 to a future year (20XX). The top band is the contribution of **passive safety**, technologies such as airbags and seat belts that reduce harm after a crash has occurred. The middle band is the contribution of **active safety**, vehicle-only technologies such as ABS, electronic stability control, and emergency braking that prevent the crash itself. These two alone cannot reach a reduction of -100%, and what fills the remainder (the red band) is **road-vehicle cooperative safety systems**, that is, V2X-based safety systems. The lesson of the figure is that approaching the goal of "Toward zero accidents" at the bottom of the graph requires learning through communication about hazards that a vehicle cannot see by itself.

From this perspective, Japan ran the government-led **Advanced Safety Vehicle (ASV)** project in five-year phases from fiscal year 1991 [11]. Phase 1 (fiscal years 1991-1995) examined technical feasibility, Phase 2 (1996-2000) prepared the conditions for practical use, and Phase 3 (2001-2005) promoted deployment and developed new technologies, and the project continued through Phase 6 (2016-2020).

### 1.9 The Need for Connected Automated Driving

Combining wireless communication with automated vehicles yields reliable wide-area information both within and beyond the line of sight of the sensors, raises object recognition rates by fusing data that complement existing sensors, provides convenience and safety services to occupants, and widens the ripple effects into related industries such as automobiles, the Internet, communications, and infrastructure. These four effects and the distinction between safety services (latency-oriented) and convenience services (throughput-oriented) were covered in Week 1, Section 3.4, and are revisited with examples in Section 2.8.

### 1.10 ISO Truck Platooning Systems

> **Definition:** **Platooning** is a technology in which several vehicles, linked by vehicle-to-vehicle communication, drive as one group while keeping short gaps. The following vehicles enter the aerodynamic shadow of the vehicle ahead to save fuel, road capacity increases, and driver fatigue decreases.

WG14 under the ISO technical committee for intelligent transport systems (ISO TC204) standardized truck platooning systems (TPS), and the result is ISO 4272 [12]. Figure 8 shows the overall architecture of a TPS.

![Figure 8. Overall architecture of a truck platooning system](../../images/Week11_11-1_p21.png)

*Figure 8. Overall architecture of a truck platooning system*

The whole dashed box in Figure 8 is the **platooning control system (PCS)**. The platoon in stable state on the left consists of a leading vehicle (LV), following vehicles (FV), and a trailing vehicle (TV), connected to each other by V2V, shown as red arrows. The green triangles between vehicles denote the CACC status, and the pink triangles denote ACC, cruise control (CC), or manual driving. The potential following vehicles (PFV) on the right enter the platoon by forming, joining, or merging (form/join/merge) or leave it by dissolving, leaving, or splitting (dissolve/leave/split). The **back office (BO)** at the top is a control server that communicates with the vehicles over V2I or V2N. Control in the stable state is handled by the **platooning maneuver control function (PMCF)**, and transitions between states by the **platooning operation control function (POCF)**.

| Abbr. | Term | Definition |
|:-----|:-----|:-----|
| LV | Leading vehicle | The head vehicle of the platoon. The LV driver manages and supervises FVs and PFVs through V2V and decides on forming, joining, leaving, splitting, and dissolving the platoon. |
| FV | Following vehicle | A vehicle running behind the LV and connected by V2V. Its longitudinal motion is controlled by CACC, and lateral control such as lane keeping assistance (LKAS) may also be applied. |
| TV | Trailing vehicle | The last vehicle among the FVs. |
| OV | Other vehicle | A vehicle that does not participate in the platoon but may affect it, for example by emergency braking or cutting in. |
| PFV | Potential following vehicle | A vehicle that is not in a platoon but can become an FV by joining or forming one. |

*Table 8. Vehicle terms related to platooning*

![Figure 9. Vehicle control events handled by the PMCF in the stable state](../../images/Week11_11-1_p23.png)

*Figure 9. Vehicle control events handled by the PMCF in the stable state*

The PMCF is the vehicle control function that manages the events occurring in a platoon in the stable state. As in Figure 9, it handles longitudinal control in stop and go, including emergency braking (keeping the gap to an ordinary vehicle ahead of the platoon with ACC and the gaps within the platoon with CACC), passing merge points, lateral control (lane keeping), lane changes, and switching to a safe state on failure, and it widens or restores gaps when another vehicle cuts into the platoon (cut-in), leaves it (cut-out), or passes across it (cut-through).

![Figure 10. Transitions from forming to dissolving a platoon handled by the POCF](../../images/Week11_11-1_p24.png)

*Figure 10. Transitions from forming to dissolving a platoon handled by the POCF*

The POCF is the control function that manages the modes and transitions of a platoon from forming to dissolving. The six transitions in Figure 10 are form (two vehicles create a new platoon), join (one vehicle attaches to the rear of an existing platoon), merge (two platoons become one), leave (one vehicle exits the platoon), split (one platoon divides into two), and dissolve (the whole platoon is released). In this function, **V2V is mandatory and I2V is optional**, because platoon vehicles must communicate directly with each other, whereas the infrastructure only provides additional information such as merge coordination.

> **Note:** The reason V2V is mandatory in platooning lies in **string stability**. With radar-only ACC, each vehicle reacts only after observing the change in distance to the vehicle ahead, so reaction delays accumulate and a small speed change of the lead vehicle grows toward the rear of the string. CACC receives the acceleration of the vehicle ahead directly through communication, which suppresses this amplification and allows shorter time gaps for the same stability [13].

### 1.11 Platooning Cases

**Volvo SARTRE.** SARTRE (Safe Road Trains for the Environment) was a platooning project carried out as a European Union research program with the participation of Volvo [14]. Behind a lead vehicle driven by a professional driver, several vehicles connected by V2V steer, accelerate, and decelerate automatically, and the drivers of the following vehicles can take their hands off the wheel and do other things. The project studied the concept of operating mixed platoons of cars and trucks on ordinary motorways without dedicated road infrastructure, led by a heavy vehicle such as a truck or bus driven by a professional driver.

**5G truck platooning in Japan.** As one of its fiscal year 2018 (Heisei 30) comprehensive 5G demonstration trials, Japan carried out a trial applying 5G mobile communication to truck platooning. Platooning requires control information to be exchanged between vehicles with short latency, so it is a representative application for verifying the low latency of 5G.

### 1.12 ADAS Packages of Major Automakers

Major automakers have sold sensors and ADAS functions bundled as packages. Examples are BMW Driver Assistance Plus, the Mercedes-Benz Driver Assistance Package, and Toyota Safety Sense 3.0, which combine sensors such as radars and cameras with functions such as highway assist, lane change assist, forward collision mitigation, and remote parking. The Mercedes-Benz package also includes Car-to-X communication, which receives hazard information from other vehicles and infrastructure and notifies the driver.

![Figure 11. Sensor configuration of Mercedes-Benz DRIVE PILOT](../../images/Week11_11-1_p28.png)

*Figure 11. Sensor configuration of Mercedes-Benz DRIVE PILOT*

Figure 11 shows the DRIVE PILOT sensor configuration of the Mercedes-Benz S-Class. In addition to cameras, a lidar, radars, and ultrasonic sensors, it has a driver camera that detects driver attention, an antenna array for highly accurate positioning, and a road moisture sensor that detects road surface wetness. In December 2021, DRIVE PILOT received approval in Germany as a Level 3 conditionally automated system under UN Regulation No. 157, and it initially took over the driving task in congested motorway traffic at up to 60 km/h [15], [16].

![Figure 12. Redundant electrical system, steering, and braking of DRIVE PILOT](../../images/Week11_11-1_p30.png)

*Figure 12. Redundant electrical system, steering, and braking of DRIVE PILOT*

At Level 3 and above, while the system performs the driving task, the vehicle must keep operating safely until the driver takes over even if a component fails. Therefore, as Figure 12 shows, DRIVE PILOT has an additional electrical system with a separate battery, redundant electric power steering, and a braking system with multiple sensors for vehicle speed detection. A design that provides two or more copies of the same function so that the function is maintained even when one component fails is called **redundancy**.

### 1.13 Component Configuration by Automation Level

The higher the automation level, the more sensors of more kinds a vehicle carries. KATECH forecast the component configuration by level as follows [10].

| Sensor | Level 1 | Level 2 | Level 3 | Level 4 | Level 5 |
|:-----|--:|--:|--:|--:|--:|
| Ultrasonic | 4 | 6 | 6 | 6 | 10 |
| Long range radar (LRR) | 1 | 1 | 1 | 2 | 2 |
| Short range radar (SRR) | | 1 | 4 | 4 | 4 |
| Front camera, front/rear camera | 1 (front) | 2 | 2 | 2 | 2 |
| Surround camera | | 4 | 4 | 6 | 6 |
| Driver camera | | | 1 | 1 | 1 |
| Infrared (IR) camera | | | | | 1 |
| Lidar | | | 1 | 2 | 4 |
| V2X | | | 1 | 1 | 1 |
| Dead reckoning | | | 1 | 1 | 1 |
| GNSS (GPS) | | 1 | 1 | 1 | 1 |

*Table 9. Forecast sensor configuration by automation level*

> **Definition:** **Dead reckoning** estimates the current position by integrating travel distance and direction from wheel speeds and an inertial measurement unit (IMU). It can keep estimating the position in tunnels where GNSS signals are lost.

> **Definition:** **GNSS (global navigation satellite system)** is the general term for satellite navigation systems, including GPS.

One V2X unit is included from Level 3 on, and the numbers of lidars and surround cameras grow with the level. Representative functions by level are lane keeping assistance (LKAS), ACC, and CACC at Level 1; traffic jam assist (TJA), highway driving assist (HDA), and partially automated parking at Level 2; motorway chauffeur systems at Level 3; and automated valet parking and low-speed automated driving (LSAD) at Level 4.

### 1.14 Remote Driving

> **Definition:** **Remote driving** is a technology in which a remote driver outside the vehicle receives the vehicle's video and sensor information over a communication network and sends steering and acceleration commands to drive the vehicle. It is also used as a means for a human to take over remotely in situations that the automated driving system cannot handle.

![Figure 13. Composition of a remote driving system, and the vehicles and remote driving station of a remote driving service](../../images/Week11_11-1_p32.png)

*Figure 13. Composition of a remote driving system, and the vehicles and remote driving station of a remote driving service*

The top of Figure 13 shows the four components of a remote driving system.

1. **Existing automated driving system:** The automated driving system (ADS) processes information from cameras, radars, and lidars.
2. **Vehicle-mounted remote driving control system:** A remote control system (RCS) connected to the ADS through a gateway (G/W) communicates with the outside of the vehicle through a V2X communication module.
3. **Roadside sensors and communication infrastructure:** Roadside sensors complement the view of the vehicle's surroundings, and the communication infrastructure connects the vehicle and the center.
4. **Remote driving control center system:** A remote driver watches the vehicle's situation on multiple screens and sends control commands.

The photos at the bottom show the vehicles and a remote driving station of Halo, which operated a service in Las Vegas, USA, delivering vehicles to customers by remote driving.

![Figure 14. Data flow between vehicle subsystems and the control center for remote driving](../../images/Week11_11-1_p33.png)

*Figure 14. Data flow between vehicle subsystems and the control center for remote driving*

Figure 14 is a concept diagram from DriveU, a vendor of communication platforms for remote driving. The vehicle uploads 4K video and sensor data to the driver node in the command and control center, and the driver node sends control commands down to the vehicle. The uplink carries large volumes and the downlink is latency-critical, so a connection with low latency and high capacity is needed in all network conditions.

> **Note:** 3GPP specifies the communication performance required for remote driving as a maximum end-to-end latency of 5 ms, a reliability of 99.999%, and data rates of 25 Mbps from the vehicle to the server and 1 Mbps from the server to the vehicle [17]. The larger data rate in the direction that uploads video is consistent with the data flow in Figure 14.

Remote driving services are implemented in stages according to the readiness of technology and infrastructure.

| Stage | Service | Description |
|:-----|:-----|:-----|
| Implementable first | Short-range valet parking, valet driving | Remote driving over short, controlled routes such as from a building entrance to a parking lot. |
| Implementable by region | Outskirts parking, technical supervisor | Moving vehicles remotely to parking lots on the outskirts of the city, and a technical supervisor monitoring several automated vehicles remotely. |
| Requires wider infrastructure | Remote chauffeur service, rental car delivery | Remote driving over long stretches of ordinary roads, which requires communication infrastructure over wide areas. |

*Table 10. Implementation stages of remote driving services*

The legal responsibility for remote driving and remote monitoring is covered in Section 3.10.

---

<br>

## 2. Applications and Characteristics of Connected Automated Driving

### 2.1 Telematics

> **Definition:** **Telematics** is a service that combines information and communication technology with vehicle technology to provide drivers and passengers with safe driving, emergency rescue, traffic guidance, and entertainment.

```mermaid
flowchart LR
    S["Vehicle sensors<br/>airbag sensor, tire pressure sensor,<br/>collision avoidance sensor"] --> T["Telematics terminal"]
    T <--> W["Wireless positioning and communication<br/>GPS satellites, 2G, 3G, DMB"]
    W --> V["Vehicle services<br/>automated driving, safety and security, remote diagnosis,<br/>remote door lock, vehicle management, navigation"]
    W --> I["Information services<br/>communication, location-based content,<br/>commerce, entertainment"]
```

*Figure 15. Composition of telematics services*

As Figure 15 shows, the telematics terminal collects vehicle sensor information, connects to the outside through wireless positioning (GPS), mobile communication (2G, 3G), and digital multimedia broadcasting (DMB), and provides vehicle services and information services. For example, when an airbag deploys, the terminal automatically reports the accident along with the position. Commercial services launched in this form included Hyundai BlueLink and Mozen, Kia UVO, Ford SYNC, and GM OnStar.

### 2.2 Connected Cars and Smart Cars

Connected cars and smart cars are concepts that arose from combining two different domains.

```mermaid
flowchart LR
    subgraph CC["Connected car"]
        direction LR
        M["Mobile apps<br/>(normal mobile communication domain, Bluetooth)"] --> N["Networked car"]
        C["Vehicle console<br/>(normal vehicle domain)"] --> N
    end
    subgraph SC["Smart car"]
        direction LR
        IC["Intelligent car<br/>(sensing technologies)"] --> SM["Smart car"]
        IVN["In-vehicle network<br/>(360° camera, OBD, infotainment)"] --> SM
    end
```

*Figure 16. Composition of connected cars and smart cars*

The **connected car** arose where the normal mobile communication domain, such as smartphones, overlaps the normal vehicle domain. Mobile apps and the vehicle console are linked through Bluetooth or similar means to form a networked car. The **smart car** combines an intelligent car equipped with sensing technologies and an in-vehicle network that links a 360° camera, on-board diagnostics (OBD), and infotainment. The three goals of the smart car are safe and convenient driving, eco-driving, and autonomous driving.

### 2.3 Classification of Connected Car Services

The areas and outlook of connected car services as summarized by Frost & Sullivan in 2020 (infotainment, smartphone integration, electric vehicle services, navigation, telematics) were covered in Week 1, Table 2. In its 2019 report, Frost & Sullivan divided the connected services that automakers can sell into seven areas (infotainment and telematics, ADAS and autonomous driving, location-based services, mobility services, powertrain performance and electric vehicles, value-added services, and smart interior and exterior) and grouped connected car services as a whole into four broad categories [18].

| Category | Example services |
|:-----|:-----|
| Connected services | AI assistants, driver monitoring systems (DMS), remote diagnostics and prognostics, smartphone interfacing, infotainment, V2X communication |
| Autonomous driving | Fleet management, robotaxis, ADAS, autonomous parking |
| Data monetization | Usage-based insurance (UBI), which sets premiums from driving data such as distance driven and the number of hard brakings; first notice of loss (FNOL), in which the car detects a crash and notifies the insurer automatically; in-vehicle marketplace; anonymized data sharing |
| Aftermarket and supply chain | Part authentication, asset and vehicle tracking, predictive maintenance by dealerships |

*Table 11. The four major categories of connected car services*

### 2.4 Connected Car HMI

> **Definition:** A **human-machine interface (HMI)** is the point of contact through which people and machines exchange information. In a vehicle, displays, buttons, touchscreens, voice recognition, and head-up displays are HMIs.

In 2020, Frost & Sullivan surveyed the HMI adoption of 15 automakers selling in Europe [19]. In this survey, displays, touchscreens, steering wheel buttons, and embedded voice recognition were standard at all 15 automakers, digital assistants were adopted by 11, and head-up displays (HUDs) by 9. Touchpads and gesture recognition were each used by only 2 automakers.

The more information a connected car provides, the more important HMI design becomes.

![Figure 17. Satirical illustration of a driver distracted by information overload](../../images/Week11_11-2_p11.png)

*Figure 17. Satirical illustration of a driver distracted by information overload*

Figure 17 is an illustration that the European AIDE (Adaptive Integrated Driver-vehicle InterfacE) project presented as a situation to avoid [20]. Numerous screens and devices in front of the driver display "WARNING! BLACK ICE AHEAD!!!" and "ATTENTION! INCOMING FAX MESSAGE!!!" at the same time, while music plays as well. When life-critical warnings and trivial notifications pour in with the same weight, the driver misses the warning that matters. AIDE tried to solve this problem through **HMI integration**: active safety applications such as ACC and collision warning, infotainment applications such as navigation and media players, off-board devices such as personal portable devices, and wireless online services are tied into a single HMI management scheme that adjusts the priority and timing of information according to the driver's workload and situation.

The Korean Industrial Standard KS C 5077 (Automotive display devices: Requirements for driver interface) specifies, by characteristic of the information, the forms in which information may be provided on a display while driving [21]. Table 12 shows its main items.

| Characteristic | Information type | Text, symbols | Still images | Sound | Moving images | Remarks |
|:-----|:-----|:--:|:--:|:--:|:--:|:-----|
| Urgency | Emergency information (rescue) | ○ | ○ | ○ | X | Hospital, fire station, police station, and similar information |
| Urgency | Emergency information (emergency) | ○ | ○ | ○ | ○ | National emergencies, disasters, and similar guidance |
| Supplementary | News | X | X | ○ | X | Excluding emergency information |
| Supplementary | Entertainment information | X | X | X | X | Movies, dramas, and similar |
| Supplementary | External vehicle video | - | - | - | ○ | Information that helps the driver see the left, right, front, or rear of the vehicle while driving |
| Supplementary | Advertising information | ○ | ○ | ○ | X | |

*Table 12. Criteria of KS C 5077 for providing information while driving (○ allowed, X not allowed, - not applicable)*

The principle of Table 12 is to restrict strictly the moving images that hold the driver's gaze for long. Moving images are allowed only for emergency information (national emergencies and disaster guidance), driving information and route guidance, traffic information, urgent weather information, and external vehicle video that helps driving, and entertainment information may not be provided in any form while driving. News may only be heard as sound.

### 2.5 Connected Car Security

When a vehicle is connected to the outside, the paths through which hackers can reach it multiply as well.

![Figure 18. Hacked points and potential future threat points of a connected car](../../images/Week11_11-2_p10.png)

*Figure 18. Hacked points and potential future threat points of a connected car*

Figure 18 is Frost & Sullivan's 2018 analysis of automotive cybersecurity threats [18]. The green dashed lines mark the points hacked most often up to 2018, and the numbered red circles mark the points that this analysis identified as later threats.

| Category | Points |
|:-----|:-----|
| Points hacked most often up to 2018 | Wireless interfaces (Bluetooth, cellular, Wi-Fi, GPS), physical ports (USB, OBD-II), in-vehicle networks (ECUs such as steering and braking, MOST and CAN buses, telematics control unit TCU), ABS, tire pressure monitoring systems (TPMS), keyless entry systems, remote key |
| Potential future threat points | ① V2V (V2X) connectivity, ② V2I connectivity (lane assist, collision avoidance, traffic lights), ③ real-time data exchange through the cloud and Internet, ④ cloud apps (third-party apps, built-in cloud apps such as HD maps and infotainment), ⑤ malicious over-the-air software and firmware updates (SOTA, FOTA), ⑥ OEM-specific operating systems |

*Table 13. Hacked points and potential threat points of a connected car*

CAN, the in-vehicle network, has no sender authentication in its messages (Weeks 3 and 9), so an attacker who breaks into one ECU from outside can send messages that deceive other ECUs. In V2X, a fake BSM or fake signal information can lead to accidents, so a security scheme that attaches a certificate-based digital signature to every message (IEEE 1609.2) is used [22]. The place of IEEE 1609.2 in the WAVE architecture is covered in Week 13 Section 3.2, and the C-ITS certificate management system and vehicle cybersecurity regulations in Week 14 Sections 3.3 and 3.5.

### 2.6 Classification of Vehicle Safety Systems and Autonomous Shuttles

In its 2014 analysis of the European ADAS market, Frost & Sullivan divided vehicle safety into active safety and passive safety and listed adaptive cruise control, lane departure warning, blind spot detection, night vision systems, forward collision warning, and park assist systems as the ADAS belonging to active safety [23].

Autonomous shuttles were a field where connected automated driving was forecast to be introduced early as a commercial service. In 2019, Frost & Sullivan divided the autonomous shuttle market into corporate shuttles, public shuttles, and chartered or private shuttles, and divided public shuttles further by distance (long, short) and route (fixed, dynamic) [24]. Types with short, fixed routes, such as corporate shuttles, chartered shuttles, and short-distance fixed routes, were expected in the short term, while dynamic routes that change with passenger requests and long-distance routes were expected in the mid to long term. The simpler and more predictable the operating environment, the easier it is to apply automated driving first.

### 2.7 Autonomous Driving Based on Onboard Sensors

Automated driving that perceives the surroundings with only the vehicle's own sensors, without communication, is called **onboard sensor-based automated driving**. Figure 19 shows vehicles from Waymo (lidar, cameras, radar), Tesla (cameras, ultrasonic sensors), and 42dot (cameras, radar).

![Figure 19. Onboard sensor-based automated vehicles of Waymo, Tesla, and 42dot](../../images/Week11_11-2_p18.png)

*Figure 19. Onboard sensor-based automated vehicles of Waymo, Tesla, and 42dot*

The Tesla sensor layout in the middle of Figure 19 is marked with numbers: ① a camera above the rear license plate, ② ultrasonic sensors in the front and rear bumpers (if equipped), ③ a camera in each door pillar, ④ three cameras on the windshield above the rear view mirror, ⑤ a camera on each front fender, and ⑥ a radar behind the front bumper (if equipped). This layout applies to vehicles equipped with radar and ultrasonic sensors; Tesla removed radar from new vehicles from 2021 and ultrasonic sensors from October 2022, moving to camera-only Tesla Vision [25]. 42dot on the right is a software company of Hyundai Motor Group that operated a taxi based on the Kia Niro around Sangam and a small shuttle around Cheonggyecheon in Seoul. The sensor configurations of Waymo and Tesla were compared in detail in Week 3, Section 4.

### 2.8 Connected Automated Driving Services: Safety and Convenience

Week 1, Section 3.4 divided connected automated driving services into safety services, where latency matters, and convenience services, where throughput matters.

![Figure 20. Examples of connected automated driving services and traffic safety beyond the sensor range](../../images/Week11_11-2_p23.png)

*Figure 20. Examples of connected automated driving services and traffic safety beyond the sensor range*

The three examples at the top of Figure 20 are automatic map updates for automated vehicles (convenience), V2V-based collision prevention control (safety), and a mobile office inside an automated vehicle (convenience). In the bottom figure, the sensor range of the ego vehicle (the orange vehicle on the right, yellow fan) is blocked by the vehicles ahead and does not reach the crashed vehicle far ahead. By receiving the warning that the crashed vehicle sends over V2V, the ego vehicle can prepare in advance for a hazard beyond its sensor range.

### 2.9 Sensor-Based and V2X-Based Object Recognition

**Sensor-based object recognition** detects surrounding objects directly with cameras, radars, lidars, and ultrasonic sensors.

![Figure 21. Detection ranges and functions of each type of onboard sensor](../../images/Week11_11-3_p03.png)

*Figure 21. Detection ranges and functions of each type of onboard sensor*

In Figure 21, the long range radar looks narrowly far ahead and is used for adaptive cruise control, and the lidar is used for emergency braking, pedestrian detection, and collision avoidance. Cameras are used for traffic sign recognition, lane departure warning, and surround view; short and medium range radars for cross traffic alert, blind spot detection, and rear collision warning; and ultrasonic sensors for park assist. The sensors are placed so that their detection ranges overlap and cover the vehicle's surroundings without gaps. The V2X icon in the middle of the vehicle means that information beyond these detection ranges is supplemented through communication.

Because the sensors measure directly, sensor-based recognition does not lose data as communication can, recognizes nearby objects reliably through sensor fusion, and has a fast recognition period of tens of milliseconds. It also has weaknesses.

![Figure 22. An object in an NLOS area that the onboard sensors cannot recognize because a building blocks it](../../images/Week11_11-2_p25.png)

*Figure 22. An object in an NLOS area that the onboard sensors cannot recognize because a building blocks it*

> **Definition:** **Line of sight (LOS)** is the state in which nothing blocks the path between a sensor and an object, so the object is directly visible.

> **Definition:** **Non-line of sight (NLOS)** is the state in which a building or another vehicle blocks the object so it is not directly visible.

Sensor-based recognition suffers recognition errors from environmental factors such as weather and lighting, and, as in Figure 22, it cannot recognize objects in NLOS areas, such as a vehicle or pedestrian emerging from behind a building. Its recognition distance is limited, and it is also limited in determining the type and size of objects.

**V2X-based object recognition** learns about objects from messages sent by other vehicles, pedestrian terminals, and infrastructure.

![Figure 23. Recognizing objects around an intersection through V2X communication](../../images/Week11_11-2_p26.png)

*Figure 23. Recognizing objects around an intersection through V2X communication*

As in Figure 23, when each vehicle and pedestrian announces its own information with radio waves, drawn as concentric circles, even objects hidden by buildings can be recognized over a wide range of about 1 km. Because the objects send their vehicle type, size, speed, and acceleration directly, the information is more accurate than sensor estimates. On the other hand, the message period of about 100 ms is slower than that of sensors, and depending on the radio environment, data may be lost or GPS positioning errors enter directly.

| V2X-based object recognition | Onboard sensor-based object recognition |
|:-----|:-----|
| (Strength) Can recognize objects in NLOS areas | (Weakness) Cannot recognize objects in NLOS areas |
| (Strength) Wide recognition area | (Weakness) Limited recognition distance |
| (Strength) Obtains accurate object shape information | (Weakness) Inaccurate recognition of object shape |
| (Strength) Independent of day, night, and weather | (Weakness) Sensitive to day, night, and weather |
| (Weakness) Data loss depending on the radio environment | (Strength) Low data loss |
| (Weakness) Slow recognition period | (Strength) Fast recognition period |
| (Weakness) GPS positioning errors depending on the radio environment | (Strength) High-precision relative positioning |

*Table 14. Comparison of V2X-based and onboard sensor-based object recognition*

The strengths and weaknesses in the two columns of Table 14 cross exactly. Therefore, **fusing** the two methods makes it possible to recognize objects in both LOS and NLOS areas, identify the shape and type of objects, reduce the effects of weather and lighting, achieve high recognition performance even with inexpensive sensors, and, by knowing the intent and motion of surrounding objects, precisely predict paths for collision prevention.

### 2.10 Accuracy of Fusion-Based Relative Positioning

Figure 24 shows experimental results measuring how accurately the relative positions of surrounding vehicles can be known when sensors and V2X are fused.

![Figure 24. Longitudinal and lateral position errors of camera, radar, V2X, and fusion](../../images/Week11_11-2_p30.png)

*Figure 24. Longitudinal and lateral position errors of camera, radar, V2X, and fusion*

> **Definition:** **Longitudinal** is the vehicle's direction of travel.

> **Definition:** **Lateral** is the left-right direction perpendicular to the direction of travel.

> **Definition:** The **root mean square error (RMSE)** is obtained by squaring the differences between estimates and true values, averaging them, and taking the square root; it represents the typical size of the error.

With estimated positions $`\hat{x}_i`$ and true positions $x_i$ over $N$ frames, the RMSE is as follows.

```math
\text{RMSE} = \sqrt{\frac{1}{N}\sum_{i=1}^{N}\left(\hat{x}_i - x_i\right)^2}
```

The graphs on the right of Figure 24 are the per-frame errors measured over about 2,800 frames, and the bar chart on the left gives their RMSE.

| Method | Longitudinal RMSE (m) | Lateral RMSE (m) |
|:-----|--:|--:|
| Camera | 1.91 | 0.16 |
| Radar | 0.57 | 0.26 |
| V2X | 0.35 | 0.50 |
| Fusion | 0.27 | 0.12 |

*Table 15. Relative position errors (RMSE) by method*

Table 15 can be interpreted as follows. The camera estimates distance from images, so its longitudinal error is the largest at 1.91 m, but the left-right position within a lane is clearly visible in the image, so its lateral error is small at 0.16 m. The radar measures distance directly from the round-trip time of radio waves, so it is accurate longitudinally at 0.57 m, but its low angular resolution gives 0.26 m laterally. V2X receives the other vehicle's GPS position, so it is good longitudinally at 0.35 m but worst laterally at 0.50 m. Since a lane is about 3.5 m wide, a lateral error of 0.5 m is large enough to cause a wrong lane judgment. Fusion picks the direction in which each sensor performs well, so it shows the smallest error in both directions.

The improvement rate is computed as $(\text{baseline RMSE} - \text{fusion RMSE}) / \text{baseline RMSE}$. The longitudinal improvement over the camera is as follows.

```math
\frac{1.91 - 0.27}{1.91} = \frac{1.64}{1.91} \approx 0.859 = 85.9\%
```

Computing the rest in the same way gives Table 16.

| Comparison | Longitudinal improvement | Lateral improvement |
|:-----|--:|--:|
| Over camera | $`(1.91 - 0.27)/1.91 \approx 86\%`$ | $`(0.16 - 0.12)/0.16 = 25\%`$ |
| Over radar | $`(0.57 - 0.27)/0.57 \approx 53\%`$ | $`(0.26 - 0.12)/0.26 \approx 54\%`$ |

*Table 16. Improvement in position error by fusion*

### 2.11 Comparison of US and EU V2V and V2I Standards

The United States and Europe developed V2X standards separately, but their overall architectures and the data elements of their message sets are similar, and their security protocol and physical layer standards are nearly identical (both based on IEEE 802.11p) [26]. The application layer, channel congestion control, and performance requirements differ, and the assessment at the time was that it is acceptable for these to remain different. The structures of the two protocol stacks are compared in Figure 36 of Section 3.5, and the correspondence at the message level in Section 3.7.

### 2.12 Cooperative Driving Phases and Services of the European C2C-CC

Day 1, Day 2, and Day 3+ in Section 1.2 are the phases of awareness driving, sensing driving, and cooperative driving, respectively. As the next phase, the C2C-CC V2X roadmap placed synchronized cooperative driving, in which Level 4 and 5 vehicles exchange and synchronize their driving trajectories to achieve optimal driving patterns, with accident-free driving as the final goal [27]. Day 3/4 below refers to cooperative driving and the phase after it together.

![Figure 25. Examples of Day 1 awareness driving services](../../images/Week11_11-2_p35.png)

*Figure 25. Examples of Day 1 awareness driving services*

The Day 1 services in Figure 25 are notification of approaching vehicles at a hidden intersection concealed by buildings, post-crash and broken-down vehicle warning, roadworks warning with lane change guidance, emergency vehicle warning and prioritization, and traffic jam ahead warning.

![Figure 26. Examples of Day 2 collective perception services](../../images/Week11_11-2_p36.png)

*Figure 26. Examples of Day 2 collective perception services*

The core of Day 2 is **collective perception**, in which each vehicle and the infrastructure share the objects detected by their sensors through CPMs. In the **overtaking warning** on the left of Figure 26, the overtaking car analyzes the received information about an oncoming vehicle detected and sent by the truck ahead and warns the driver if necessary. In the **VRU warning** on the right, a turning car receives and analyzes information about pedestrians and cyclists detected by other vehicles or the infrastructure and warns the driver if necessary. In both cases, the vehicle learns through other parties' sensors about objects that its own sensors cannot see.

![Figure 27. Cooperative driving services based on trajectory and maneuver sharing](../../images/Week11_11-2_p37.png)

*Figure 27. Cooperative driving services based on trajectory and maneuver sharing*

Cooperative driving in Day 3/4 begins with sharing trajectories and maneuvers. In the **advanced C-ACC strings** on the left of Figure 27, vehicles that know each other's intended maneuver at the next intersection assess whether to build small strings and keep them using the exchanged trajectories, including for lateral control. In **traffic light info optimization** on the right, the infrastructure receives the intended maneuvers at the intersection sent by vehicles and calculates and suggests optimization information such as lane-specific GLOSA or lane change advice. The next level of cooperative driving is coordination and negotiation: when a vehicle announces its intention to merge, the vehicles concerned and the infrastructure coordinate the gap and the right of way (the cooperative merge of Section 3.2).

> **Definition:** **GLOSA (green light optimal speed advisory)** is a service that knows when the signal will change and advises the driver or vehicle of a speed at which the intersection can be passed on green. It reduces unnecessary stops and starts, cutting fuel use and emissions.

---

<br>

## 3. V2X Messages for Connected Automated Vehicles

### 3.1 From Sensor-Based Autonomous Driving to Connected Automation

In the US supplier Delphi's outlook on technologies by automation level, V2X enters the technology list at Level 2 (partial automation) and remains as the level rises [28]. The sensor configuration in Figure 21 alone cannot see NLOS areas or long distances, so the role of communication grows as automation increases.

![Figure 28. Relationships among autonomous vehicles, connected vehicles, and connected automated vehicles](../../images/Week11_11-3_p04.png)

*Figure 28. Relationships among autonomous vehicles, connected vehicles, and connected automated vehicles*

Figure 28 is a concept diagram of the ITS Joint Program Office (ITS JPO) of the US Department of Transportation [29]. The **autonomous vehicle** at the top operates in isolation from other vehicles using internal sensors, and the **connected vehicle** at the bottom communicates with nearby vehicles and infrastructure. The **connected automated vehicle** in the middle, where the two streams meet, leverages both autonomous and connected capabilities for the greatest benefits.

### 3.2 Feature Examples of SAE J3216 Cooperative Driving Automation

SAE J3216 gives concrete feature examples for each cooperation class of Section 1.3 [8]. Each example distinguishes the level of functionality between **supporting**, where the feature works without information from other parties but improves with it, and **enabling**, where the feature becomes possible only with that information. Table 17 lists examples selected to cover Classes A-D. Numbers such as "C-ADS 1" and "RSE 3" are the numbers attached to the vehicles and roadside equipment in Figure 29 and Figure 30.

![Figure 29. Cooperative signalized intersection features and the influence of signal priority on signal phases](../../images/Week11_11-3_p07.png)

*Figure 29. Cooperative signalized intersection features and the influence of signal priority on signal phases*

In the signal phase bars at the top of Figure 29, red in phase 1 is long when uncoordinated, but green comes earlier when coordinated with the vehicle's priority request. The two speed graphs at the bottom show that with CDA, vehicles 1 and 2 approach and depart the intersection at smoothly maintained speeds, whereas without CDA they stop at the red and start again, so the speed drops to zero.

![Figure 30. Cooperative merging features](../../images/Week11_11-3_p08.png)

*Figure 30. Cooperative merging features*

In Figure 30, B denotes an intent-sharing message and C an agreement-seeking message. With intent-sharing alone, the merging vehicle cannot know whether the other will yield, but with agreement-seeking it merges after receiving the other's agreement, so the merge becomes certain.

| Feature | Class of CDA | Transmission mode and directionality | Information exchanged | Level of functionality |
|:-----|:-----|:-----|:-----|:-----|
| Object tracking | A. Status-sharing | One-way: the vehicle that detects the object → another vehicle | Object geospatial location and classification (e.g., pedestrian) | Supporting: the receiving vehicle knows more accurately the location and classification of a pedestrian it already senses. Enabling: it becomes aware of a pedestrian that was occluded by another vehicle. |
| Signal priority | A. Status-sharing | One-way: C-ADS 1 → RSE 3 | Vehicle location, speed, and priority status (e.g., emergency vehicles) | Enabling: the signal timing changes based on the approaching vehicle. |
| Eco-approach and departure | B. Intent-sharing | One-way: RSE 3 → C-ADS 1, 2 | SPaT information | Enabling: C-ADS 1 and 2 plan their motion based on future signal phase information that would otherwise be unavailable. |
| Cooperative lane change, cooperative merge | B. Intent-sharing | One-way: C-ADS 1 → C-ADS 3 | Planned maneuver | Supporting: C-ADS 1 shares its intent to merge between C-ADS 2 and 3. C-ADS 2 and 3 may or may not act on this information. |
| Cooperative lane change, cooperative merge | C. Agreement-seeking | Two-way: C-ADS 1 → C-ADS 3, C-ADS 3 → C-ADS 1 | Proposed maneuver, agreement of C-ADS 3 | Enabling: C-ADS 1 shares its intent to merge in front of C-ADS 3, and C-ADS 3 agrees to take action to allow the merge. |
| Platoon joining | C. Agreement-seeking | Two-way: joining vehicle ↔ leading vehicle, leading vehicle → the other platoon vehicles | Seeking to join the platoon, allowing joining in the middle, informing the other platooners | Enabling: the vehicle joins the platoon in the middle (otherwise it would have had to join at the end). |
| Dynamic speed limit | D. Prescriptive | One-way: roadside unit → the C-ADSs in the section | New speed limit | Enabling: the C-ADS is directed to slow down to obey the traffic law. |

*Table 17. Feature examples of SAE J3216 cooperative driving automation*

### 3.3 Position of V2X Messages in the Protocol Stack

Where in the protocol stack do V2X messages sit? Based on the US DSRC (WAVE) stack, the answer is shown in Figure 31 [30].

```mermaid
flowchart TB
    SA["Safety applications"] --> SAS["Safety application sublayer"]
    SAS --> MSG["Message sublayer: position of V2X messages<br/>SAE J2735, SAE J2945/1"]
    MSG --> WSMP["Network and transport layers: WSMP<br/>IEEE 1609.3"]
    NSA["Non-safety applications"] --> APP["Application layer"]
    APP --> TCP["Transport layer: TCP/UDP<br/>IETF RFC 793/768"]
    TCP --> IP["Network layer: IPv6<br/>IETF RFC 2460"]
    WSMP --> LLC["LLC sublayer<br/>IEEE 802.2"]
    IP --> LLC
    LLC --> MACX["MAC sublayer extension<br/>IEEE 1609.4"]
    MACX --> PHY["MAC sublayer and physical layer<br/>IEEE 802.11p"]
    SEC["Security services<br/>IEEE 1609.2"] -.- MSG
    SEC -.- WSMP
```

*Figure 31. Position of V2X messages in the DSRC protocol stack*

In Figure 31, V2X messages sit in the **message sublayer**, the lower part of the application layer. SAE J2735 defines the format of the messages (what is sent in which bits), and SAE J2945/1 defines when, how often, and with what performance the messages must be sent. Safety messages are delivered directly over the lightweight **WAVE short message protocol (WSMP)** without going through IP, reducing latency and overhead, while non-safety applications such as Internet services use TCP/UDP and IPv6. The security services (IEEE 1609.2) span several layers and handle the signing and verification of messages.

> **[Computer Networks]** In a layered architecture, each layer uses the services of the layer below to provide services to the layer above. Application message formats are defined at the application layer, and the transport, network, and link layers carry those messages regardless of their content. That is why the same SAE J2735 message can be sent over C-V2X instead of IEEE 802.11p. Layered architecture is covered in Week 5, LLC in Week 7, and WAVE and WSMP in Week 13.

### 3.4 Message Exchange Methods of Connected Vehicles

SAE applications and the IEEE 1609 communication layers divide their roles as in Figure 32 [31].

```mermaid
flowchart LR
    subgraph D1["Device 1"]
        A1["SAE application"] <-->|"Application data"| W1["IEEE 1609<br/>(+ physical interface)"]
    end
    subgraph D2["Device 2"]
        A2["SAE application"] <-->|"Application data"| W2["IEEE 1609<br/>(+ physical interface)"]
    end
    W1 <-->|"Wireless link"| W2
```

*Figure 32. Relationship between SAE applications and IEEE 1609*

In each device, the SAE application passes application data (messages) to the IEEE 1609 layers, which send them to the other device through a physical interface. Around 2021, the supported physical interfaces were 802.11-based DSRC and 3GPP PC5 Mode 4 (LTE-V2X direct communication). Messages are exchanged in three ways.

**Method 1. Information broadcasts.**

```mermaid
sequenceDiagram
    participant X as X (RSU or OBU)
    participant V as V (OBU)
    X->>V: WSM
    X->>V: WSM
    X->>V: WSM
    Note over V: Information broadcasts such as BSM and SPaT<br/>VRUs may also receive them
```

*Figure 33. V2X information broadcasts*

An RSU or OBU continuously broadcasts **WAVE short messages (WSMs)** without designating a receiver. There is no connection setup, so the latency is the shortest. SAE BSM and SPaT are typical examples, and cooperative automation messages such as sensor data sharing are also designed to be sent this way. Not only vehicles but also the terminals of VRUs can receive these messages.

**Method 2. V2I localized data exchange.**

```mermaid
sequenceDiagram
    participant R as RSU
    participant O as OBU
    R->>O: WSA (service advertisement)
    R->>O: Peer-to-peer data exchange (WSMP or IP)
    O->>R: Peer-to-peer data exchange (WSMP or IP)
    Note over R,O: Example: electronic fee collection
```

*Figure 34. V2I localized data exchange*

The RSU first sends a **WAVE service advertisement (WSA)** announcing the applications or services it offers. An OBU that wants to use a service exchanges peer-to-peer data with the RSU over WSMP or IP. Electronic fee collection is a typical example. The data exchange may also take place on a different channel or network from the one on which the WSA was received.

**Method 3. V2I cloud-based exchange.**

```mermaid
sequenceDiagram
    participant H as Host (cloud)
    participant R as RSU
    participant O as OBU
    R->>O: WSA (including WRA)
    H->>O: Peer-to-peer data exchange (IP)
    O->>H: Peer-to-peer data exchange (IP)
    Note over H,O: Examples: probe data collection, road weather data collection and distribution, SCMS
```

*Figure 35. V2I cloud-based data exchange*

When the WSA from the RSU contains a **WAVE router advertisement (WRA)**, the OBU uses the RSU as a router and exchanges data directly with a host in the cloud over IP. This exchange can also take place over a non-WAVE interface such as cellular. Probe data collection, road weather data collection and distribution, and the security credential management system (SCMS) that issues certificates are examples of this method.

### 3.5 Connected Vehicle Message Standards: US, Europe, and Korea

| Region | Standard | Content |
|:-----|:-----|:-----|
| US | SAE J2735 V2X Communications Message Set Dictionary | Definitions of V2X messages, data frames, and data elements [32] |
| US | SAE J2945 DSRC Performance Requirements for V2V Safety Awareness | Performance requirements for V2V safety awareness (J2945/1: transmission rules for BSM) [33] |
| US | SAE J3224 V2X Sensor-Sharing for Cooperative and Automated Driving | Sensor data sharing for cooperative automated driving (SDSM) [34] |
| Europe | ETSI TS 102 637-1, -2, -3 | Functional requirements (Part 1) and the specifications of the cooperative awareness basic service, CAM (Part 2), and the decentralized environmental notification basic service, DENM (Part 3) [35]. Parts 2 and 3 were later revised into the European Standards EN 302 637-2 and -3 [3], [4]. |

*Table 18. V2X message standards of the United States and Europe*

SAE J2735 defines messages at three levels.

> **Definition:** A **data element** is a value that cannot be divided further, such as speed or latitude.

> **Definition:** A **data frame** is a structure that groups data elements, such as a position (latitude, longitude, elevation).

> **Definition:** A **message** gathers data frames and data elements into one transmission unit. These definitions are written in the abstract syntax notation ASN.1 and are encoded for transmission with UPER (unaligned packed encoding rules), which packs them bit by bit without gaps.

In Korea, the Korean Agency for Technology and Standards (KATS) standardized V2X messages for cooperative automated driving systems as the KS R 1600 series [36]. According to the government announcement of June 2023, two standards defining the data formats exchanged between vehicles (V2V) and between vehicles and infrastructure (V2I) were established and announced first, the series was to consist of seven standards and be completed by the end of 2024, and Parts 2-7, excluding Part 1 as a reference scenario, were to take effect on January 1, 2025 [37].

![Figure 36. Comparison of the US and European V2X protocol stacks](../../images/Week11_11-3_p19.png)

*Figure 36. Comparison of the US and European V2X protocol stacks*

Figure 36 compares as stacks the US and European standards discussed in Section 2.11 [26]. The US application layer (the SAE J2735 message set and the J2945 performance requirements) corresponds to the Applications and Facilities layers in Europe, where the Facilities layer generates and manages common messages such as CAM and DENM. The US network layer of IEEE 1609.3 and 1609.4 corresponds to the European Networking & Transport layer, and the IEEE 802.11p physical layer to the European Access layer. Europe places a decentralized congestion control (DCC) function in each layer, and the United States places its security functions beside the stack as IEEE 1609.2.

### 3.6 SAE J2735 Message List

SAE J2735 defines about 30 messages [32]. The purpose, key content, and transmission timing of the frequently used ones are summarized below.

| Message | Sender | Key content | Transmission timing |
|:-----|:-----|:-----|:-----|
| BSM (Basic Safety Message) | Every vehicle | Position, speed, heading, acceleration, brake status, vehicle size | Broadcast periodically (typically 10 times per second, Section 3.7) |
| SPaT (Signal Phase and Timing) | RSU at a signalized intersection | Current phase of each signal group and the time remaining until it changes | Broadcast repeatedly at a short period because the signal state keeps changing (Section 3.9) |
| MAP (Map Data) | RSU | Lane geometry of the intersection, connections between lanes, signal group numbers | Broadcast repeatedly at a long period because the geometry rarely changes (Section 3.9) |
| TIM (Traveler Information Message) | RSU or traffic center | Traveler information such as road signs, advisory speeds, work zones, and accidents, with its valid area and valid period | Broadcast repeatedly while the information is valid |
| RSA (Road Side Alert) | RSU or vehicle | Type and location of a short-lived roadside hazard (e.g., an obstacle on the road) | Broadcast when the hazard arises |
| PSM (Personal Safety Message) | Terminal of a pedestrian or cyclist, or an RSU | Type, position, speed, and heading of the VRU | Broadcast periodically by the VRU terminal, or by an RSU on the VRU's behalf when it detects the VRU |
| SRM (Signal Request Message), SSM (Signal Status Message) | Emergency vehicles and buses (SRM), RSU of the signal controller (SSM) | Request for priority or preemption (SRM), processing status of the request (SSM) | Requested when a vehicle needing priority approaches the intersection, and answered whenever the status changes |
| PDM (Probe Data Management), PVD (Probe Vehicle Data) | RSU (PDM), vehicle (PVD) | Instructions on which data to collect and at what intervals (PDM), snapshots collected by the vehicle (PVD) | When the vehicle enters the communication range of the RSU |
| SDSM (Sensor Data Sharing Message) | Vehicle or RSU | Type, position, and speed of objects detected by its own sensors | Broadcast periodically |

*Table 19. Purpose and transmission timing of major messages*

> **Definition:** A **probe vehicle** is a vehicle that acts as a moving sensor, collecting data such as speed, position, and road surface condition as it drives.

### 3.7 Basic Safety Message (BSM)

The **Basic Safety Message (BSM)** is the basic message of V2V safety applications. When every vehicle keeps announcing its state to its surroundings, each vehicle uses the received BSMs to track the positions and motions of nearby vehicles and runs applications such as forward collision warning, intersection collision warning, and lane change warning. SAE J2945/1 specifies that the BSM is typically broadcast 10 times per second (every 100 ms) and that the transmission interval is lengthened when the channel is congested, to control congestion [33].

The BSM is divided into two parts.

| Part | Data element | Type | Remarks |
|:-----|:-----|:-----|:-----|
| Part 1 | coreData | BSMcoreData | Mandatory, included in every BSM |
| Part 2 | VehicleSafetyExtensions | VehicleSafetyExtensions | Optional |
| Part 2 | SpecialVehicleExtensions | SpecialVehicleExtensions | Optional |
| Part 2 | SupplementalVehicleExtensions | SupplementalVehicleExtensions | Optional |
| | regional | Reg-BasicSafetyMessage | Optional, regional extension |

*Table 20. Structure of the BSM*

**Part 1 (core data)** is the minimal vehicle state sent every time. Its fields and units are as follows [32].

| Field | Type | Meaning | Range and unit |
|:-----|:-----|:-----|:-----|
| msgCnt | MsgCount | Message sequence number, used to detect loss and order of messages from the same sender | 0-127, wrapping to 0 after 127 |
| id | TemporaryID | Temporary vehicle identifier, changed periodically to protect privacy | 4 bytes |
| secMark | DSecond | Generation time within the current minute | 0-59,999 ms (65535 means unknown) |
| lat, long | Latitude, Longitude | Latitude and longitude | Unit $10^{-7}$ degree (0.1 microdegree) |
| elev | Elevation | Elevation | Unit 0.1 m |
| accuracy | PositionalAccuracy | Position error ellipse (semi-major axis, semi-minor axis, orientation) | Semi-major and semi-minor axes in units of 0.05 m |
| transmission | TransmissionState | Transmission state | Neutral, park, forward, reverse, and so on |
| speed | Speed | Speed | Unit 0.02 m/s (8191 means unknown) |
| heading | Heading | Heading (clockwise from north) | Unit 0.0125° (28800 means unknown) |
| angle | SteeringWheelAngle | Steering wheel angle | Unit 1.5° |
| accelSet | AccelerationSet4Way | Longitudinal, lateral, and vertical acceleration and yaw rate | Longitudinal and lateral 0.01 m/s², vertical 0.02 G, yaw rate 0.01°/s |
| brakes | BrakeSystemStatus | Per-wheel braking, traction control, ABS, stability control, brake boost, and auxiliary brake status | Bits and enumerations |
| size | VehicleSize | Vehicle width and length | Unit cm |

*Table 21. Fields of the BSM core data*

To save bandwidth, J2735 sends values as integers with units (resolutions) instead of real numbers. The receiver multiplies the received integer by the unit to obtain the physical quantity. The following is an example of converting received integer values into physical quantities.

| Field | Received integer | Calculation | Physical quantity |
|:-----|--:|:-----|:-----|
| speed | 1000 | $1000 \times 0.02$ m/s | 20 m/s = 72 km/h |
| heading | 7200 | $7200 \times 0.0125^\circ$ | 90° (east) |
| lat | 366105000 | $366105000 \times 10^{-7}$° | 36.6105° N |
| long | 1272850000 | $1272850000 \times 10^{-7}$° | 127.2850° E |
| elev | 523 | $523 \times 0.1$ m | 52.3 m |
| secMark | 56789 | $56789 \times 1$ ms | 56.789 s into the current minute |
| accelSet.long | -350 | $-350 \times 0.01$ m/s² | -3.5 m/s² (deceleration) |

*Table 22. Examples of converting BSM field values*

To send a speed of 72 km/h, the sender works in reverse: $72 / 3.6 = 20$ m/s, and it puts in $20 / 0.02 = 1000$. The vehicle in Table 22 is driving east at 72 km/h at latitude 36.6105° and longitude 127.285° while decelerating at -3.5 m/s². With this information, a receiving vehicle can predict the sender's position 0.1 s later. Ignoring deceleration, it is $20 \times 0.1 = 2$ m east, and taking deceleration into account, it is $20 \times 0.1 - \frac{1}{2} \times 3.5 \times 0.1^2 = 2 - 0.0175 = 1.9825$ m east.

**Part 2 (optional extensions)** is appended only when needed. VehicleSafetyExtensions contains event flags (events, e.g., hard braking or hazard lights), the path traveled (pathHistory), the predicted path (pathPrediction), and exterior lights (lights). The path history and path prediction are used on curved roads to judge whether a vehicle ahead is in the same lane. SpecialVehicleExtensions carries information on emergency vehicles and trailers, and SupplementalVehicleExtensions carries supplementary information such as the vehicle class and disabled vehicle status.

Because the European CAM and the US BSM serve the same purpose, most of their data elements correspond. Table 23 shows part of the results of a 2013 comparison [26].

| CAM | BSM | Correspondence |
|:-----|:-----|:-----|
| Station ID | Vehicle Temp ID | Same or similar |
| Elevation, PositionConfidence | Elevation, Positional accuracy | Corresponding but defined differently |
| Speed | Transmission & speed | Same or similar |
| Curvature | Path prediction | Corresponding but defined differently |

*Table 23. Correspondence of the data elements of the CAM and the BSM*

The most critical vehicle dynamics data, such as position, time, speed, heading, acceleration, brake status, vehicle size, and path history, are defined the same or similarly in both messages, while elevation accuracy and curvature (path prediction in the BSM) correspond but are defined differently. However, the 2013 assessment was that the European CAM had accommodated the needs of various vehicle types such as heavy vehicles and emergency vehicles, whereas the US BSM at the time focused on light vehicles.

### 3.8 Probe Vehicle Data (PVD)

**Probe Vehicle Data (PVD)** is the message that sends data collected by a vehicle while driving to a traffic center through an RSU. As it moves, the vehicle stores its position, speed, and status as **snapshots** at certain points, and when it enters the communication range of an RSU, it sends the accumulated snapshots as a PVD. The traffic center uses the PVDs of many vehicles to grasp section travel times, congestion, and road surface conditions. The RSU instructs which data to collect and how often through the PDM.

A PVD carries the space and time of transmission to the RSU (startVector), the type of vehicle (vehicleType), and 1-32 snapshots (snapshots), while the time in minutes counted from the start of the year (timeStamp), a segment number that changes periodically to protect privacy (segNum), and vehicle identification information (probeID) are optional. The startVector and the snapshot positions use the FullPositionVector type, in which only latitude and longitude are mandatory and time, elevation, heading, and speed are optional. In addition to its position (thePosition), each Snapshot can carry vehicle states (dataSet) such as lights, wipers, brakes, and outside temperature, so when wiper activation information is gathered from many vehicles, it can be inferred that it is raining in that section.

### 3.9 Signal Phase and Timing (SPaT) and Map Data (MAP)

V2I services at signalized intersections work only when the two messages SPaT and MAP are used together. **MAP** tells what the intersection looks like (lane positions and connections), and **SPaT** tells what the signal for each movement is now and when it will change. The vehicle uses MAP to find which lane it is in and which signal group that lane belongs to, and then reads the state of that signal group from SPaT.

```mermaid
flowchart LR
    P["Vehicle position<br/>(GNSS)"] --> L["MAP: find the ingress lane<br/>(GenericLane, laneID)"]
    L --> C["MAP: lane connection<br/>(signalGroup in connectsTo)"]
    C --> S["SPaT: MovementState with<br/>the same signalGroup"]
    S --> E["Current phase (eventState) and<br/>remaining time (timing)"]
    E --> A["Applications: red light violation warning,<br/>GLOSA, eco-approach"]
```

*Figure 37. Process of combining MAP and SPaT to find the signal for a lane*

**Structure of the SPaT message.** A SPaT carries the states of one or more intersections [32].

| Level | Data element | Type | Remarks |
|:-----|:-----|:-----|:-----|
| SPAT | intersections | IntersectionStateList | Sets of SPaT data, one per intersection |
| IntersectionState | id | IntersectionReferenceID | Intersection identifier (the same number as in MAP) |
| IntersectionState | revision | MsgCount | Incremented whenever the message content changes |
| IntersectionState | status | IntersectionStatusObject | State of the signal controller (manual control, failure, priority active, and so on) |
| IntersectionState | timeStamp | DSecond | Optional. Milliseconds within the minute |
| IntersectionState | states | MovementList | List of states by signal group |

*Table 24. Structure of the SPaT message and the intersection state*

Each entry of states (MovementState) carries a signal group number (signalGroup) and the list of phases of that signal group (MovementEvent). The **eventState** of a MovementEvent is the current phase, with values such as stop-then-proceed (flashing red), stop-and-remain (red), permissive-movement-allowed, protected-movement-allowed (green arrow), and permissive and protected clearance (yellow). The **timing** (TimeChangeDetails) gives when the phase changes: the earliest end time (minEndTime, mandatory), the latest end time (maxEndTime), and the most likely end time (likelyTime) with its confidence. Because the end time can change with traffic, as in actuated signals, it is announced as a range rather than a single value.

Times use the **TimeMark** type, a value in units of 0.1 s counted from the start of the current hour (0-35999). For example, if the current time is 14:25:30.0, the current TimeMark is as follows.

```math
(25 \times 60 + 30) \times 10 = 1530 \times 10 = 15300
```

If a signal group then has minEndTime 15450 and likelyTime 15520, the phase ends no earlier than $(15450 - 15300)/10 = 15.0$ s from now, and the most likely end is $(15520 - 15300)/10 = 22.0$ s from now. If this signal group is green and a vehicle is 300 m from the stop line, it must arrive within 15 s to pass on this green, which requires an average of at least $300 / 15 = 20$ m/s (72 km/h). If the speed limit is lower than that, a GLOSA application advises the driver not to accelerate excessively but to decelerate to meet the next green.

**Structure of the MAP message.** MAP describes the geometry of intersections and road segments [32].

| Level | Data element | Content |
|:-----|:-----|:-----|
| MapData | timeStamp, msgIssueRevision | Generation time and revision number. The revision number changes when the geometry changes. |
| MapData | intersections | List of intersection geometries (IntersectionGeometryList) |
| IntersectionGeometry | id, revision, refPoint | Intersection identifier, revision number, reference point (latitude, longitude, elevation) |
| IntersectionGeometry | laneSet | List of lanes (LaneList) |
| GenericLane | laneID, ingressApproach, egressApproach | Lane number, and the ingress and egress approaches to which the lane belongs |
| GenericLane | laneAttributes, maneuvers | Lane type (vehicle, crosswalk, bicycle, and so on) and allowed maneuvers (straight, left turn, and so on) |
| GenericLane | nodeList | List of points on the lane centerline expressed as offsets from the reference point |
| GenericLane | connectsTo | Lanes that can be reached from this lane (connectingLane) and the signal group that controls that movement (signalGroup) |

*Table 25. Structure of the MAP message*

Because the lane centerlines in MAP are expressed as how many centimeters east and north they lie from the reference point, the data are far smaller than sending a latitude and longitude for every point. The signalGroup in connectsTo has the same number as the signalGroup in the SPaT MovementState, so this number is the key that links the two messages in Figure 37.

The geometry of an intersection does not change unless there is construction, but the signal state changes every moment. Therefore, CTI 4501, the US implementation guide for connected intersections, requires SPaT to be broadcast at an average of 10 messages per second and MAP at an average of 1 message per second (each within ±1 message over a 10-second period) [38].

### 3.10 Laws on Remote Management

For automated vehicles without a driver on board to drive on roads, the law must set who is responsible for monitoring the vehicles remotely and responding when problems arise. The remote driving and technical supervisor services of Section 1.14 rest on these laws.

| Item | United Kingdom: NUIC operator | Germany: technical supervisor |
|:-----|:-----|:-----|
| Legal basis | Automated Vehicles Act 2024 (NUIC operator licensing), Automated and Electric Vehicles Act 2018 (insurer liability) | Autonomous Driving Act (2021) |
| Role | An organization responsible for the safe and lawful operation of automated vehicles without a driver. | Supervises the technical state and safe operation of automated vehicles. |
| License and qualification | Must obtain a government license or approval. | Must meet qualification requirements and hold the relevant license. |
| Remote monitoring | Monitors the vehicle's state remotely while it operates automatically and responds when technical problems arise. | Monitors the vehicle remotely and takes emergency measures in abnormal situations, controlling or stopping the vehicle remotely if necessary. |
| Legal liability | Bears legal liability for accidents and problems and is obliged to take out insurance. | Ensures technical safety and legal compliance and bears legal liability for technical problems during operation. |
| Data and compliance | Records and retains operating data to cooperate with regulators and continuously updates software and hardware. | Records, analyzes, and reports technical state and operating data to regulators and regularly inspects and updates software and hardware. |

*Table 26. Comparison of the UK NUIC operator and the German technical supervisor*

> **Definition:** **No-user-in-charge (NUIC)** means operation in which no user inside the vehicle is responsible for driving. In this case, the organization that bears the responsibility in place of a driver is the NUIC operator.

> **Note:** Of the UK legal bases in Table 26, the Automated and Electric Vehicles Act 2018 set the liability structure in which the insurer compensates first when an accident occurs during automated driving [39], and licensing of NUIC operators was introduced in the later Automated Vehicles Act 2024 [40]. The technical supervisor under German law can only deactivate the vehicle remotely or approve alternative driving maneuvers proposed by the vehicle and is not a remote driver who continuously operates steering and acceleration from afar, so the "controlling or stopping the vehicle remotely" in Table 26 means such deactivation and maneuver approval [41].

What the two regimes share is that, where the driver has disappeared, a licensed person or organization is put in charge of remote monitoring, accident liability, and data recording. Such remote monitoring and intervention require V2N communication and the remote driving technology of Section 1.14, so laws and communication technology must develop together.

---

<br>

## Concept Applications

| Situation | Concept to apply |
|:-----|:-----|
| An automated vehicle approaching a signalized intersection needs to know how many seconds of green remain. | Find the signalGroup of its lane from MAP, and read the eventState, minEndTime, and likelyTime of that signal group from SPaT (Section 3.9). |
| The ego vehicle's camera cannot see a pedestrian emerging from behind a building. | The pedestrian is an object in an NLOS area, so recognize it through the PSM from the pedestrian's terminal or through sensor sharing messages (SDSM, CPM) from other vehicles or infrastructure (Sections 2.9 and 3.6). |
| When platooning trucks run ACC with radar only, the speeds of trucks further back fluctuate more. | This is a string stability problem caused by accumulated reaction delays, so use CACC, which receives the acceleration of the vehicle ahead directly through V2V (Section 1.10). |
| A vehicle in a merging lane wants to merge only after a mainline vehicle has surely agreed to yield. | Not Class B, which only announces intent, but Class C agreement-seeking communication, which obtains the other's agreement, is needed (Sections 1.3 and 3.2). |
| Someone wants to show an advertising video on the display of a moving vehicle. | Under KS C 5077, advertising information may not be provided as moving images while driving; only text, still images, and sound are allowed (Section 2.4). |
| A vehicle sends 2500 in the speed field of its BSM. | Interpret it as $2500 \times 0.02 = 50$ m/s, that is, 180 km/h (Section 3.7). |

*Table 27. Concept application cases*

**True/False Check:**

| Statement | Judgment and Reason |
|:-----|:-----|
| Class C (agreement-seeking) of SAE J3216 also applies to Level 2 vehicles. | **F.** At Levels 1 and 2, where a human drives, the system cannot guarantee an agreed action, so Classes C and D are not applicable. |
| V2X-based object recognition is unaffected by weather and lighting. | **T.** Objects send their own information through communication, so recognition performance does not vary with weather and lighting as it does for a camera. It is affected by the radio environment instead. |
| The BSM is transmitted over TCP on top of IP. | **F.** Safety messages are broadcast over WSMP without going through IP, to reduce latency and overhead. |
| A vehicle that receives only SPaT can know the signal for its own lane. | **F.** SPaT carries only the states by signal group, so MAP is needed to know which signal group the vehicle's lane belongs to. |
| A European CAM is always generated 10 times per second. | **F.** CAMs are generated at intervals of 100-1,000 ms depending on changes in heading, position, and speed, so a stationary vehicle sends only one per second. |
| In the POCF of platooning, V2V is mandatory and I2V is optional. | **T.** Platoon vehicles must communicate directly with each other, whereas the infrastructure only provides additional information. |

---

<br>

## Summary

| Concept | Key Summary |
|:-----|:-----|
| Connected automated vehicle (CAV) | A vehicle with both automated driving and connected functions, located where vehicle technology and C-ITS meet. |
| Day phases of the C2C-CC | Services are deployed step by step as Day 1 awareness driving (CAM, DENM), Day 2 sensing driving (CPM), and Day 3+ cooperative driving (MCM). |
| SAE J3216 | Divides cooperative driving automation into four classes: status-sharing (A), intent-sharing (B), agreement-seeking (C), and prescriptive (D); C and D apply only at Level 3 and above. |
| ITS and C-ITS | ITS is an informatization program applying electronics, information, and communication technologies to the transportation system, and C-ITS extends to safety through real-time information sharing between vehicles and infrastructure. |
| Truck platooning (ISO TPS) | The stable state is controlled by the PMCF and the transitions from forming to dissolving by the POCF, with V2V mandatory. |
| Remote driving | A technology that uploads vehicle video and sensor information and sends down control commands, requiring low latency and a high uplink data rate. |
| Connected car HMI | Manages the priority of information in an integrated way to prevent information overload, and KS C 5077 strictly restricts moving images while driving. |
| Connected car security | Wireless interfaces, physical ports, and in-vehicle networks are the main hacked points, and a 2018 analysis named V2X, the cloud, and over-the-air updates as the threats to come. |
| Fusion of sensors and V2X | Sensors provide fast and accurate short-range recognition and V2X provides NLOS and long-range recognition; fused, both longitudinal and lateral position errors are smallest. |
| Position of V2X messages | SAE J2735 messages sit in the message sublayer, and safety messages are broadcast over WSMP instead of IP. |
| Message exchange methods | There are three: information broadcast (WSM), localized data exchange (WSMP or IP after a WSA), and cloud-based exchange (IP after a WRA). |
| SAE J2735 | The US V2X message set dictionary, which defines messages in terms of data elements and data frames and encodes them with ASN.1 UPER. |
| BSM | The basic safety message that every vehicle typically broadcasts 10 times per second, carrying position, speed, heading, acceleration, brakes, and size in Part 1. |
| PVD | The probe data message that sends snapshots collected by a vehicle within the range of an RSU. |
| SPaT and MAP | MAP announces lane geometry and signal groups, and SPaT announces the phase and remaining time of each signal group; they are combined through the signalGroup number. |
| Laws on remote management | The United Kingdom assigns remote monitoring, accident liability, and data recording to NUIC operators, and Germany to technical supervisors. |

---

<br>

## Self-Check Questions

1. **Relationships among terms:** Explain the relationships among smart cars, connected cars, automated vehicles, CAVs, and C-ITS.

   <details>
   <summary>Answer</summary>

   The smart car is the broadest concept, covering vehicles with advanced sensors, electronic control, and information and communication technology, and it contains most automated vehicles and connected cars. An automated vehicle is one in which a system performs the driving task, and a connected car is one that exchanges data with the outside through communication. A CAV has both functions and lies where the two sets overlap. C-ITS is a transportation system in which vehicles and infrastructure share information in real time, and because the CAV also overlaps C-ITS, it lies where vehicle technology and transportation system technology meet.

   </details>

2. **Comparing classification schemes:** State the basis of the European C2C-CC Day 1, 2, 3+ and of the US SAE J3216 Classes A-D, and explain the direction common to the two classifications.

   <details>
   <summary>Answer</summary>

   The C2C-CC Day phases classify services by when they are deployed, that is, by technological maturity and deployment timing. Day 1 is awareness driving that announces status and events (CAM, DENM), Day 2 is sensing driving that shares objects detected by sensors (CPM), and Day 3+ is cooperative driving that shares and coordinates trajectories and maneuvers (MCM). The SAE J3216 Classes A-D classify by the depth of cooperation, that is, by what is exchanged: status-sharing, intent-sharing, agreement-seeking, and prescriptive. Both classifications point in the same direction, progressing from announcing status, through sharing intent, to agreement and coordination.

   </details>

3. **The SAE J3216 matrix:** State the difference between a Level 2 vehicle and a Level 4 C-ADS participating in Class B (intent-sharing), and explain why Class C is not applicable at Level 2.

   <details>
   <summary>Answer</summary>

   A Level 2 vehicle shares both longitudinal and lateral intent, but because a human supervises the driving task, the human may override that intent, so the cooperation is limited. A Level 4 C-ADS has full authority to decide actions, so the shared plan is actually carried out, and surrounding users can trust the plan to increase the reliability of their predictions. Class C means agreeing on actions with each other, and at Levels 1 and 2, where a human drives, the system cannot guarantee that the driver will actually perform the agreed action, so it is not applicable.

   </details>

4. **Platooning:** An ordinary car cuts into the middle of a platoon of trucks. State whether the PMCF or the POCF handles this event and explain what that function does. Also state which function and which cooperation class are needed when a new truck enters the platoon in the middle.

   <details>
   <summary>Answer</summary>

   A cut-in is an event that occurs in a platoon in the stable state, so the PMCF handles it. The PMCF widens the gaps of the vehicles behind to secure a safe distance from the cutting-in vehicle (OV), and restores the gaps when the vehicle leaves. A new truck entering the platoon is a transition of the platoon state (joining), so the POCF handles it. Entering in the middle requires the joining vehicle's request, the leading vehicle's permission, and notification of the other platoon vehicles to be exchanged, so it corresponds to Class C (agreement-seeking) of SAE J3216.

   </details>

5. **Communication for remote driving:** Explain what is sent on the uplink (vehicle to center) and the downlink (center to vehicle) in remote driving, and which performance matters more in each.

   <details>
   <summary>Answer</summary>

   The uplink carries 4K video and sensor data, so a high data rate matters; 3GPP specifies 25 Mbps in this direction. The downlink carries control commands such as steering and acceleration, so the data volume is small (1 Mbps), but a late command endangers the vehicle, so low latency and high reliability matter. 3GPP requires an end-to-end latency of 5 ms and a reliability of 99.999% for remote driving.

   </details>

6. **Effect of fusion:** State why the lateral RMSE of V2X in Table 15 is the largest at 0.50 m, and compute the lateral improvement of fusion over radar.

   <details>
   <summary>Answer</summary>

   V2X computes the relative position from the position that the other vehicle measured with GPS, so the GPS errors of both vehicles add up. Because a left-right position within a lane changes meaning with differences of tens of centimeters, GPS errors show up especially strongly in the lateral direction. The improvement over radar is $(0.26 - 0.12)/0.26 = 0.14/0.26 \approx 0.538$, that is, about 54%.

   </details>

7. **Message exchange methods:** State which exchange method electronic fee collection such as Hi-pass and the BSM each use, and explain the difference between the two methods.

   <details>
   <summary>Answer</summary>

   The BSM uses the information broadcast method: the sending vehicle keeps broadcasting WSMs without designating a receiver, with no connection setup, so the latency is the shortest. Electronic fee collection uses V2I localized data exchange: the RSU first advertises the toll collection service with a WSA, and the OBU then exchanges peer-to-peer data with the RSU over WSMP or IP. Broadcast is one-to-many, one-way delivery, whereas localized data exchange is a two-way exchange between a particular RSU and OBU after a service advertisement.

   </details>

8. **Interpreting a BSM:** The coreData of a BSM has speed = 1250, heading = 14400, accelSet.long = -500, and secMark = 12345. Convert each value into a physical quantity and describe the state of the vehicle.

   <details>
   <summary>Answer</summary>

   The speed is $1250 \times 0.02 = 25$ m/s, that is, $25 \times 3.6 = 90$ km/h. The heading is $14400 \times 0.0125 = 180^\circ$, which is south, 180° clockwise from north. The longitudinal acceleration is $-500 \times 0.01 = -5$ m/s², a strong deceleration. The secMark means that the message was generated 12.345 s into the current minute. This vehicle is driving south at 90 km/h while braking hard at -5 m/s², so following vehicles should raise a forward collision warning.

   </details>

9. **SPaT calculation:** The current time is 9:10:20.0, and a signal group has eventState red (stop-and-remain), minEndTime 6300, and likelyTime 6350. Compute the minimum and the most likely number of seconds remaining until the red ends.

   <details>
   <summary>Answer</summary>

   The current TimeMark is $(10 \times 60 + 20) \times 10 = 620 \times 10 = 6200$. The minimum remaining time is $(6300 - 6200)/10 = 10.0$ s, and the most likely remaining time is $(6350 - 6200)/10 = 15.0$ s. With this information, the vehicle can decelerate in advance to arrive around the start of green instead of stopping at the stop line.

   </details>

10. **Combining SPaT and MAP:** State what SPaT and MAP each tell, and explain through which field the two messages are linked. Also state why the two messages are broadcast at different periods.

    <details>
    <summary>Answer</summary>

    MAP tells the lane geometry of the intersection (lists of centerline points), the connections between lanes, and the signal group number controlling each connection. SPaT tells the current phase (eventState) of each signal group and when the phase changes (timing). The vehicle links the two messages by finding the signalGroup in the connectsTo of its lane in MAP and reading the MovementState with the same signalGroup in SPaT. The intersection geometry does not change unless there is construction, so about once per second is enough for MAP, whereas the signal state changes every moment, so SPaT is broadcast frequently, about 10 times per second.

    </details>

11. **Laws on remote management:** State three responsibilities shared by the UK NUIC operator and the German technical supervisor.

    <details>
    <summary>Answer</summary>

    First, they monitor driverless vehicles remotely and respond when technical problems or abnormal situations arise. Second, they bear legal liability for accidents and technical problems during operation and, for that purpose, must meet license or qualification requirements. Third, they record and retain operating data and technical state to cooperate with regulators, and regularly inspect and update software and hardware.

    </details>

---

<br>

## References

1. SAE International, *Taxonomy and Definitions for Terms Related to Driving Automation Systems for On-Road Motor Vehicles*, SAE J3016_202104, 2021.
2. CAR 2 CAR Communication Consortium, *Guidance for Day 2 and Beyond Roadmap*, C2CCC_WP_2072, Version 1.2, 2021. https://www.car-2-car.org/fileadmin/documents/General_Documents/C2CCC_WP_2072_RoadmapDay2AndBeyond_V1.2.pdf
3. ETSI EN 302 637-2 V1.4.1, *Intelligent Transport Systems (ITS); Vehicular Communications; Basic Set of Applications; Part 2: Specification of Cooperative Awareness Basic Service*, 2019.
4. ETSI EN 302 637-3 V1.3.1, *Intelligent Transport Systems (ITS); Vehicular Communications; Basic Set of Applications; Part 3: Specifications of Decentralized Environmental Notification Basic Service*, 2019.
5. ETSI TS 103 324 V2.1.1, *Intelligent Transport Systems (ITS); Vehicular Communications; Basic Set of Applications; Collective Perception Service*, 2023.
6. ETSI TS 103 300-3, *Intelligent Transport Systems (ITS); Vulnerable Road Users (VRU) awareness; Part 3: Specification of VRU awareness basic service*.
7. ETSI TS 103 301, *Intelligent Transport Systems (ITS); Vehicular Communications; Basic Set of Applications; Facilities layer protocols and communication requirements for infrastructure services*.
8. SAE International, *Taxonomy and Definitions for Terms Related to Cooperative Driving Automation for On-Road Motor Vehicles*, SAE J3216_202107, 2021.
9. 국토교통부, 차세대 지능형 교통체계(C-ITS) 서비스 소개 자료.
10. 한국자동차연구원, 자동차 산업과 ITS 산업 비교, 자율주행차 레벨별 부품 구성 전망 자료.
11. Ministry of Land, Infrastructure, Transport and Tourism (MLIT), Japan, "ASV (Advanced Safety Vehicle)." https://www.mlit.go.jp/jidosha/anzen/01asv/
12. ISO 4272:2022, *Intelligent transport systems - Truck platooning systems (TPS) - Functional and operational requirements and test procedures*, International Organization for Standardization, 2022.
13. G. J. L. Naus, R. P. A. Vugts, J. Ploeg, M. J. G. van de Molengraft, and M. Steinbuch, "String-stable CACC design and experimental validation: A frequency-domain approach," *IEEE Transactions on Vehicular Technology*, vol. 59, no. 9, pp. 4268-4279, 2010.
14. T. Robinson, E. Chan, and E. Coelingh, "Operating platoons on public motorways: An introduction to the SARTRE platooning programme," in *Proc. 17th ITS World Congress*, Busan, Korea, 2010.
15. Mercedes-Benz Group, "Mercedes-Benz receives world's first internationally valid system approval for conditionally automated driving," press release, Dec. 2021. https://group.mercedes-benz.com/innovation/product-innovation/autonomous-driving/system-approval-for-conditionally-automated-driving.html
16. UNECE, *UN Regulation No. 157: Uniform provisions concerning the approval of vehicles with regard to Automated Lane Keeping Systems*, 2021.
17. 3GPP TS 22.186, *Enhancement of 3GPP support for V2X scenarios; Stage 1*, Release 16.
18. Frost & Sullivan, *Global Connected Car Market Outlook, 2019*, 2019.
19. Frost & Sullivan, *Global Connected Car Market Outlook, 2020*, 2020.
20. J. Engström, J. Arfwidsson, A. Amditis, L. Andreone, K. Bengler, P. C. Cacciabue, W. Janssen, H. Kußmann, and F. Nathan, "Towards the automotive HMI of the future: Mid-term results of the AIDE project," in *Advanced Microsystems for Automotive Applications 2006*, Springer, 2006. https://doi.org/10.1007/3-540-33410-6_28
21. KS C 5077:2014, 자동차 디스플레이 장치: 운전자 인터페이스 요구사항, 국가기술표준원, 2014.
22. IEEE Std 1609.2-2022, *IEEE Standard for Wireless Access in Vehicular Environments - Security Services for Application and Management Messages*, 2022.
23. Frost & Sullivan, *Analysis of ADAS Market in Europe*, 2014.
24. Frost & Sullivan, *Global Shared and Autonomous Mobility Industry Outlook, 2020*, 2020.
25. F. Lambert, "Tesla announces it's moving away from ultrasonic sensors in favor of 'Tesla Vision'," *Electrek*, Oct. 4, 2022. https://electrek.co/2022/10/04/tesla-moving-away-ultrasonic-sensors-in-favor-tesla-vision/
26. Honda R&D Americas, "US-EU V2V/V2I standards compare/contrast" and "CAM-BSM compare & contrast: Overview," 2013.
27. K. Sjöberg, P. Andres, T. Buburuzan, and A. Brakemeier, "Cooperative intelligent transport systems in Europe: Current deployment status and outlook," *IEEE Vehicular Technology Magazine*, vol. 12, no. 2, pp. 89-97, 2017.
28. Delphi Automotive, presentation at the Automated Vehicles Symposium.
29. U.S. Department of Transportation, ITS Joint Program Office, presentation material at the Automated Vehicles Symposium.
30. J. B. Kenney, "Dedicated short-range communications (DSRC) standards in the United States," *Proceedings of the IEEE*, vol. 99, no. 7, pp. 1162-1182, 2011.
31. JMC Rota, presentation at the SIP-adus Workshop 2021, Breakout Workshop: Connected Vehicles, 2021.
32. SAE International, *V2X Communications Message Set Dictionary*, SAE J2735.
33. SAE International, *On-Board System Requirements for V2V Safety Communications*, SAE J2945/1_201603, 2016.
34. SAE International, *V2X Sensor-Sharing for Cooperative and Automated Driving*, SAE J3224_202208, 2022.
35. ETSI TS 102 637-1, -2, -3, *Intelligent Transport Systems (ITS); Vehicular Communications; Basic Set of Applications; Parts 1-3*, 2010-2011.
36. 국가기술표준원, KS R 1600-1\~7, 협력형 자율주행 시스템을 위한 V2X 메시지 명세.
37. 산업통상자원부 국가기술표준원, "데이터 표준화로 자율주행 상용화 목표 순항 중," 보도자료, 2023-06-26. https://m.korea.kr/briefing/pressReleaseView.do?newsId=156577006
38. AASHTO, ITE, NEMA, and SAE, *Connected Intersections (CI) Implementation Guide*, CTI 4501 v01.01, Institute of Transportation Engineers, 2022. https://www.ite.org/ITEORG/assets/File/Standards/CTI%204501v0101.pdf
39. *Automated and Electric Vehicles Act 2018*, United Kingdom, 2018. https://www.legislation.gov.uk/ukpga/2018/18
40. *Automated Vehicles Act 2024*, United Kingdom, 2024. https://www.legislation.gov.uk/ukpga/2024/10
41. *Gesetz zur Änderung des Straßenverkehrsgesetzes und des Pflichtversicherungsgesetzes - Gesetz zum autonomen Fahren*, *Bundesgesetzblatt*, Teil I, p. 3108, Germany, 2021.
