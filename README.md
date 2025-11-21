Hyper-Engine Simulator - Realism Edition

Hyper-Engine Simulator is a high-performance, procedural internal combustion engine simulation running entirely in the browser. Built with Three.js and Web Audio API, it visualizes the mechanics of V-configuration engines ranging from V2 to V10,000+ using GPU instancing.

It simulates real-time physics including RPM inertia, thermal thermodynamics, oil viscosity, and fuel quality effects, complete with a procedural audio engine that synthesizes engine sounds based on cylinder count and RPM.

🚀 Features

🔧 Procedural Engine Generation

Infinite Scalability: Generate any V-configuration engine (V8, V12, V16, V100... V10,000).

GPU Instancing: Uses Three.js InstancedMesh to render thousands of moving parts (pistons, rods, cylinders) at 60 FPS.

Real-time Mechanics: Visualizes the 4-stroke cycle (Intake, Compression, Power, Exhaust) with accurate firing orders and cross-plane/flat-plane geometry.

🎛️ Physics & Simulation

Thermodynamics: Monitors engine heat. Poor oil quality or extreme RPMs cause overheating, making the engine block glow red.

Fluid Dynamics: - Oil Viscosity: Affects engine responsiveness and friction.

Fuel Quality: Low-quality fuel causes timing jitter, misfires, and rough idling.

Exploded View: A "Tear Down" slider allows users to mechanically separate the engine banks in real-time to inspect internal components.

🔊 Procedural Audio Engine

Dynamic Synthesis: Engine sound is generated raw using sawtooth oscillators and white noise—no pre-recorded samples.

RPM & Cylinder Logic: A V12 sounds higher-pitched and smoother than a V8 at the same RPM.

Acoustic Simulation: Simulates intake noise and mechanical vibration based on engine load.

🎨 UI & Visuals

Realism Mode: Glass cylinder blocks, metallic pistons, and physically based rendering (PBR).

Theme Toggle: Switch between Dark Mode (Cyberpunk/Professional) and Light Mode (Engineering/Drafting).

Heads-Up Display (HUD): Real-time cycle visualization (Intake/Compression/Power/Exhaust color coding).

🛠️ Tech Stack

Core: HTML5, JavaScript (ES6+)

3D Engine: Three.js (r128)

Styling: Tailwind CSS

Audio: Web Audio API (Native Browser Support)

📦 Installation & Usage

Since this project is a single-file web application, no build process (npm/webpack) is required.

Download: Save the engine_sim.html file to your computer.

Run: Double-click engine_sim.html to open it in any modern web browser (Chrome, Firefox, Edge, Safari).

Audio: Click the Master Volume slider in the sidebar to initialize the audio engine (browser security policy requires user interaction).

🎮 Controls

Control

Action

Orbit

Left Click + Drag

Zoom

Scroll Wheel

Pan

Right Click + Drag

Cylinder Count

Input number & click BUILD to generate a new engine.

Throttle

Slide to increase/decrease RPM.

Tear Down

Slide to explode the view for inspection.

Physics Sliders

Adjust Oil/Fuel quality to see effects on performance/heat.

Theme Toggle

Click the Sun/Moon icon (top right) to switch themes.

⚠️ Performance Note

While the simulator is optimized with GPU instancing, generating engines with extremely high cylinder counts (>5,000) may require a dedicated GPU and can impact frame rates.

Project created for educational and visualization purposes.
