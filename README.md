# 🔧 Hardware Component Finder

A clean, responsive reference web app for **Electronics & Communication Engineering (ECE)** students to search, filter, and manage common electronic components using a **JavaScript `Map`** data structure for `O(1)` exact key lookup.

![HTML5](https://img.shields.io/badge/HTML5-Single_Page_App-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-Responsive_%2B_Dark_Mode-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6_Map-F7DF1E?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2563EB?logo=github)

---

## 🌐 Live Demo

Try it live in your browser:  
👉 **https://mohan-1018.github.io/hardware-component-finder/**

---

## ✨ Features

- **Instant Search & Autocomplete:** Real-time filtering backed by a JavaScript `Map` with keyboard & suggestion dropdown support.
- **14 Pre-loaded ECE Components:** Covers core modules across four categories:
  - **Passive:** Resistor, Capacitor, Inductor, Potentiometer
  - **Active:** Diode, Transistor, LED, L298N Motor Driver
  - **Power:** Battery, LM7805 Voltage Regulator
  - **Sensors & MCU:** ESP32, MPU6050, DHT22, SSD1306 OLED
- **Category Pill Filters & Detail Modal:** Quick view of specifications, ratings, and typical applications.
- **Custom Component Management:** Add and delete your own components — persisted automatically in `localStorage`.
- **Dark / Light Theme:** Smooth theme switcher saved across browser sessions.
- **Offline-Safe UI & Safe DOM Rendering:** Graceful icon fallbacks if external image URLs fail to load, and `textContent`-based rendering to avoid HTML injection.

---

## 🚀 Run Locally

No build step or dependencies required — just open `index.html` in any modern browser:

```bash
git clone https://github.com/mohan-1018/hardware-component-finder.git
cd hardware-component-finder
```

Double-click `index.html` (or serve with Live Server in VS Code).

---

## 📂 Repository Structure

```text
hardware-component-finder/
├── index.html   # Complete responsive single-page application
└── README.md    # Documentation
```

---

## 👤 Author

**Mohanram C** (`@mohan-1018`) — B.E. Electronics & Communication Engineering
