# Project Knowledge Base

## 1. Project Overview
- **Project name:** Sketchbook (`package.json` name `sketchbook`, version `0.4.0`).
- **Purpose:** A simple web-based 3D game engine/playground focused on third-person character controls, vehicles, and related gameplay mechanics.
- **Status:** The repository is explicitly **archived** in `README.md` (final update dated 20 Feb 2023).
- **Target audience:** Developers experimenting with third-person gameplay systems, especially in browser-based 3D environments using Three.js and Cannon.js.
- **Primary capabilities:**
  - Load a GLB-authored world scene and interpret gameplay metadata embedded in scene objects.
  - Spawn and control a third-person character with animation-driven movement/state logic.
  - Spawn and drive vehicles: cars, airplanes, helicopters.
  - Support AI-controlled characters/vehicles via path following.
  - Provide runtime scenario launching, camera controls, time scaling, debug overlays, and shader-based environment effects.

## 2. Architecture Overview
### High-level architecture
Sketchbook is a **browser runtime/library** centered on `World` in `src/ts/world/World.ts`. The public API is minimal: `src/ts/sketchbook.ts` imports CSS and exports `World`.

Boot flow:
1. Browser loads `build/sketchbook.min.js`.
2. Consumer creates `new Sketchbook.World('build/assets/world.glb')` as shown in `index.html`.
3. `World` initializes rendering, physics, input, camera, sky, UI, and optional loading state.
4. A GLTF world scene is loaded and traversed.
5. Scene `userData` drives runtime setup for:
   - static physics colliders
   - paths
   - scenarios
   - spawn points
6. A default scenario launches, which spawns characters/vehicles.
7. `World.render()` drives fixed-step physics plus ordered updatable systems.

### Key components and responsibilities
- **`World` (`src/ts/world/World.ts`)**
  - Main orchestrator.
  - Owns Three.js renderer/scene/camera/postprocessing.
  - Owns Cannon physics world.
  - Tracks scenarios, characters, vehicles, paths, and updatables.
  - Handles scene loading, scenario launching, render loop, time scale, UI control text, and debug toggles.
- **Core systems (`src/ts/core/`)**
  - `InputManager`: routes DOM keyboard/mouse/wheel input to the current `IInputReceiver`.
  - `CameraOperator`: free/orbit/follow camera behavior.
  - `LoadingManager`: GLTF loading coordination and UI/time freeze management.
  - `UIManager`: DOM visibility toggles.
  - `FunctionLibrary`: shared math/helpers bridging Three and Cannon.
- **World/content systems (`src/ts/world/`)**
  - `Scenario`: parses scenario metadata and spawn points from scene objects.
  - `CharacterSpawnPoint` / `VehicleSpawnPoint`: spawn actors from GLB assets.
  - `Path` / `PathNode`: AI path graph loaded from scene metadata.
  - `Sky`: sky dome, lighting, cascaded shadow maps.
  - `Ocean`: special shader-driven material behavior for meshes named `ocean`.
- **Actor systems**
  - `Character`: player/NPC entity with animation, movement springs, physics capsule, state machine, and optional AI.
  - `Vehicle` and subclasses (`Car`, `Airplane`, `Helicopter`): controllable vehicle entities built from GLTF metadata.
- **Physics helpers (`src/ts/physics/`)**
  - Colliders for box, sphere, capsule, convex, trimesh.
  - Spring simulation utilities used by characters and vehicles.

### Data flow between components
- **Browser input** -> `InputManager` -> current `IInputReceiver` (`Character`, `Vehicle`, or `CameraOperator`).
- **Scene asset** -> `LoadingManager` -> `World.loadScene()` -> parse `userData` metadata -> register paths, scenarios, colliders, ocean.
- **Scenario launch** -> spawn points load character/vehicle GLBs -> `World.add()` -> actor added to graphics + physics + update list.
- **Per-frame loop**:
  1. `World.updatePhysics()` steps Cannon.
  2. Ordered `IUpdatable` objects update.
  3. Renderer/composer draws scene.
- **Character/vehicle handoff**:
  - Character remains the high-level actor.
  - When entering a vehicle, character input is delegated to a vehicle implementing `IControllable`.
- **AI** manipulates the same action bindings that player control uses.

