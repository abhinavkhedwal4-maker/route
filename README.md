🛡️ SafeRoute
Real-Time Safe Navigation for Women

Routes designed for safety, not just speed.

📌 Problem Statement

Traditional navigation apps such as Google Maps and Apple Maps focus primarily on finding the fastest or shortest route. However, safety is often a bigger concern than speed, especially for women traveling alone during late hours.

Factors such as poor street lighting, isolated roads, lack of public activity, and high-risk areas can significantly affect personal safety. Existing navigation solutions rarely consider these factors while suggesting routes.

💡 Solution

SafeRoute is a smart navigation platform that prioritizes personal safety alongside route efficiency.

The application analyzes available routes and recommends paths based on safety-related factors, helping users make informed travel decisions.

Key Features

✅ Enter a starting location and destination

✅ Choose travel time (Day / Night)

✅ View safety-scored routes on an interactive map

✅ Identify safer paths based on environmental factors

✅ Receive area-specific safety alerts and warnings

✅ Access practical safety tips before beginning the journey

🚀 How It Works
User enters the source and destination.
User selects the expected travel time.
SafeRoute fetches route information using OpenStreetMap and OSRM.
Routes are evaluated using predefined safety parameters.
The safest available route is displayed on the map.
Relevant safety recommendations and risk notifications are shown.
🛠️ Tech Stack
Frontend
HTML5
CSS3
JavaScript
Leaflet.js
Backend
Node.js
Express.js
Mapping & Routing
OpenStreetMap (OSM)
OSRM Routing API
Geocoding
Nominatim API
📂 Project Structure
Plain Text
saferoute/
│
├── public/
│ ├── css/
│ ├── js/
│ └── assets/
│
├── server.js
├── package.json
└── README.md
⚙️ Installation & Setup
Clone the Repository
Shell
git clone https://github.com/abhinavkhedwal4-maker/saferoute.git
cd saferoute
Install Dependencies
Shell
npm install
Run the Application
Shell
node server.js
Open in Browser
Plain Text
http://localhost:3000
🎯 Use Cases
Late-night travel assistance
College students commuting after evening classes
Solo travelers exploring unfamiliar areas
Safety-aware route planning in urban environments
🌟 Future Enhancements
Real-time crime data integration
Live emergency assistance button
Community-based safety ratings
CCTV and streetlight density analysis
AI-powered risk prediction
SOS alerts to trusted contacts
🌐 Live Demo

🔗 Demo: (Add deployed application link here)

👥 Team
Code OPS
Abhinav Khedwal
Nishi Agarwal
❤️ Vision

SafeRoute aims to make navigation smarter by helping users choose routes that prioritize security, confidence, and peace of mind, ensuring that getting home safely matters just as much as getting there quickly.
