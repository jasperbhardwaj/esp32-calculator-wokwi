# ESP32 Calculator (Wokwi Simulation)

## 📖 Project Overview
This project is a **calculator** built on an **ESP32 microcontroller** using Embedded C (Arduino framework).  
The user enters numbers and operations through a **4x4 Keypad**, and results are displayed on a **16x2 I2C LCD**.  

The project runs entirely on the **[Wokwi Online Simulator](https://wokwi.com/)** — no physical hardware is required.

---

## 🛠 Features
- Input via **4x4 Matrix Keypad**
- Output on **16x2 I2C LCD**
- Supports operations: `+`, `-`, `*`, `/`
- `C` button to clear/reset
- Easy to simulate in a web browser

---

## 🧰 Components
- ESP32 DevKit v1  
- 4x4 Matrix Keypad  
- 16x2 LCD Display (I2C interface)

---

## 🔌 Circuit Connections
- **LCD I2C**  
  - SDA → GPIO 21  
  - SCL → GPIO 22  
- **Keypad**  
  - Rows & Columns connected to GPIO pins (configured in code)

---

## 💻 How to Run
1. Open the project in **Wokwi Simulator**  
   👉 https://wokwi.com/projects/439984626436205569 
2. Press numbers on the **Keypad**.  
3. Select an operation ('A' as `+`,'B' as  `-`, 'C' as `*`, 'D' as `/`).  
4. Enter the second number and press `#` to view the result.  
5. Use `*` to reset.

---

## 📂 Repository Structure
