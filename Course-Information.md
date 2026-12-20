# Course Information

[Repository Guide](README.md) | [English](Course-Information.md) | [한국어](Course-Information.ko.md)

> **Last Updated:** 2026-12-20

## Table of Contents

- [1. Instructor, Teaching Assistant, and Research Lab](#1-instructor-teaching-assistant-and-research-lab)
- [2. Schedule and Class Format](#2-schedule-and-class-format)
- [3. Assessment](#3-assessment)
- [4. Course Policies](#4-course-policies)
- [5. Weekly Plan and Progress](#5-weekly-plan-and-progress)
- [6. References](#6-references)

---

<br>

## 1. Instructor, Teaching Assistant, and Research Lab

- **Instructor:** Prof. Si-bok Yu (유시복)
- **Teaching Assistant:** 주철우
- **Office Hours:** Weekdays after 6 p.m., and the professor's office is Building 12, Korea Automotive Technology Institute.

---

<br>

## 2. Schedule and Class Format

- **Course Description:** This course covers wired in-vehicle communication and wireless communication linked with C-ITS, which are needed for the control, sensor processing, and software development of autonomous vehicles. Students study the need for, types, connection structures, and use of wired communication for vehicles with a focus on how to use CAN communication, as well as the concepts and types of vehicular wireless communication such as V2I and V2V, cooperative automated driving systems linked with C-ITS infrastructure, and the direction of development in future mobility. The course also introduces the major automotive research institutes of Korea, Japan, the United Kingdom, and France, and includes basic material so that students without background knowledge of communication can take it.
- **Course Type:** Major Elective
- **Department:** Department of Autonomous Mobility. As a shared course of the DSC Shared University (Daejeon-Sejong-Chungnam Regional Innovation Platform), it is also offered by the Autonomous Driving Systems major under `DSC-211012`.
- **Prerequisites:** None
- **Credits:** 3 (3 hours per week)
- **Class Times:** Saturday period 2
- **Classroom:** Accelerator ICT Convergence Building, Room 324
- **Class Format:** The course ran as an online MOOC of the DSC Shared University, and each week's video lectures were divided into three sessions. The activity types are lectures and quizzes, and the class methods are allocated as 90% lectures and 10% experiments and lab exercises.
- **Course Website:** The video lectures were taken on the LMS operated by Chungnam National University.

---

<br>

## 3. Assessment

| Item | Weight |
|:-----|-----:|
| Attendance | 10% |
| Midterm Exam | 40% |
| Final Exam | 40% |
| Assignments | 10% |

- **Grading:** Assessment scores are not disclosed.
- **Assignments:** Assignments are distributed as needed, and three were given. Their handouts consist of essay questions on the material of weeks 2 and 3, weeks 4 and 5, and weeks 6, 7, and 8, respectively. The handouts and the assignment explanations are in the [`Coursework` index](Coursework/README.md).
- **Midterm Exam:** Held as an online exam over 24 hours, from the release of the questions to the submission of the answers, 2025-04-26 (Sat) 18:00 ~ 04-27 (Sun) 18:00. It consisted of 10 written questions, including concept explanations, drawings, and a CRC calculation.
- **Midterm Exam Scope:** from the `1주차 자율주행통신시스템` deck through the `7주차 자율주행통신시스템` deck, that is, Weeks 1-7.
- **Final Exam:** Held in the same format as the midterm exam over 24 hours, 2025-06-13 (Fri) 18:00 ~ 06-14 (Sat) 18:00. It consisted of problems that compute a lane function, a steering angle, and a steering input CAN signal in turn from camera lane information given as CAN signals, and written questions on CAN frames, V2X message standards, and C-V2X.
- **Final Exam Scope:** from the `9주차 자율주행통신시스템` deck through the `14주차 자율주행통신시스템` deck, that is, Weeks 9-14.

---

<br>

## 4. Course Policies

- **Attendance:** Attendance is checked.

---

<br>

## 5. Weekly Plan and Progress

| Week | Class Dates (Sat) | Planned Topic | Lecture Decks Covered |
|:-----|:-----|:-----|:-----|
| W01 | 3/8 | Transformation into Future Vehicles and the Need for Automotive Communication | 1주차 자율주행통신시스템 |
| W02 | 3/15 | Changes in Vehicle Architecture and Industry Transformation | 2주차 자율주행통신시스템 |
| W03 | 3/22 | Introduction to the CAN Bus: Concepts and Use Cases | 3주차 자율주행통신시스템<br>자율차통신강의_부록_자율차구성<br>Assignment 1 |
| W04 | 3/29 | Data Communication: Overview, Transmission Media, and Data Communication Methods | 4주차 자율주행통신시스템<br>자율차통신강의_부록_JARI |
| W05 | 4/5 | Data Communication: Protocols and Layered Architecture | 5주차 자율주행통신시스템<br>Assignment 2 |
| W06 | 4/12 | Data Communication: Topologies | 6주차 자율주행통신시스템<br>자율차통신강의_부록_MIRA |
| W07 | 4/19 | Data Communication: LLC, MAC, and CSMA/CD | 7주차 자율주행통신시스템 |
| W08 | 4/26 | Midterm exam | Midterm exam |
| W09 | 5/3 | In-Vehicle Networks in Detail: LIN, FlexRay, Ethernet, and CAN | 9주차 자율주행통신시스템<br>Assignment 3 |
| W10 | 5/10 | CAN Practice for Autonomous Vehicles | 10주차 자율주행통신시스템 |
| W11 | 5/17 | Autonomous Driving V2X Communication Technology: Technology Overview and Development Cases in the United States | \[학습자료\]\[11-1\] 커넥티드 자율주행 개요 및 기술 분류<br>\[학습자료\]\[11-2\] 커넥티드 자율주행의 활용과 특성<br>\[학습자료\]\[11-3\] 커넥티드 자율주행 차량용 V2X 메시지 |
| W12 | 5/24 | Autonomous Driving V2X Communication Technology: Development Cases in Korea, Europe, and Japan and an Overview of Wireless Communication Technology | \[학습자료\]\[12-1\] 각국의 커넥티드 자율주행 - 미국<br>\[학습자료\]\[12-2\] 각국의 커넥티드 자율주행 - 유럽과 일본<br>\[학습자료\]\[12-3\] 각국의 커넥티드 자율주행 - 한국 |
| W13 | 5/31 | Autonomous Driving V2X Communication Technology: DSRC and WAVE | \[학습자료\]\[13-1\] 자율주행 무선통신 기술 개요 - OSI Layer, Physical Layer, Datalink Layer, Network Layer<br>\[학습자료\]\[13-2\] 자율주행 무선통신 - DSRC, WLAN<br>\[학습자료\]\[13-3\] 자율주행 무선통신 - WAVE<br>자율차통신강의_부록_UTAC |
| W14 | 6/7 | Autonomous Driving V2X Communication Technology: C-V2X, CALM, and Legal Systems | 14주차 자율주행통신시스템 |
| W15 | 6/14 | Final exam | Final exam |

---

<br>

## 6. References

| Type | Contents |
|:-----|:-----|
| Lecture Materials | Weekly PPT lecture materials (the main textbook) and video lectures provided by the instructor, and appendix materials introducing research institutes and the physical composition of autonomous vehicles |
| Main Sources Cited in the Lecture Materials | KATECH materials, Networking for Control & Automation, Frost & Sullivan's Global Connected Car Market Outlook and Global Autonomous Driving Industry Outlook, C2C-CC reports, SAE J2735, SAE J3216, 3GPP TR 36.885, ITU-R M.2083, ISO TC204 WG14 materials, JARI AAI Summit presentations, the SIP-adus R&D Plan, U.S. Department of Transportation (U.S. DOT) materials, Bosch, IT Wiki, 모두의 네트워크 |
| Supplementary-Unit Reference | No university course devoted to in-vehicle networks was found, so Chapters 15 and 16 and the supplement boxes of Week 9 follow public specifications and original papers. Chapter 15 follows the public AUTOSAR R23-11 specifications (SOME/IP, SOME/IP-SD, DCM, CanTp, DoIP), the Linux kernel ISO-TP documentation and source, and the IANA port registry; Chapter 16 follows the AUTOSAR SecOC specifications (R23-11), NIST SP 800-38B, vehicle attack studies (Koscher et al. 2010, Checkoway et al. 2011, Miller and Valasek 2015, Cho and Shin 2016), UN R155, IEEE 802.1 Working Group material on MACsec (802.1AE), RFC 9846, and a paper comparing security risk analysis methods for automotive systems; and the supplement boxes of Week 9 follow material from the IEEE P802.3cg working group, UNH-IOL, and CiA. The sources used in each unit are listed in that unit's references. |
