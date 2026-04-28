# Asteroid-Tunnel-Run
An immersive 3D arcade shooter built using Python and OpenGL (PyOpenGL). Navigate through an endless neon tunnel, blast asteroids, collect power-ups, and survive epic boss encounters!


Features
Selectable Ships: Choose between three unique ship classes:

Classic Interceptor: Balanced performance.

Heavy Tanker: Durable and imposing.

Agile Fighter: High speed and maneuverability.

Dynamic Gameplay: Procedural asteroid spawning and increasing difficulty levels.

Power-up System: * 🟢 Shields: Instant recharge.

🔴 Hazards: Lose a life and weapon power.

🟡 Weapon Upgrades: Upgrade from single to triple-shot spread.

🟠 Speed Boost: Increases your base movement speed.

Epic Boss Fights: Encounter massive enemy mother-ships at high scores that fire targeted projectiles.

Dual Camera Modes: Switch between Third-Person and First-Person cockpit views.

Persistence: High scores are saved to a local highscore.txt file.



Project Structure
main.py: The primary game engine containing the rendering loop, physics, and logic.

highscore.txt: (Auto-generated) Stores your highest achieved score.

Logic Modules:

draw_tunnel(): Renders the infinite wireframe environment.

animate(): Handles collision detection, movement physics, and state updates.

draw_player(): Contains the 3D geometry for the three different ship types.



Technical Details
The game utilizes several key computer graphics concepts:

Homogeneous Transformations: Used for ship banking, asteroid rotation, and bullet positioning.

Collision Detection: Implemented using 3D Euclidean distance algorithms between the player, asteroids, and projectiles.

Particle System: Dynamic debris generation when objects explode.

Warp Speed (Hyperspace): A visual effect using star-stretching and tunnel color shifting to transition between levels.
