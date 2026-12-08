<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3c72,100:56ccf2&height=180&section=header&text=Weather%20Monitoring&fontColor=ffffff&fontSize=42&fontAlignY=35&desc=Sensor%20data%2C%20forecasts%20and%20reports&descAlignY=58" alt="Weather Monitoring" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)

**[🚀 Live demo](https://nirban-roy.github.io/Weather-Monitoring-System/)**

</div>

WeatherPulse is a web dashboard for live weather sensor readings.

> Accounts are stored in the browser, so this is for demonstration only.

## ✨ Features

| | |
|---|---|
| 🌡️ **Live parameters** | Temperature, humidity, CO level and pressure |
| 📈 **Charts and forecast** | Visual trends |
| 📥 **Reports** | Download as CSV or PDF |
| 👥 **Accounts** | Register, profile, password reset and admin panel |

## 🔄 How it works

```mermaid
flowchart LR
    A(["Sensors"]):::input --> B["MQTT"]:::process
    B --> C["Dashboard"]:::process
    D[("Browser storage")]:::data --> C
    C --> E[/"CSV / PDF"/]:::output
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px,font-weight:bold
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px,font-weight:bold
```

## ▶️ Run it

```bash
git clone https://github.com/Nirban-Roy/Weather-Monitoring-System.git
```

Then open `index.html` in a web browser.

## 🗂️ Directory structure

```text
Weather-Monitoring-System/
├── admin.html
├── dashboard.html
├── index.html
├── profile.html
├── register.html
└── reset_password.html
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
