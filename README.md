# VR Experience Studio

A mobile Three.js space explorer for iPhone and DIY Cardboard-style viewers.

## Features
- 360-degree space scene with selectable Jupiter, Saturn, Mars, Moon, nebula, ocean, and ice worlds
- Custom scene description box with local prompt interpretation
- Toggle rings, moons, asteroids, nebula, and stars
- iPhone device-orientation permission for head rotation
- Camera permission request and temporary camera preview
- Side-by-side stereoscopic view with adjustable eye spacing and field of view
- Recenter and fullscreen controls

## Open the experience
Visit https://rccofficial.github.io/VRexperience/ in Safari. An internet connection is needed to load Three.js from jsDelivr.

## Important limitations
The description box configures built-in procedural scenes; it is not connected to a remote generative AI model. A true AI-generated custom 3D world would require a secure backend/API connection. Camera access is requested for a temporary preview only and is not used for positional tracking. iPhone orientation sensors track rotation, not reliable physical position. Safari does not provide reliable room-scale tracking through this page.

## Safety
Use the headset while seated or standing still. Do not walk around while wearing an enclosed headset. Use proper optical VR lenses; ordinary bottle plastic is not a suitable substitute.