### External dependencies and integrations
- **Three.js** for rendering, scene graph, animation, camera, postprocessing.
- **Cannon.js** (vendored alias under `src/lib/cannon`) for rigid body physics and `RaycastVehicle`.
- **three-csm** for cascaded shadow maps.
- **SweetAlert2** for welcome/warning/scenario modal dialogs.
- **jQuery** for runtime DOM injection.
- **lodash** for array/object helpers.
- **dat.gui** (vendored) for runtime settings/scenario controls.
- **GLTFLoader** for loading world, character, and vehicle assets.
- **Blender** as the external authoring tool for `.blend` source assets and scene metadata.

## 3. Tech Stack
### Languages
- **TypeScript** (`typescript ^3.9.9`)
- **JavaScript** for vendored libs/shaders and build config
- **CSS** for runtime UI styling
- **Python** (`tools/PathGen.py`) for Blender path authoring helper

### Frameworks and libraries
- `three@0.113.0`
- `cannon` via local alias `src/lib/cannon/cannon.js`
- `three-csm@1.0.2`
- `jquery`
- `lodash`
- `sweetalert2`
- `dat.gui` (vendored in `src/lib/utils/dat.gui.js`)

### Build tools and package managers
- **npm** with `package-lock.json`
- **webpack 4**
- **webpack-dev-server 3**
- **ts-loader**
- **css-loader` / `style-loader`**

### Testing and quality tooling
- **TSLint** via `tslint.json`
- No automated test framework found.
- No lint/test scripts are wired into `package.json`.

### Storage / assets / content
- Runtime loads `.glb` assets directly from `build/assets/`.
- Blender source files live under `src/blend/`.
- No database, server, or persistence layer exists in this repository.

## 4. Directory Structure
### Repository root
- `README.md` - user-facing overview, archived notice, basic setup.
- `package.json` - package metadata and npm scripts.
- `webpack.common.js`, `webpack.dev.js`, `webpack.prod.js` - build configuration.
- `tsconfig.json` - TS config focused on `src/ts/**/*` and declaration generation.
- `tslint.json` - lint rules.
- `.travis.yml` - CI only runs `npm run build`.
- `index.html` - simple browser demo that instantiates `Sketchbook.World`.

### Major directories
- `src/ts/` - main engine/runtime TypeScript source.
  - `world/` - world orchestration, scenarios, sky, ocean, spawn points, paths.
  - `characters/` - character entity, AI, and locomotion/vehicle states.
  - `vehicles/` - base vehicle plus car/airplane/helicopter implementations.
  - `core/` - input, camera, loading, UI, utilities.
  - `physics/` - colliders and spring simulation utilities.
  - `interfaces/` - shared contracts (`IUpdatable`, `IWorldEntity`, etc.).
  - `enums/` - shared enums like `EntityType`, `SeatType`, `CollisionGroups`.
- `src/css/` - styles bundled into the library.
  - `main.css` imports module CSS files.
- `src/lib/` - vendored libraries/utilities/shaders.
- `src/blend/` - Blender source files for world and vehicle assets.
- `build/` - committed distributable outputs.
  - `build/sketchbook.min.js` - bundled library.
  - `build/assets/*.glb` - committed runtime assets.
  - `build/types/**/*.d.ts` - generated type declarations.
- `tools/` - Blender helper script (`PathGen.py`).

### Naming and organization patterns
- TypeScript classes are mostly one-class-per-file.
- Character state classes are split into:
  - `characters/character_states/` for locomotion
  - `characters/character_states/vehicles/` for vehicle interaction states
- Interfaces and enums are kept in dedicated folders.
- Runtime behavior frequently depends on GLTF object `userData` values rather than code-side configuration files.

## 5. Key Entry Points
### Main application/library entry points
- **Public library entry:** `src/ts/sketchbook.ts`
  - imports CSS
  - exports `World`
- **Demo HTML entry:** `index.html`
  - loads `build/sketchbook.min.js`
  - calls `new Sketchbook.World('build/assets/world.glb')`

### Primary runtime entry class
- **`World` (`src/ts/world/World.ts`)** is the core entry point for all engine behavior.

### API endpoints overview
- No HTTP API layer or server endpoints exist in this repository.
- The exposed API is a browser-side JS/TS API centered on constructing `World`.

### CLI commands
No project CLI exists. The practical commands are npm scripts:
- `npm run dev` - run webpack dev server.
- `npm run build` - build production bundle.

### Background jobs/workers
- No web workers, backend workers, or job processors found.
- The runtime loop is a browser `requestAnimationFrame` loop inside `World.render()`.

## 6. Core Concepts
### Scene-driven gameplay metadata
A crucial concept in this project is that GLTF/GLB scene objects carry **gameplay metadata** in `userData`. `World.loadScene()` and vehicle/seat parsers depend on this.

Observed world-level `userData.data` values:
- `physics`
- `path`
- `scenario`

Observed scenario/spawn metadata:
- `data = spawn`
- `type = player | car | airplane | heli`
- optional `driver = player | ai`
- optional `first_node` for AI pathing

Observed vehicle metadata:
- `seat`
- `camera`
- `wheel`
- `collision`
- `navmesh`
- `rotor`
- `rudder`
- `elevator`
- `aileron`
- `steering_wheel`

### World-owned update model
- `IUpdatable` defines `updateOrder` and `update(...)`.
- `World.registerUpdatable()` sorts everything into a single update list.
- Important observed order:
  - Characters: 1
  - Vehicles: 2
  - InputManager: 3
  - CameraOperator: 4
  - Sky: 5
  - Ocean: 10

### Entity model
- `IWorldEntity` extends the update concept with `addToWorld()` / `removeFromWorld()`.
- `World.add()` and `World.remove()` are the standard lifecycle hooks.

### Character state machine
- Character behavior is implemented as explicit state classes implementing `ICharacterState`.
- Locomotion states include idle, start-walk, walk, sprint, jump, falling, and landing states.
- Vehicle interaction states include opening door, entering vehicle, driving, sitting, switching seats, and exiting.

### Control abstraction
- Input is mapped to named actions via `KeyBinding` objects instead of raw key checks throughout logic.
- `IInputReceiver` allows camera, character, and vehicle to all act as active input targets.
- `IControllable` lets a character delegate input to a vehicle.

### Spring-smoothed movement
- Character motion and some vehicle controls use spring simulators for smoothing rather than direct transforms.
- Physics + springs + animation are combined for an arcade feel.

## 7. Development Patterns
### Code organization patterns
- Strong separation by subsystem: world/core/characters/vehicles/physics/interfaces/enums.
- Heavy use of class-based OO design.
- Runtime content is data-driven from GLTF metadata rather than JSON config files.

### Error handling conventions
- Minimal/mostly runtime-console-oriented.
- Examples:
  - unsupported WebGL shows a SweetAlert warning
  - GLTF loading errors are logged to `console.error`
  - restart without a scenario warns in console
- No centralized error boundary or typed error model.

### Logging/debugging practices
- Debug toggles are exposed through dat.GUI.
- `Debug_Physics` enables `CannonDebugRenderer` and character raycast box visibility.
- `Debug_FPS` toggles Stats overlay visibility.
- Some console logging/warnings are present.

### Configuration management
There is **no env-var-based configuration system**.
Observed configuration comes from:
- hardcoded defaults in `World.createParamsGUI()`
- build config files (`webpack.*.js`, `tsconfig.json`)
- README instructions

Runtime world params include:
- `Pointer_Lock`
- `Mouse_Sensitivity`
- `Time_Scale`
- `Shadows`
- `FXAA`
- `Debug_Physics`
- `Debug_FPS`
- `Sun_Elevation`
- `Sun_Rotation`

### Authentication/authorization
- None. This is a client-side engine/demo, not a multi-user app.

### Input and control patterns
- `InputManager` routes DOM input to one active receiver.
- Free camera, character, and vehicles all implement `IInputReceiver`.
- Shared shortcuts appear across control modes:
  - mouse wheel adjusts time scale
  - `Shift+C` exits to free camera / returns from it
  - `Shift+R` restarts the current scenario

### Character patterns
- Character remains the core actor even while driving.
- Vehicle control is delegation, not replacement.
- AI uses the same action abstraction as player input.
- Animation timing drives gameplay events (jumps, door opening/closing, entry/exit transitions).

### Vehicle/physics patterns
- Vehicles are authored from GLTF metadata.
- Base `Vehicle` uses `CANNON.RaycastVehicle` plus a chassis body.
- Per-vehicle physics are arcade-style and mutate body velocity/angular velocity in `preStep` callbacks.
- Doors use a bespoke pseudo-physics system rather than rigidbody joints.

## 8. Testing Strategy
### Current state
- No formal automated test suite was found.
- No `test/`, `__tests__/`, Jest/Vitest/Mocha/Cypress/Playwright configuration, or `npm test` script exists.
- CI (`.travis.yml`) only runs `npm run build`.

### Practical validation approach
Testing appears to be primarily **manual**:
1. Run `npm run dev`.
2. Open the browser demo.
3. Interact with scenarios, character controls, vehicles, and UI.

### Coverage implications
Areas that would require manual regression checks after changes:
- scene loading and GLTF metadata parsing
- character locomotion transitions
- vehicle entry/exit states
- per-vehicle handling behavior
- scenario spawning and AI path following
- camera/input/UI interactions

### Mocking/stubbing patterns
- None observed.

### Test data management
- Runtime uses committed GLB fixtures in `build/assets/` as de facto test/demo content.

## 9. Getting Started
### Prerequisites
- **Node.js 16 LTS** is recommended in `README.md`.
- A browser with WebGL support.
- For content authoring, Blender is relevant but not required to run the demo.

### Setup instructions
1. Install dependencies:
   - `npm install`
2. Start local development server:
   - `npm run dev`
3. Open:
   - `http://localhost:8080`

