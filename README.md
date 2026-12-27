A free RC flight simulator that runs in a browser or as a desktop app. Build any plane, change its motor, prop, battery and geometry, and the physics changes with it. It also has an ArduPlane-style autopilot with a map-based mission planner, LAN dogfights and phone touch controls.

It started as a replacement for Phoenix RC on laptops that can't run it. It is an independent project and is not affiliated with Phoenix RC or ArduPilot.

Quick start

Desktop app (recommended, uses your discrete GPU): install Node.js 18+, then double-click run.bat. Build a single NightCityRC.exe with build-exe.bat.

Browser only: run node server.js and open http://localhost:8080 in Chrome or Edge. Phones on the same Wi-Fi or hotspot open http://<pc-address>:8080.

Check the first line of the on-screen display. It shows the GPU in use and the frame rate. If it says Intel on a laptop with an NVIDIA or AMD card, run make-rtx-default.bat and restart.

What it can do

Flight model

Six-degree-of-freedom rigid body with a quaternion attitude, updated 500 times a second.
Aerodynamics built up from the parts of the plane: wetted area, wing and control-surface areas, skin friction that depends on Reynolds number, fuselage drag from its side profile, neutral point, static margin and stall.
Control surfaces (ailerons, elevator, rudder, flaps) have their own size and throw. Flaps and retractable landing gear are animated.
An optimal-CG calculator, and an option to re-centre the CG automatically before every takeoff.

Powertrain

Motor, prop, ESC and battery are all modelled. Thrust, current, voltage sag, battery life and heat are calculated from them.
The ESC and motor can overheat and burn out. A battery that is too small or sagging shows up as lost power.
Motors from small 2212s up to large outrunners, plus a custom motor.

World

Procedural terrain with hills, a lake, trees and a runway, with a horizon about 12 km away.
Wind with a boundary-layer profile, turbulence, gusts and thermals. Rain and fog.
Sky choices from Poly Haven, offline procedural skies, or your own .hdr.

Views

Third person (zoom and orbit), cockpit with instruments, ground pilot and FPV nose camera. The FPV camera takes its orientation straight from the airframe quaternion, so it has no gimbal lock.

Games

Free flight, ring course, spot landing, bombing range, dead-stick landing.
Online dogfight and tailchase for two or more players on a LAN or hotspot.

Autopilot and mission planner (press M)

Flight modes: MANUAL, STABILIZE, FBWA, FBWB, CIRCLE, LOITER, RTL and AUTO.
Waypoints placed on a satellite or street map. Commands: WAYPOINT, LOITER_UNLIM, LOITER_TIME, LAND, RETURN_TO_LAUNCH, TAKEOFF.
.waypoints (QGC WPL 110) and .param import and export, using ArduPlane parameter names. Defaults are worked out from each plane's stall speed.

Controls

Keyboard, Xbox and generic USB or Bluetooth gamepads, FlySky-style USB transmitters (per-channel axis mapping and reverse), and phone touch sticks.

Graphics

Procedural PBR ground and asphalt, bloom, light shafts, planar reflections on the lake and a wet runway, four colour grades, and a Low, Medium or High preset.
Everything you can change
Plane and presets
Plane presets: Trainer, Flying Wing, Aerobatic, Glider, STOL Cub, Warbird, Heavy Bomber, Speed Wing. Save your own with Apply / save plane, and Export / Import.
STL import: bring your own model. Mass, inertia, areas and aero values are derived from the mesh. Settings: nose direction, which axis is up, file units, plane type, all-up mass and thrust-to-weight.
Geometry and surfaces

All fields are independent and have no limits:

