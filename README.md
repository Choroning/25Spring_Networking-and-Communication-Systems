# [Spring 2025] Networking and Communication Systems

![Last Commit](https://img.shields.io/github/last-commit/Choroning/25Spring_Networking-and-Communication-Systems)
![Languages](https://img.shields.io/github/languages/top/Choroning/25Spring_Networking-and-Communication-Systems)

This repository archives lecture notes and coursework for the Networking and Communication Systems course.

*Author: Cheolwon Park (Korea University Sejong, CSE) - Year 2 (Sophomore) as of 2025*
<br><br>

## 📑 Table of Contents

- [About This Repository](#about-this-repository)
- [Course Information](#course-information)
- [Prerequisites](#prerequisites)
- [Repository Structure](#repository-structure)
- [License](#license)

---


<br><a name="about-this-repository"></a>
## 📝 About This Repository

- `Lecture-Notes/` holds lecture notes by week (`Week##`), and the several lecture decks and appendices covered in one week are organized together in that week's single lecture note.
- `Ch15` is a supplementary unit on SOME/IP and vehicle diagnostic communication (UDS, DoIP), which were not taught in class, so it does not correspond to any week of the [progress table](Course-Information.md#5-weekly-plan-and-progress).
- `Ch16` is a supplementary unit on vehicle network security (SecOC, intrusion detection, MACsec, UN R155), which was not taught in class, so it does not correspond to any week of the progress table.
- `Coursework/` holds the three assignment handouts and the assignment explanations.
- Every lecture note and assignment explanation comes as an English (`.md`) and Korean (`.ko.md`) pair.

> **🤖 Use of Generative AI Tools**
> This repository uses [Claude Code](https://claude.ai/download) for documentation.

<br><a name="course-information"></a>
## 📚 Course Information

- **Semester:** Spring 2025 (March - June)
- **Affiliation:** Korea University Sejong

| Course&nbsp;Code| Course            | Type          | Instructor      | Department                              |
|:----------:|:------------------|:-------------:|:---------------:|:----------------------------------------|
|`DAMO423-00`|NETWORKING AND COMMUNICATION SYSTEMS|Major Elective|Prof. Si-bok&nbsp;Yu|Department of Autonomous Mobility|

### Course Overview

A major elective course on the wired in-vehicle communication of autonomous vehicles (CAN, LIN, FlexRay, automotive Ethernet) and V2X wireless communication linked with C-ITS (DSRC, WAVE, C-V2X, CALM), starting from the basics of data communication. The instructor, schedule, assessment, course policies, and progress are in the [course information document](Course-Information.md).

<br><a name="prerequisites"></a>
## ✅ Prerequisites

- No prerequisite course is designated.
- The course covers the basics of data communication and networking so that students without background in communication can take it.

- **💻 Development Environment**

| Tool | Company |  OS  | Notes |
|:-----|:-------:|:----:|:------|
|Hancom Office Hangul|Hancom Inc.|macOS|writing the assignment reports|

<br><a name="repository-structure"></a>
## 🗂 Repository Structure

```plaintext
25Spring_Networking-and-Communication-Systems
├── Lecture-Notes               Lecture notes by week
├── Coursework                  Assignment handouts and explanations
├── images                      Figures in the lecture notes and assignment explanations
├── Course-Information.ko.md    Course operations
├── Course-Information.md
├── LICENSE                     Documentation license (CC BY-NC-SA 4.0)
├── LICENSE-CODE                Code license (PolyForm Noncommercial 1.0.0)
├── README.ko.md
└── README.md
```

The units are listed in the [`Lecture-Notes` index](Lecture-Notes/README.md), and the assignments in the [`Coursework` index](Coursework/README.md).

<br><a name="license"></a>
## 🤝 License

The documents in this repository (lecture notes, explanations, and summary sheets) are licensed under [CC BY-NC-SA 4.0](LICENSE), and the code under [PolyForm Noncommercial 1.0.0](LICENSE-CODE). Figures and example code taken from lecture slides and textbooks, as well as assignment handouts and template code distributed by the course, belong to their original authors and are not covered by these licenses.

---
