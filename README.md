# Bluetooth-Based Smart Attendance System

An automated, localized attendance tracking application designed to streamline roll-calling using Bluetooth Low Energy (BLE) technology. The system automatically detects and registers presence when a user is within the designated zone, logging data securely in real-time.

---

## 🛠️ Tech Stack & Architecture

* **Frontend / Mobile App:** React Native
* **Database & Backend:** Supabase (Real-time database & authentication)
* **Core Technology:** Bluetooth Low Energy (BLE) / Beacon scanning protocols

---

## 🚀 Key Features

* **Automated Logging:** Eliminates manual roll calls by tracking attendance via proximity.
* **Secure Verification:** Uses unique BLE broadcasting tokens to prevent proxy attendance tracking.
* **Real-time Synchronization:** Instantly updates and syncs student attendance records directly into a Supabase database cluster.

---

## 📁 Repository Structure

```text
├── App/                # React Native application source code
├── components/         # Reusable UI modules (BLE scanner, UI buttons)
├── config/             # Database connections and API initialization
└── README.md           # Project documentation