Wing span, wing chord, fuselage length.
Tailplane span and chord, fin height.
Aileron span, chord and throw. Elevator chord and throw. Rudder chord and throw. Flap span, chord and throw.
Added camber, fuselage width and height, fuselage height scale, fuselage colour.
CG position as a percentage of chord, target static margin, Apply optimal CG, auto-centre CG before every takeoff.
Edit fuselage side profile: drag the points. The shape changes drag and the aerodynamics.
Reset geometry.
Airframe
Flaps: Up, Take-off, Landing (key F).
Landing gear up or down (key G).
Wing aerofoil: NACA 4-digit and 5-digit dropdown with a guide to which one suits which job, or load your own polar file.
Thermals on or off.
Powertrain
Simulate on or off (off uses the preset's thrust).
Motor: SunnySky X2212, X2216 and X4125 variants, Cobra 2217, DYS D2830, D2826 and D3536, Turnigy SK3 5065 and 6354, T-Motor AT4130 (230, 300 and 450 KV), or Custom (KV, resistance, no-load current, maximum current, weight).
Prop: diameter and pitch in inches.
Battery: Tattu 3S and 4S packs, typical 6S, 8S, 10S and 12S packs, or Custom (cells, capacity, C rating, weight).
ESC rating: 10, 20, 30, 40, 60, 80, 100, 120 or 150 A. Too small and it overheats.
Weather and failures
Wind speed and direction, turbulence, rain, fog.
Random failure in flight on or off. Failures include engine out, prop break, jammed control surfaces, weak elevator and wing damage.
A belly landing with the gear up scrapes and kills the engine.
Launch and games
Launch: runway takeoff or hand throw (speed, angle, height, and whether the motor is on at release).
Game: free flight, ring course, spot landing, bombing range, dead-stick landing, dogfight, tailchase.
Bombs (key B): single x6, salvo of 3, ripple all 6, one heavy.
View and graphics
View: third person, cockpit, ground pilot, FPV (key V cycles, mouse wheel zooms, drag orbits). Cockpit has an "instruments only" option.
FPV: tilt, field of view and camera smoothing.
Quality: Low, Medium or High (reloads the page). Post FX, planar reflections and light shafts can be switched on and off.
Grade: Cyberpunk, Cinematic, Neutral, Vintage. Bloom strength and exposure sliders.
Sky: Plain, Cloudy day, Sunset, Night City (offline), Partly cloudy, Soft evening, Venice sunset, Night golf course (Poly Haven), or your own .hdr.
Sound on or off.
Controller
Pick an axis for each channel and reverse any of them. Xbox preset: right stick roll and pitch, left stick rudder, triggers for throttle, A to reset, Y for camera.
Online play
Name and host box. One player runs the server (the desktop app does this automatically) and the others connect with host:8080.
Keys
Key	Action
W / S	Elevator (W = nose down)
A / D	Aileron
Q / E	Rudder
Shift / Ctrl	Throttle up and down
R	Reset
V or C	Cycle camera
F / G	Flaps, gear
B	Drop bomb
Space	Guns (dogfight)
P	Pause
H	Hide panels
M	Mission planner
F10 / F11 / F12	GPU info, fullscreen, dev tools (desktop app)
Phone controls

Left stick: up and down is throttle (it holds), left and right is rudder. Right stick: aileron and elevator (drag down to pull up). Buttons: MENU, RESET, CAM, FLAP, GEAR, BOMB, FIRE, FULL. Use landscape. The gear button won't retract the gear while you are on the ground.

Limits and honesty
The flight model is simplified. Use it to check a design and rehearse an autopilot setup, not as a substitute for a real test flight.
Motor, battery and ESC figures are typical or estimated values, and some are marked "est." in the list. Check them against the maker's datasheet before relying on them.
The autopilot is ArduPlane-style, not ArduPilot itself. Autonomous landing and automatic takeoff have had little testing.
Airfoil data is a built-in approximation and is not pulled live from airfoiltools.com.
Not built yet: wing planforms (elliptical, delta, diamond), tail types (T, V, H, twin boom), tip stalls and wingtip vortices, multi-engine placement, VTOL, an ArduPilot SITL bridge, hydraulic erosion and geometry clipmaps, Rayleigh sky scattering, and Mach effects.
Project layout
main.js: Electron shell and GPU switches.
server.js: static server and dogfight relay. Also runs alone with node server.js.
app/index.html: the whole simulator. Physics is the block between /*PHYSICS*/ and /*END*/, with no DOM, so it can be tested in Node.
app/vendor/: three.js and Leaflet, bundled for offline use.
Third-party

three.js (MIT) and Leaflet (BSD-2-Clause) are bundled in app/vendor. Sky HDRIs are loaded from Poly Haven (CC0).

License

Add a LICENSE file of your choice (MIT is a common choice).

---

## Source Code Access

The source code for this project is maintained in a private repository
to protect the intellectual property and original implementation.

If you are interested in reviewing the source code for academic,
research, recruitment, collaboration, or commercial evaluation purposes,
please contact me.

Access may be provided upon request, subject to approval.

**Copyright (c) 2026 Veer Kukreti. All Rights Reserved.**

Unauthorised reproduction, redistribution, modification, or commercial
exploitation of the original implementation is not permitted.