### Production build
- `npm run build`

### Common development tasks
- **Run demo locally:** `npm run dev`
- **Build distributable bundle:** `npm run build`
- **Inspect library entry:** `src/ts/sketchbook.ts`
- **Inspect main runtime orchestration:** `src/ts/world/World.ts`
- **Modify assets/content:** edit `.blend` in `src/blend/`, export/update `.glb` in `build/assets/`

### Useful commands
- `npm install`
- `npm run dev`
- `npm run build`

### Runtime controls worth knowing
Character-related controls observed in code/UI conventions:
- `W/A/S/D` move
- `Shift` run
- `Space` jump
- `F` enter/exit driver seat
- `G` enter passenger seat
- `X` switch seats
- `V` vehicle camera view toggle
- `Shift+C` free camera handoff
- `Shift+R` restart scenario
- Mouse wheel changes time scale

## 10. Areas of Complexity
### 1. GLTF metadata contract
This is the most important complexity for maintainers and agents:
- world behavior depends on specific object names and `userData` keys authored in Blender/GLTF.
- scenarios, spawns, paths, seats, doors, wheels, collisions, cameras, and control surfaces are all metadata-driven.
- seemingly simple asset changes can break runtime logic if metadata conventions are not preserved.

### 2. Character state machine + animation coupling
- Many gameplay transitions depend on animation timing.
- Movement state logic spans many files under `characters/character_states/`.
- Vehicle interactions add another state-machine layer under `character_states/vehicles/`.
- Changes must respect both animation names and transition timing.

