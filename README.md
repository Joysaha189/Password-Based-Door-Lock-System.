# Password-Based Door Lock System

This project presents a **hardware-based password-protected door lock system** designed using an **8-bit magnitude comparator (IC 7485)** to verify user-entered passwords against a predefined reference. The system enhances security by monitoring incorrect attempts and enforcing **time-based lockout mechanisms**.

---

## Key Features

- Password verification using **IC 7485**  
- Failed-attempt tracking using **IC 4017 decade counter**  
- Time-based lockouts implemented with a **555 timer**  
- Automatic reset on successful authentication or after timeout  
- Escalating security levels with **30-minute** and **1-hour** lock blocks  

---

## Block Diagram

![Password Lock Output](Block_Diagram.png)

---

## Working Overview

- **Correct password:**  
  The system unlocks and resets all timers and counters.

- **Incorrect password:**  
  Failed attempts are counted within a defined time window.

- **Multiple consecutive failures:**  
  The system enters a temporary locked state.

- **Continued failures:**  
  Extended lockout periods are enforced to enhance security.

---

## Applications

Suitable for secure access control in:

- Doors and electronic locks  
- Lockers and cabinets  
- Embedded and standalone hardware security systems  

---

## Project Status

✅ **Completed** — Baseline implementation  

🔧 **Open for enhancements and upgrades**

---

## Contributors

- Nazimuddin Ahmed (1706168)  
- **Joy Saha (1706189)**  
- Ishtiaque Ahmed (1706190)  
- Tasnim Rahman (1706191)  
- Aong Shay Sing Marma (1706195)  

Department of Electrical & Electronic Engineering  
Bangladesh University of Engineering and Technology (BUET)

---

## License

This project is for **academic and educational purposes only**.
