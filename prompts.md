# Prompts

## Task 1: Interactive 3D Rubik's Cube

Create a fully functional, interactive 3D Rubik's Cube using only HTML, CSS, and vanilla JavaScript.

Requirements:

1. Implement a realistic 3×3×3 Rubik's Cube with all 26 visible cubies.
2. Render the cube in true 3D using CSS 3D transforms or WebGL.
3. Allow users to rotate the entire cube by dragging the mouse.
4. Implement individual face rotations using mouse interactions and keyboard shortcuts (U, D, L, R, F, B).
5. Face rotations must animate smoothly in 90-degree increments.
6. Maintain a mathematically correct internal cube state after every move.
7. Add Scramble, Reset, Undo, and Solve buttons.
8. The Scramble button must generate at least 20 valid random moves.
9. The Solve button must restore any scrambled state, either using a genuine solving algorithm or by reversing the complete recorded move history. Clearly identify which method is used.
10. Display a move counter, timer, and solved-state indicator.
11. Use a polished dark-themed interface with responsive layout.
12. Make everything work in a single standalone HTML file without external libraries or CDN dependencies.

Provide the complete HTML source code. Do not use placeholders, pseudocode, or incomplete functions. The result must work immediately when saved as index.html and opened in a modern browser.

## Task 2: Interactive Physics Simulation

Build a visually impressive, interactive 2D physics simulation in a single HTML file.

Requirements:

- Use HTML5 Canvas and vanilla JavaScript.
- Simulate 150 colorful balls affected by gravity.
- Implement collisions between balls and with container boundaries.
- Add mouse interaction: users should be able to grab, drag, and throw balls.
- Add adjustable gravity, friction, restitution, and ball count.
- Include Pause, Resume, Reset, and Add 50 Balls buttons.
- Display real-time FPS, active object count, and simulation time.
- Implement a fixed physics timestep and use requestAnimationFrame for rendering.
- Optimize collision detection using a spatial grid or similar technique.
- Support mobile touch interaction.
- Create a polished, modern user interface.

Deliver a complete, self-contained HTML file with no external dependencies. Prioritize physically plausible behavior, smooth animation, and maintainable code.

## Task 3: Realistic 3D Waterfall Simulation Using Three.js

Create a visually stunning, interactive, real-time 3D waterfall simulation using Three.js, delivered as a single self-contained HTML file.

**Scene requirements**

- A large natural waterfall flowing from a rocky mountain cliff into a pool below.
- Procedurally generated terrain, rocks, and cliffs.
- Realistic flowing water with animated transparency, reflections, and refraction.
- A particle system simulating falling water droplets, splashes, foam, and mist.
- Animated water ripples where the waterfall hits the pool.
- Natural vegetation, including trees, grass, and moss-covered rocks.
- Realistic lighting, shadows, atmospheric fog, and a sky.
- Smooth, continuous water movement without visible animation loops.

**Physics and visual effects**

- Simulate gravity and acceleration of falling water particles.
- Implement particle collisions with the pool surface.
- Generate secondary splash particles on impact.
- Create expanding circular ripples that gradually disappear.
- Simulate wind affecting mist and vegetation.
- Use custom GLSL shaders to enhance water realism.
- Add bloom and atmospheric scattering where appropriate.

**Interactive controls**

Provide a modern, collapsible control panel that allows the user to adjust:

- Water flow intensity
- Waterfall height
- Wind strength and direction
- Gravity
- Particle count
- Mist density
- Water transparency
- Time of day
- Simulation speed
- Graphics quality

Include camera orbit, zoom, and pan controls, as well as a cinematic automatic camera mode.

**Performance requirements**

- Target 60 FPS on modern hardware.
- Use GPU-based particle simulation wherever practical.
- Use instanced meshes for repeated objects.
- Minimize draw calls and unnecessary memory allocations.
- Implement adjustable quality presets.
- Display real-time FPS and active particle count.

**Technical constraints**

- Everything must be contained in a single index.html file.
- Use HTML5, CSS, JavaScript, and Three.js.
- External libraries may be loaded from a public CDN.
- No external textures, images, or 3D models. Generate all assets procedurally.
- No backend, build tools, or installation required.
- The application must be responsive and support fullscreen mode.
- Ensure all Three.js imports are compatible and correctly configured.
- Do not use pseudocode, placeholders, TODO comments, or incomplete implementations.

**Design direction**

The final result should resemble a high-quality nature scene from a modern video game, with cinematic lighting, realistic water movement, and immersive environmental effects.
Prioritize visual realism over simplicity while maintaining good performance.

**Deliverable**

Return only the complete, functional HTML source code. The resulting file must run in a modern browser without console errors.
Before generating the final code, internally plan the architecture, verify library compatibility, and ensure that all requested features are fully implemented.


