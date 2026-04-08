# 💡 Light Control System using Digital Logic

## 📌 Overview
This project implements a **light control system** using a 4-bit sensor input. Based on ambient light intensity, LEDs are controlled and corresponding brightness levels are displayed on a seven-segment display.

---

## 🎯 Objective
- Design combinational logic circuit
- Control LEDs based on light intensity
- Display brightness level using 7-segment display

---

## ⚙️ Inputs
- 4-bit sensor input: S = s3 s2 s1 s0 (0–15)

---

## 🔌 Outputs
- LED1, LED2, LED3
- 7-segment display

---

## 📊 Working

| Range | Condition | LEDs ON | Display |
|------|----------|--------|--------|
| Dark | 0–6 | LED1, LED2, LED3 | 1 |
| Dusk | 7–9 | LED1, LED2 | 2 |
| Mild | 10–12 | LED1 | 3 |
| Bright | 13–15 | None | 4 |

---

## 🧠 Logic Design

- LED1 → ON when S ≤ 12  
- LED2 → ON when S ≤ 9  
- LED3 → ON when S ≤ 6  

---

## 🔧 Implementation
- Combinational logic circuit
- Boolean expressions
- 7-segment display driver

---

## 📷 Output
(Add circuit diagram here)

---

## 🔮 Future Improvements
- Use LDR sensor for real-time input
- Microcontroller-based automation
- Smart lighting system

---

## 👨‍💻 Author
Gurunikesh S
