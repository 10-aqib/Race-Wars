# 🏎️ RACE WARS
### Race. Survive. Dominate.

**Race Wars** is a browser-based 3D street-racing game set in a neon-lit night city. Drive a physically simulated sports car against AI rivals and civilian traffic on a 3.7 km circuit, or race friends online. No installation required.

🔗 **Play now:** [race-wars.vercel.app](https://race-wars.vercel.app)

The game combines modern web technologies with a custom 3D racing engine: real vehicle physics, competitive AI, a cinematic garage, procedural neon city, synthesized audio and real-time multiplayer.

---

## 🎮 Project Overview

Race Wars brings together offline racing against AI, free driving and online multiplayer.

Players watch a cinematic intro, choose and paint a car in the garage, set up a race in the lobby (laps, AI difficulty, traffic), and race a night circuit with laps, checkpoints and live positions. Results are calculated from real race progress.

The project includes a dedicated frontend game (TypeScript + Three.js) and a separate Node.js multiplayer server that validates race progress.

### Key Highlights

- Fixed-timestep vehicle physics (grip, weight transfer, gears, handbrake, nitro, drifting).
- AI opponents that use the same physics as the player, with Easy / Normal / Hard behaviour.
- Neon cyberpunk night city with wet reflective roads.
- Lap-based circuit racing with ordered checkpoints and accurate finishing order.
- Procedural engine, tyre, brake, turbo, horn and traffic audio.
- Real-time multiplayer with server-validated results.
- Browser-based gameplay powered by WebGL.

---

## ✨ Features

### 1. 🏁 Game Modes

**Circuit Race (offline)**
- 1, 2 or 3 laps of the 3.7 km Night Circuit.
- Two AI rivals: **Rayan** (balanced) and **Zain** (aggressive).
- AI difficulty: Easy, Normal or Hard. This changes reaction time, cornering commitment and overtaking, not speed cheats.
- Traffic density: Off, Light or Heavy.
- 3-2-1-GO countdown, live positions, lap and best-lap timing.
- Results ranked by finish time, then by race progress.

**Free Drive**
- Drive the city with no opponents and no time limit.

**Multiplayer (online)**
- Create a private room or join one with a 4-letter code.
- Up to three players per room, with ready-up and a synchronised countdown.
- The server tracks progress and times the finish; impossible progress and early finishes are rejected.

### 2. 🚗 Interactive Vehicle Garage

- Five cars with different physics: VORTEX R, APEX GT, NOVA RS, PHANTOM X and TITAN XR.
- Car shown on a lit turntable; drag to rotate and scroll to zoom.
- Paint colours: Red, Blue, Green, Black, White, Yellow.
- Performance panel (speed, acceleration, handling, braking, nitro), measured by the physics simulation:
  - top speed
  - 0–100 km/h time
  - 100–0 braking distance
  - power, mass and nitro capacity

### 3. 🌆 3D Racing Environment

- **Neon city:** pink and blue towers, glass, concrete and brick buildings, LED bands, neon outlines and vertical neon signs.
- **Street level:** lit storefronts, street trees and trackside sponsor boards.
- **Wet road:** asphalt with puddle reflections, coloured streetlight reflections, light cones, and red/white kerbs.
- **Atmosphere:** teal cloud sky, purple haze and a skyline.
- **Traffic:** colourful civilian cars, including taxis and cars with neon underglow.
- **Lighting:** bloom, colour grading, shadows and reflective car paint.
- **Cameras:** chase, close and hood.

### 4. ⚡ Vehicle Driving Mechanics

- Realistic acceleration, top speed, braking and reverse.
- Smooth, speed-sensitive steering.
- Automatic 6-speed gearbox with RPM.
- Nitro boost that adds real power and recharges.
- **Drifting:** hold **W + S** (power drift) or use the handbrake. Steer to control the slide; drifting refills nitro faster and scores DRIFT points.
- Barrier and car-to-car collisions with sparks, camera shake and sound.
- Reset to track with **R**.

### 5. 🤖 AI Opponents & Traffic

- AI follows a racing line, brakes for corners, picks lanes, overtakes and recovers from crashes.
- Civilian traffic keeps its lane, follows cars at safe gaps and honks at near misses.

### 6. 🔊 Audio

- V8-style engine driven by real RPM and throttle.
- Gear-change cut, turbo blow-off and gearbox clunk.
- Tyre squeal from real tyre slip, rumble strips and wind.
- Brake hiss and squeal.
- Nitro whistle and whoosh.
- Car horn (**H**).
- Spatial traffic engine sounds with Doppler, and traffic horns.

### 7. 👥 Real-Time Multiplayer System

- Socket.IO rooms, lobby sync and ready states.
- Live opponent positions with smoothing.
- Server-side progress validation, server-timed finishes and server rankings.
- Disconnect handling with a clear "connection lost" message.
- Malformed messages are ignored.

### 8. 📊 Player Profile & Statistics

- Driver name.
- Races, wins, podiums and win rate.
- Best lap, top speed and total distance.

### 9. ⚙️ Customizable Settings

**Gameplay:** speed unit, default camera, camera shake, HUD, minimap, intro on startup.
**Controls:** WASD and arrow keys both work at all times (full key list in game).
**Graphics:** quality (Low / Medium / High), shadows, reflections, anti-aliasing.
**Audio:** mute, master, music, engine, effects and interface volume.

All settings and statistics are saved in the browser.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 / CSS3 | Game interface and HUD |
| TypeScript | Game logic, physics, AI and UI |
| Three.js / WebGL | 3D rendering, post-processing |
| Web Audio API | Procedural engine, effects and music |
| Node.js + Express | Multiplayer server |
| Socket.IO | Real-time multiplayer communication |
| Vite | Development server and production build |
| Playwright | Browser end-to-end testing |
| Vercel | Frontend hosting |

### Architecture

**Frontend**
- `vehicle/`: car physics simulation (no rendering).
- `physics/`: collisions with barriers and other cars.
- `track/`: the circuit, checkpoints and racing line.
- `ai/`: racing AI, traffic drivers and difficulty settings.
- `race/`: grid, countdown, laps, ranking and traffic.
- `render/` and `world/`: car visuals, cameras, particles, the city and the garage.
- `audio/`: race audio engine.
- `ui/`: screens, HUD and minimap.

**Backend**
- Rooms, membership, ready states and countdown.
- Progress validation, finish validation and rankings.

---

## 📂 Project Structure

```text
Race-Wars/
│
├── frontend/
│   ├── public/            car model, Draco decoder
│   ├── src/
│   │   ├── game/          physics, AI, race, rendering, world, audio
│   │   ├── ui/            screens and HUD
│   │   ├── state/         settings, profile, state machine
│   │   └── network/       multiplayer client
│   ├── tests/             e2e and screenshot tests
│   ├── index.html
│   ├── vercel.json
│   └── package.json
│
├── backend/
│   ├── server.js
│   └── package.json
│
├── AUDIT.md
├── README.md
└── .gitignore
```

---

## 🚀 Installation & Setup

### Prerequisites

- Node.js 20+ (LTS recommended).
- npm.
- Git.
- A modern browser with WebGL and hardware acceleration enabled.

### Step 1: Clone the Repository

```bash
git clone https://github.com/10-aqib/Race-Wars.git
```

```bash
cd Race-Wars
```

### Step 2: Start the Frontend

```bash
cd frontend
npm install
npm run dev
```

Open **http://localhost:5173**. That's all you need to race the AI offline.

### Step 3: (Optional) Start the Multiplayer Server

In another terminal:

```bash
cd backend
npm install
npm start
```

**Important:** For a separately hosted frontend, set `VITE_SERVER_URL` to the server address when building. The Vercel deployment hosts the frontend only, so online multiplayer there needs the server hosted elsewhere (for example Render, Railway or Fly.io).

### Production Build

```bash
cd frontend
npm run build
npm run preview
```

---

## 🎮 Game Controls

| Action | Keyboard |
|---|---|
| Accelerate | W / ↑ |
| Brake / Reverse | S / ↓ |
| Steer | A / D or ← / → |
| Power Drift | W + S together |
| Handbrake | Space |
| Nitro Boost | Shift |
| Change Camera | C |
| Horn | H |
| Reset to Track | R |
| Mute | M |
| Pause | Escape |

---

## 🧪 Testing & Quality Assurance

```bash
cd frontend
npm test
```

```bash
cd frontend
npm run test:prod
```

```bash
cd frontend
npm run test:screens
```

- `npm test` runs the end-to-end suite against the dev server.
- `npm run test:prod` builds the game and runs the suite against the production build.
- `npm run test:screens` captures screenshots at 1920×1080, 1600×900 and 1366×768.

The suite drives the real game in Chromium with keyboard and mouse. Coverage:
- **Startup:** loading, menus, garage and lobby.
- **Race start:** countdown and the control lock until GO.
- **Driving:** acceleration, braking, reverse, steering, handbrake, power drift and nitro.
- **Collisions:** barriers and car-to-car contact.
- **In race:** camera switching, input safety on focus loss, reset, pause and resume.
- **Race logic:** AI driving, checkpoints, finish order, results and race again.
- **Stability:** memory over repeated races, saved settings and HUD layout at different window sizes.
- **AI and anti-cheat:** difficulty differences, and no shortcuts by reversing or cutting.
- **Multiplayer:** a two-browser online race, plus server rejection of cheating and disconnect handling.

Details and the latest results are in [AUDIT.md](./AUDIT.md).

---

## 🔮 Future Development

- Additional unique 3D vehicle models.
- More tracks and weather (rain, fog).
- Touch and gamepad controls.
- Server-authoritative multiplayer physics and shared traffic.
- Global leaderboards and online profiles.
- Expanded vehicle customization.

These items are not represented as completed features.

---

## ⚠️ Current Development Limitations

- All five cars share one 3D model (the three.js example sports car, CC BY 4.0). They are distinguished by paint, wing and trim. Replace the model before any commercial release.
- Online multiplayer validates progress on the server but is not a full server-side physics simulation; traffic is not shared between players.
- Keyboard only (no touch or gamepad driving).
- Audio is synthesized rather than recorded.
- Real GPU performance should be checked on target devices; use the Low graphics preset on weaker hardware.

---

## 👨‍💻 Developer

**Developed by Aqib**

Race Wars is a personal game development project focused on exploring browser-based 3D graphics, interactive game systems, real-time networking, and modern web application development.

GitHub: [@10-aqib](https://github.com/10-aqib)

Project Repository: [Race Wars](https://github.com/10-aqib/Race-Wars)

---

## 📜 License

No specific open-source license has been declared in this repository. All rights and permissions should be treated according to the repository owner's terms unless a license is added.

Third-party assets: car model from the three.js examples ("Ferrari 458 Italia" by vicent091036, CC BY 4.0); Draco decoder (Apache-2.0); Barlow and Barlow Condensed fonts (SIL Open Font License 1.1).

---

<p align="center">

**RACE WARS**

*Race. Survive. Dominate.*

Built with passion for 3D gaming and web technologies.

</p>
