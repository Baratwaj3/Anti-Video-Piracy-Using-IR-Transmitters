# Anti Video Piracy Using IR Transmitters

## 📌 Project Overview

This project presents a **hardware-based anti-piracy solution** designed for movie theaters to prevent unauthorized video recording. The system uses **infrared (IR) transmitters** placed behind the projection screen to emit IR light that is **invisible to the human eye** but **disrupts camera sensors**, making recorded videos unusable while keeping the audience viewing experience unaffected.

The idea targets real-world movie piracy problems using a **low-cost, non-intrusive, and scalable electronics-based approach**.

---

## 🎯 Problem Statement

Video piracy in movie theaters leads to:

* Revenue loss for filmmakers and theaters
* Illegal distribution of copyrighted content
* Difficulty in detecting offenders in real time

Traditional methods rely on surveillance or manual monitoring, which are ineffective and labor-intensive.

---

## 💡 Proposed Solution

The system deploys **IR transmitters behind the projection screen** that:

* Emit modulated infrared signals
* Remain invisible to the audience
* Overload or interfere with camera image sensors
* Cause recorded videos to appear **blank, washed out, or distorted**

This prevents usable recordings while allowing normal viewing for the audience.

---

## 🛠️ System Architecture

### Components Used

* IR LEDs / IR Transmitters
* Resistors and basic passive components
* Power supply unit
* Signal modulation circuit (555 timer / oscillator-based)
* Mounting frame behind projection screen

### Block Diagram (Conceptual)

1. Power Supply
2. IR Modulation Circuit
3. IR Transmitter Array
4. Projection Screen Interface

---

## ⚙️ Working Principle

* IR LEDs emit high-frequency infrared light.
* Human eyes cannot detect IR wavelengths.
* Camera sensors (CMOS/CCD) are sensitive to IR radiation.
* Excess IR causes sensor saturation.
* Recorded footage becomes blank or distorted.

The system is calibrated so that **only cameras are affected**, not the projected visuals.

---

## 🔧 Implementation Details

* IR LEDs arranged in an array for uniform coverage.
* Signal modulation used to maximize sensor disruption.
* Low power consumption for continuous operation.
* No modification to projector or screen required.

---

## 🧪 Testing & Results

* Mobile phone cameras showed washed-out or blank recordings.
* DSLR and digital cameras failed to capture usable footage.
* Audience viewing remained completely unaffected.
* System operated reliably during extended testing.

---

## ✅ Advantages

* Low-cost solution
* Non-invasive installation
* No impact on audience experience
* Hardware-level protection
* Scalable for different screen sizes

---

## ⚠️ Limitations

* Effectiveness may vary with advanced camera filters
* Requires proper calibration for large theaters
* Extreme lighting conditions may reduce impact

---

## 🔮 Future Enhancements

* Adaptive IR intensity control
* Integration with theater management systems
* Automatic activation during movie runtime
* Support for larger multiplex environments

---

## 📅 Project Timeline

**May 2019 – January 2020**

---

## 👨‍💻 Contributors

* Project Developer: *BARATWAJ S *
