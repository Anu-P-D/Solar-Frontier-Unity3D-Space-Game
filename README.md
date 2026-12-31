# Solar Frontier: 3D Space Exploration & Planetary Combat Experience

![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20Android-blue)
![Engine](https://img.shields.io/badge/Engine-Unity%206-black)
![Pipeline](https://img.shields.io/badge/Render%20Pipeline-Universal%20Render%20Pipeline%20(URP)-brightgreen)
![Status](https://img.shields.io/badge/Release-v0.1--prototype-orange)

**Solar Frontier** is a cross-platform 3D science-fiction space exploration and third-person combat game developed in **Unity 6**. Built for desktop and mobile platforms, the game connects orbital spacecraft piloting with ground-level planetary exploration and combat into a continuous gameplay loop.

Developed as part of the **Extended Reality** curriculum at **CHRIST (Deemed to be University)**.

---

## 📦 Playable Prototype Download

The vertical-slice prototype is available as a standalone archive under GitHub Releases:

👉 **[Download the Latest Prototype Build (.zip)](../../releases/latest)**

### How to Run:
1. Download the `.zip` archive from the **Releases** tab.
2. Extract the archive to a local folder.
3. Launch `SolarFrontier.exe` (Windows) to play.

---

## 🌌 Key Highlights & Technical Architecture

- **Seamless Multi-Scene Progression:** Connects 5 distinct gameplay stages into an unbroken mission loop:
  1. `MainMenu`: Space-themed visual design with cyan accents, audio settings, and a scrollable controls reference.
  2. `LaunchBriefing`: Narrative mission briefing featuring a real-time typewriter transmission effect from Captain Arden.
  3. `SpaceNavigation`: 6-DoF spacecraft flight model featuring steering, pitch, roll, boost mechanics, fuel consumption, and cockpit POV display.
  4. `Planet01`: Planetary combat vertical slice featuring third-person locomotion, raycast weapon shooting, reload cycles, procedural terrain props, hostile Ghoul AI, and a boss encounter.
  5. `SpaceStation`: Post-mission recovery hub handling refuel operations, mission status routing (Victory vs. Emergency Timer Failure), and planetary relaunch.
- **Universal Render Pipeline (URP):** Integrated custom materials, deep-space skyboxes, blue moon directional lighting, purple horizon atmospheric glow, and volumetric fog.
- **Procedural Planetary Generation (`ProceduralPlanetEnvironment.cs`):** Generates planetary surfaces dynamically with rocks, energy crystals, signal pillars, ancient ruins, landing pads, and colored light beacons without heavy static mesh assets.
- **Multi-Modal Input Architecture:** Configured for both desktop (Keyboard & Mouse) and mobile touch interaction via Unity's Input System.

---

## 🎮 Gameplay Flow

```text
[Main Menu]
│
▼
[Launch Briefing] (Captain Arden Mission Transmission)
│
▼
[Space Navigation] (Flight Controls, Fuel & Boost Management)
│
▼
[Planet01 Landing] (Third-Person Exploration & Procedural Terrain)
│
▼
[Timed Mission & Combat] (Beacon Countdown, Ghoul Mobs & Boss Encounter)
│
├────────────────────────┬────────────────────────┐
▼                        ▼                        ▼
[Victory Route]       [Emergency Failure]      [SpaceStation Hub]


