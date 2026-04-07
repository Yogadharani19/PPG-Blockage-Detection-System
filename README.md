# PPG Blockage Detection System

## 📌 Overview
This project is a non-invasive system to detect blood flow blockage using multiple PPG sensors. It is designed and simulated using Proteus with Arduino.

## ⚙️ Components Used
- Arduino Uno
- PPG Sensors (6)
- Signal Conditioning Circuit
- Virtual Terminal / Graph in Proteus

## 🧠 Working Principle
The system measures pulse signals from different positions and calculates:
- PAT (Pulse Arrival Time)
- PTT (Pulse Transit Time)

Based on delay variations, blockage is classified as:
- No Blockage
- Initial
- Intermediate
- Severe

## 📊 Output
Graphical waveform output is generated in Proteus to analyze pulse signals.

## 📷 Results
### Circuit Diagram
![Circuit](Images/circuit.png)

### Graph Output
![Graph](Images/graph.png)

## ▶️ How to Run
1. Open Proteus project file
2. Load Arduino `.ino` file
3. Run simulation
4. Observe graph output

## 🚀 Future Improvements
- Real-time hardware implementation
- IoT integration
- Mobile app monitoring
