# 🎖️ Military Simulator
### A Tactical Decision-Making & Military Training Simulation

A scenario-based military simulation developed using **Godot Engine 4 and GDScript**, designed to demonstrate tactical decision-making, situational awareness, and communication challenges in military operations.

The simulator places users in a military operational environment where they must interpret incoming reports, respond to changing battlefield situations, and make decisions despite delayed, missing, or unreliable information.

---

## 📌 Project Overview

Real-world military operations often involve incomplete intelligence, delayed communication, and conflicting field reports. These conditions make coordination and decision-making challenging for commanders.

This project demonstrates these challenges through an interactive simulation environment featuring multiple operational locations and scripted communication disruptions.

The objective is to create a realistic training-oriented environment where users can understand how communication failures affect military coordination and operational decisions.

## ✨ Key Features

- **Interactive Military Environment:** Explore a military simulation environment with multiple operational locations.
- **Scenario-Based Training:** Experience structured military scenarios with predefined events.
- **Communication Delays:** Simulates delayed information delivery between operational locations.
- **Lost Communication Reports:** Demonstrates the impact of missing or undelivered messages.
- **System Event Monitoring:** Displays important simulation events and operational updates.
- **Time-Based Events:** Triggers scenario events according to a predefined timeline.
- **Tactical Decision-Making:** Understand the challenges of making decisions with incomplete information.

## 🎮 Current Scenario: The Missing Report

The first demonstration scenario, *The Missing Report*, focuses on communication failures between operational units.

### Operational Locations

| Location | Role |
|---|---|
| P1 – Command Center | Central operational coordination |
| P2 – Village | Field operational location |
| P3 – Forest | Remote operational location |

### Scenario Timeline

| Simulation Time | Event |
|---|---|
| 02:00 | Initial operational report |
| 03:00 | Communication delay of 10 seconds |
| 04:00 | Message delivery failure |

These events demonstrate how delayed or missing reports can affect situational awareness and coordination.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Godot Engine 4 | Game development engine |
| GDScript | Simulation logic and scripting |
| Linux | Development and testing environment |

## 📂 Project Structure

```text
Military-Simulator/
│
├── assets/
│   ├── images/
│   ├── audio/
│   └── environment/
│
├── scenes/
│   ├── main/
│   ├── locations/
│   └── scenarios/
│
├── scripts/
│   ├── player/
│   ├── systems/
│   └── events/
│
├── project.godot
└── README.md
```

*The structure above is illustrative; adjust it to match your actual repository.*

## 🚀 Getting Started

### Prerequisites

- Godot Engine 4.x
- Linux, Windows, or another supported operating system
- Git

### Installation

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd Military-Simulator
```

3. Open Godot Engine.

4. Select **Import** and locate the `project.godot` file.

5. Run the project using the Play button.

## 🎯 Project Objectives

- Demonstrate communication challenges in military operations.
- Explore the impact of incomplete and delayed information.
- Understand coordination between geographically separated operational units.
- Provide an interactive environment for tactical decision-making.
- Demonstrate the importance of situational awareness during uncertain operational conditions.

## 🔮 Future Improvements

- Multiplayer coordination between operational units.
- Dynamic battlefield event generation.
- More complex multi-domain scenarios.
- Advanced communication degradation models.
- Instructor dashboard for monitoring simulation activities.
- Automated After-Action Review (AAR) reports.
- Performance and decision-making analysis.

## 📸 Screenshots & Gameplay

Screenshots and gameplay demonstrations will be added here.

```text
screenshots/
├── main-menu.png
├── military-base.png
├── command-center.png
└── scenario-gameplay.png
```

## 👨‍💻 Development

Developed as an individual project at the **AICTE IDEA Lab, LNCT Bhopal**.

The project focuses on applying game development and simulation technologies to demonstrate military operational challenges in a controlled training environment.

## 📄 Disclaimer

This project is an educational simulation prototype. It is intended for demonstration and training purposes and does not represent an operational military system.

---

**Built with Godot Engine 4 | GDScript | Linux**
