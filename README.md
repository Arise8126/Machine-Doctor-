# Machine-Doctor-
# 🏭 Machine Doctor
### AI-Based Self-Learning Predictive Maintenance Platform for MSMEs

![Machine Doctor Banner](assets/banner.png)

## 📌 Overview

Machine Doctor is an AI-powered predictive maintenance platform designed specifically for **Micro, Small, and Medium Enterprises (MSMEs)**. The system continuously monitors industrial machines using vibration, temperature, and current sensors to identify abnormal operating conditions before machine failure occurs.

Unlike conventional monitoring systems that rely only on fixed thresholds, Machine Doctor uses a **self-learning approach** to understand each machine's normal operating behavior and detect deviations that may indicate potential faults.

The platform helps industries reduce machine downtime, lower maintenance costs, improve energy efficiency, and extend equipment life.

---

# 🎯 Problem Statement

Many MSMEs still depend on reactive maintenance, repairing machines only after a breakdown occurs.

This results in:

- Unexpected production downtime
- High maintenance costs
- Energy wastage
- Reduced machine lifespan
- Delayed customer deliveries
- Poor maintenance documentation

Existing predictive maintenance solutions are often expensive and designed for large industries, making them difficult for MSMEs to adopt.

---

# 💡 Proposed Solution

Machine Doctor provides an affordable AI-powered predictive maintenance system capable of:

- Continuous Machine Health Monitoring
- AI-Based Fault Diagnosis
- Intelligent Maintenance Recommendations
- Spare Parts Prediction
- Energy Loss Detection
- Machine Digital Passport
- Remaining Useful Life (RUL) Prediction
- Android & Web Dashboard

---

# 🚀 Key Features

✅ Real-Time Machine Health Monitoring

✅ Adaptive Self-Learning AI

✅ Early Fault Detection

✅ Predictive Maintenance Recommendations

✅ Spare Parts Prediction

✅ Energy Consumption Analysis

✅ Remaining Useful Life Prediction

✅ Machine Digital Passport

✅ Cloud Dashboard (Optional)

✅ Android Monitoring Application

---

# ⚙️ System Architecture

```
Industrial Machine
        │
        ▼
──────────────────────────
Vibration Sensor (ADXL345)
Temperature Sensor (DS18B20)
Current Sensor (ACS712)
──────────────────────────
        │
        ▼
ESP32 Controller
        │
        ▼
Signal Processing
        │
        ▼
Adaptive Self-Learning AI
        │
        ▼
Machine Health Analysis
        │
        ▼
Fault Diagnosis
        │
        ▼
Maintenance Recommendation
        │
        ▼
Dashboard / Mobile App
```

---

# 🧠 AI Workflow

The AI module performs the following tasks:

1. Collects sensor data.
2. Learns normal machine behavior.
3. Compares live data with historical data.
4. Detects abnormal changes.
5. Predicts possible faults.
6. Calculates machine health score.
7. Generates maintenance recommendations.
8. Estimates remaining useful life.
9. Displays results on the dashboard.

---

# 🛠 Hardware Components

| Component | Purpose |
|------------|---------|
| ESP32 | Main Controller |
| ADXL345 | Vibration Monitoring |
| DS18B20 | Temperature Monitoring |
| ACS712 | Current Measurement |
| OLED Display | Local Status Display |
| Wi-Fi Module | Dashboard Communication |

---

# 💻 Software Stack

- Arduino IDE
- ESP32
- Python
- Firebase (Optional)
- TensorFlow Lite (Future)
- FFT Signal Processing
- Android Studio
- Java
- Web Dashboard

---

# 📊 Dashboard Features

- Machine Health Score
- Live Sensor Data
- Fault Prediction
- Maintenance Recommendation
- Energy Usage
- Spare Parts Status
- Remaining Useful Life
- Machine History

---

# 📱 Applications

- Electric Motors
- Pumps
- Compressors
- Textile Machines
- CNC Machines
- Conveyor Systems
- Rice Mills
- Manufacturing Industries
- Machine Shops
- Packaging Industries

---

# 📈 Advantages

- Low Cost
- Easy Installation
- Retrofit Existing Machines
- AI-Assisted Maintenance
- Energy Saving
- Reduced Downtime
- Increased Machine Life
- Industry 4.0 Ready

---

# 💰 Estimated Prototype Cost

| Component | Cost (₹) |
|------------|---------:|
| ESP32 | 600 |
| ADXL345 | 300 |
| DS18B20 | 150 |
| ACS712 | 250 |
| OLED Display | 300 |
| PCB & Wiring | 1000 |
| Enclosure | 900 |

**Total Prototype Cost:** **₹3,500 – ₹5,000**

---

# 🔮 Future Scope

- Cloud-Based Analytics
- Digital Twin Integration
- Predictive Inventory Management
- ERP Integration
- Voice Assistant for Technicians
- Multi-Machine Monitoring
- Edge AI Deployment

---

# 📸 Prototype

> Add prototype images inside the `/assets` folder.

Example:

```
assets/
│── prototype.png
│── dashboard.png
│── architecture.png
│── block_diagram.png
```

---

# 👨‍💻 Team

**Project Name:** Machine Doctor

**Domain:** Industry 4.0 | Artificial Intelligence | IoT | Predictive Maintenance

---

# 📄 License

This project is developed for educational, research, and MSME Innovation Hackathon purposes.

---

## ⭐ Support

If you found this project useful, please ⭐ star this repository and contribute to future improvements.

---

**Machine Doctor — Smart Machines, Smarter Maintenance.**