### 3. Character/vehicle control delegation
- The character remains the top-level actor while controlling a vehicle.
- Input transfer, seat occupancy, exit rules, and AI all depend on this design.
- Bugs can appear if control receiver state, seat occupancy, and animation state diverge.

### 4. Mixed arcade/physics model
- Cannon provides rigid bodies and raycast vehicles, but actual handling is heavily custom.
- Cars, airplanes, and helicopters each use different `preStep` logic.
- The system is intentionally arcade-like, not physically realistic.
- Tuning changes can have broad side effects.

### 5. Manual asset/build pipeline
- `build/` is committed and doubles as a distributable output location.
- `.glb` assets are loaded externally, not bundled by webpack.
- Blender source files exist, but there is no automated export pipeline.
- Source/build drift is a real risk.

### 6. Aging toolchain / technical debt
Observed debt/risk areas:
- Archived project status.
- Older stack: TypeScript 3.9, webpack 4, webpack-dev-server 3, TSLint, Three.js 0.113.
- No automated tests.
- Minimal CI.
- Runtime DOM creation via jQuery and remote Google Fonts makes embedding less isolated.
- `build/` outputs are committed, but no automation guarantees synchronization with source.
- `InfoStack` appears present but unused/incompletely wired.
- `src/css/modules/animate.css` appears present but not imported by `src/css/main.css`.

## Additional Notes for Future Agents
### Most important files to read first
1. `README.md`
2. `package.json`
3. `src/ts/sketchbook.ts`
4. `src/ts/world/World.ts`
5. `src/ts/characters/Character.ts`
6. `src/ts/vehicles/Vehicle.ts`
7. `src/ts/world/Scenario.ts`
8. `src/ts/core/InputManager.ts`
9. `src/ts/core/CameraOperator.ts`
10. `src/ts/core/FunctionLibrary.ts`

### If you are changing gameplay/content
Also inspect:
- `src/ts/characters/character_states/**/*`
- `src/ts/vehicles/*`
- `src/ts/world/CharacterSpawnPoint.ts`
- `src/ts/world/VehicleSpawnPoint.ts`
- `src/ts/world/Path.ts`
- `tools/PathGen.py`

### If you are changing build/distribution
Inspect:
- `webpack.common.js`
- `webpack.dev.js`
- `webpack.prod.js`
- `tsconfig.json`
- `build/` contents and assumptions in runtime asset paths
