<div align="center">

# 🛡️ SafeRoute
### Real-Time Safe Navigation for Women
**Routes designed for safety, not just speed.**

[![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=Leaflet&logoColor=white)](https://leafletjs.com/)
[![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=for-the-badge&logo=OpenStreetMap&logoColor=white)](https://www.openstreetmap.org/)

[Live Demo](#) · [Report Bug](https://github.com/abhinavkhedwal4-maker/saferoute/issues) · [Request Feature](https://github.com/abhinavkhedwal4-maker/saferoute/issues)

</div>

---

## 📌 Overview

Traditional navigation apps like Google Maps and Apple Maps optimize almost exclusively for the shortest distance or fastest travel time. For women traveling alone—especially late at night—the fastest route isn't always the safest. Poor street lighting, isolated stretches, low foot traffic, and high-risk zones all impact personal security.

**SafeRoute** bridges that gap by evaluating multiple path options against environmental and contextual safety parameters, empowering users to make informed travel decisions with confidence.

---

## ✨ Key Features

- **Time-Aware Routing:** Toggle between **Day** and **Night** travel modes to dynamically adjust route safety scoring.
- **Safety-Scored Interactive Maps:** Visualize multiple candidate routes color-coded by calculated safety scores via Leaflet.js.
- **Environmental Risk Analysis:** Evaluates routes based on lighting conditions, public activity density, and road isolation.
- **Area-Specific Safety Alerts:** Receive contextual warnings and risk notifications tailored to specific neighborhoods or stretches along your path.
- **Pre-Journey Safety Tips:** Actionable, practical safety recommendations surfaced before you begin your trip.

---

## ⚙️ How It Works

```mermaid
graph LR
    A[Enter Source & Destination] --> B[Select Travel Time: Day/Night]
    B --> C[Geocode via Nominatim API]
    C --> D[Fetch Routes via OSRM & OSM]
    D --> E[Evaluate Safety Parameters]
    E --> F[Display Safest Route & Alerts]
