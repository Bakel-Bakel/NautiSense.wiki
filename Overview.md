# 📘 NautiSense Project Overview

## 🎯 Purpose and Use Case

**NautiSense** (short for *“Nautical Sense”*) is a smart real-time ship motion monitoring system designed to measure and analyze a vessel’s motion and the forces acting on it due to waves.  
It captures multiple degrees of freedom in a ship’s behavior, including:

- 🔼 **Heave** (vertical motion)
- 🔄 **Roll** (side-to-side tilt)
- ↔️ **Pitch** (fore-and-aft tilt)
- 🌊 **External wave loading** on the hull

By capturing this data in real time, NautiSense improves **situational awareness**, **safety**, and **decision-making** during maritime operations. The system helps:

- Mariners make informed decisions (e.g. speed/course adjustments)
- Engineers log data for design validation or incident analysis
- Researchers conduct performance assessments in various sea states

---

## 👥 Intended Users and Audience

NautiSense is built for **professionals across the maritime sector**, including:

- 🧑‍✈️ **Onboard Crew**  
  Ship captains, navigators, and engineers who need live insight into motion conditions.  
  Example: an engineer may secure machinery when roll angle spikes.

- 🏢 **Shore-based Teams**  
  Fleet managers, safety officers, and superintendents who monitor vessel status remotely and use motion data for operational decisions.

- 🧪 **Researchers & Naval Architects**  
  Ideal for testing in towing tanks or during R&D projects focused on seakeeping or hull performance.

> NautiSense acts as a **“smart maritime companion”** for safe and efficient vessel operation.

---

## 🧠 System Architecture and Key Features

### 🔧 High-Level Architecture

NautiSense integrates **embedded sensing**, **edge computing**, and a **visual web dashboard**.  
The stack includes:

- **C++** for sensor interface and real-time processing (≈92% of repo)
- **Python** for backend sensor handling
- **React + JavaScript** for the user-facing dashboard

---

### 📁 Repository Components

- `vessel/` – Core shipboard C++ modules:
  - IMU reading, filtering, and computing roll/pitch/heave
  - Wave force estimation and threshold alerts

- `net/` – Networking code:
  - Handles real-time communication between devices and UI

- `ns_frontend/` – React web app:
  - Shows 3D ship orientation, real-time graphs, sensor alerts
  - Built with Node.js, Socket.IO, and Three.js (via react-three-fiber)

- `towingTank/` – Calibration & validation:
  - Tools for lab testing in wave tanks with scale models

- `tests/` – Scripts and utilities for system validation

---

## 🌟 Key Features

### 🔄 Real-Time Motion Tracking
- Captures **pitch, roll, heave** continuously
- Uses IMUs and fusion algorithms for stable data
- Triggers alerts on extreme motion

### 🌊 Wave Load Analysis
- Estimates external wave forces on hull
- Supports structural stress awareness and safety thresholds

### 🖥️ Dashboard & Visualization
- Interactive GUI with real-time telemetry
- 3D ship orientation view
- Ideal for bridge or control room display

### 📡 Logging & Connectivity
- Logs sensor data in `.csv` and `.txt` formats
- Streams data to front-end or cloud
- Compatible with maritime IoT platforms

### 🧩 Modularity & Extensibility
- Sensor, network, and UI modules are decoupled
- Future integration possible:
  - Wave radar
  - Predictive analytics (e.g., motion forecasting)
  - AI-based navigation advisory

---

## 🧭 Summary

NautiSense is an open, extensible platform offering **comprehensive real-time insights** into ship motion.  
Its combination of embedded sensor processing, live visualization, and smart networking:

- Improves operational awareness
- Enables shore-to-ship support
- Supports maritime innovation

> ⚓ NautiSense empowers the future of smart marine operations.
