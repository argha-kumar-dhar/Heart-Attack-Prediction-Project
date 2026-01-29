# ❤️ Heart Attack Risk Prediction System Using Arduino

![Platform: Arduino](https://img.shields.io/badge/Platform-Arduino-blue)
![Domain: Biomedical](https://img.shields.io/badge/Domain-Biomedical-green)
![Status: Prototype](https://img.shields.io/badge/Status-Prototype-orange)

## 📌 Project Overview
A real-time **Heart Attack Risk Prediction System** built using Arduino UNO that monitors **heart rate (BPM)** and **body temperature**, compares them with predefined safe ranges, evaluates risk level, and generates an **instant alert using a buzzer** while displaying live status on a **16×2 LCD display**.

The system uses ECG signal processing and digital temperature sensing for continuous physiological monitoring.

---

## 🎯 Project Highlights
- Real-time ECG-based heart rate detection using AD8232 module
- Digital body temperature measurement using DS18B20
- Window-based BPM calculation algorithm
- Risk evaluation using threshold comparison
- Automatic alert system using active buzzer
- Live output display on I2C LCD
- ECG lead-off detection support
- Noise-resistant peak detection logic

---

## ⚙️ System Features

### ❤️ Heart Rate Monitoring
- ECG analog signal acquisition
- Peak detection with refractory delay
- Window-based BPM computation
- Noise rejection filtering

### 🌡️ Temperature Monitoring
- Digital sensor reading
- Sensor disconnect detection
- Accurate ±0.5°C measurement

### 🚨 Risk Detection Logic
System flags **RISK** when:
- Heart rate outside safe limits
- Temperature above threshold
- ECG leads disconnected

### 🔔 Alert Mechanism
- Loud continuous buzzer alarm
- LCD warning message display

---

## 🛠️ Components Used
- Arduino UNO
- AD8232 ECG Module
- ECG Electrodes
- DS18B20 Temperature Sensor Module
- 16×2 LCD with I2C Module
- Active Buzzer Module
- Breadboard & Jumper Wires

---

## 📐 Component Specifications

### 🔷 Arduino UNO
- ATmega328P microcontroller
- Operating Voltage: 5V
- Input Voltage: 7–12V recommended
- Digital I/O: 14 pins
- Analog Inputs: 6
- Clock Speed: 16 MHz
- Flash: 32 KB

---

### ❤️ AD8232 ECG Module
- Voltage: 3.3–5V
- Analog ECG output
- Built-in signal conditioning
- Lead-off detection pins
- Designed for biopotential monitoring

---

### 🌡️ DS18B20 Sensor
- Voltage: 3–5.5V
- Range: −55°C to +125°C
- Accuracy: ±0.5°C
- Digital 1-Wire interface

---

### 🖥️ 16×2 I2C LCD
- 16×2 characters
- I2C interface
- Address: typically 0x27
- Backlight supported

---

### 🔔 Active Buzzer
- Voltage: 3.3–5V
- Built-in oscillator
- Digital HIGH → sound

---

## 📐 Risk Thresholds (Demo Setup)
- Low HR Limit: 20 bpm
- High HR Limit: 50 bpm
- High Temperature Limit: 37.5°C

*(Threshold parameters are user-configurable and can be calibrated to practical clinical ranges based on system signal quality and filtering characteristics.)*

---

## 🖥️ Code
All code files are available inside the [`Heart_Attack_Prediction/`](Heart_Attack_Prediction/) directory:
- [`Heart_Attack_Prediction.ino`](Heart_Attack_Prediction/Heart_Attack_Prediction.ino) — Arduino sketch for uploading to the board.
- [`Heart_Attack_Prediction.txt`](Heart_Attack_Prediction/Heart_Attack_Prediction.txt) — Code in text format for quick viewing.

**Libraries used:**
Install via Arduino Library Manager:
- LiquidCrystal_I2C
- OneWire
- DallasTemperature

Core firmware functions:
- ECG peak detection
- BPM calculation
- Temperature reading
- Risk evaluation
- LCD status display
- Buzzer alert control

---

## 🔌 Circuit & Design Diagrams

### 🧩 Breadboard Circuit
![Breadboard Circuit](Circuit-Setup.jpg)

### 📐 Schematic Diagram
![Schematic Diagram](Circuit-Schematic.jpg)

### 🟩 PCB Layout
![PCB Layout](Circuit-PCB.jpg)

---

## 🖼️ Project Demonstration

### 📸 Demo Photo
![Project Photo](Project-Photo.jpg)

### 📽️ Demo Video
[📺 Watch Project Demo on Google Drive](https://drive.google.com/file/d/1F-dlJNR820QyL9fCgPe6iHUsYj7K3rfQ/view?usp=drive_link)

You can also find the demo video inside this repository:  
- [`Project-Demo.mp4`](Project-Demo.mp4)

---

## 📊 ECG Signal Output (Arduino Serial Plotter)

The ECG waveform is captured in real time using the AD8232 ECG module and visualized using the Arduino IDE Serial Plotter. This signal is used for peak detection and BPM calculation.

### 🫀 ECG Graph Sample
![ECG Graph](ECG-Graph.png)

**Capture Method:**
- Arduino IDE → Tools → Serial Plotter
- ECG analog output streamed via Serial
- Threshold-based peak detection
- Window BPM computation

---

## 📄 How to Use
1. Connect all components as per circuit diagram
2. Attach ECG electrodes properly
3. Upload Arduino code
4. Power the system
5. LCD shows HR and temperature
6. Buzzer alerts on risk condition

---

## 🚀 Future Improvements
- IoT cloud logging
- Mobile health dashboard
- GSM emergency alerts
- ML risk scoring
- Historical data storage
- Wearable version

---

## 🧑‍💻 Author
**Argha Kumar Dhar**  
GitHub: https://github.com/argha-kumar-dhar

---

## 📜 License
This project is open-source under the [MIT License](LICENSE).