# VR Experience Studio

A mobile Three.js space explorer for iPhone and DIY Cardboard-style viewers.

## Features
- 360-degree space scene with selectable Jupiter, Saturn, Mars, Moon, nebula, ocean, and ice worlds
- Real planetary surface maps for Jupiter, Saturn, Mars, and the Moon
- Custom scene description box with local prompt interpretation
- Toggle rings, moons, asteroids, nebula, and stars
- iPhone device-orientation permission for head rotation
- Camera permission request and temporary setup preview; camera is stopped after setup
- Side-by-side stereoscopic view with adjustable eye spacing and field of view
- Recenter and fullscreen controls

## Open the experience
Visit https://rccofficial.github.io/VRexperience/ in Safari. An internet connection is needed for Three.js and planetary texture maps.

## Important limitations
The description box configures built-in procedural scenes; it is not connected to a remote generative AI model. A true AI-generated custom 3D world would require a secure backend/API connection. Camera access is requested for a temporary preview only and is not used for positional tracking. iPhone orientation sensors track rotation, not reliable physical position. Safari does not provide reliable room-scale tracking through this page.

## Credits
Planet surface maps for Jupiter, Saturn, Mars, and the Moon: Solar System Scope, https://www.solarsystemscope.com/textures/, licensed under Creative Commons Attribution 4.0 International (CC BY 4.0).

## Safety
Use the headset while seated or standing still. Do not walk around while wearing an enclosed headset. Use proper optical VR lenses; ordinary bottle plastic is not a suitable substitute.
