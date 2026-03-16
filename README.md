# vr-lenspark
日本語のREADMEはこちらです: [README.ja.md](README.ja.md)

VR-lenspark is a Three.js-based WebXR application that showcases various food items at LensPark, a virtual reality cafe.

## Demo
The demo can be accessed at [https://code4fukui.github.io/vr-lenspark/](https://code4fukui.github.io/vr-lenspark/), which supports both Quest and Vision Pro headsets.

## Features
- Displays 3D models of a waffle and a hot sandwich in a virtual environment
- Adds text labels to each item
- Supports WebXR for immersive virtual reality experiences
- Uses Three.js and related libraries for rendering and interaction

## Requirements
- A WebXR-enabled browser (e.g., Chrome or Edge) or a VR headset like Oculus Quest or Vision Pro

## Usage
To run the application locally:

1. Clone the repository: `git clone https://github.com/code4fukui/vr-lenspark.git`
2. Navigate to the project directory: `cd vr-lenspark`
3. Serve the files using a local web server (e.g., `python -m http.server 8000`)
4. Open the application in your browser at `http://localhost:8000`

## Data / API
The application uses 3D models of the food items, which are loaded from the local `lenspark-waffle.glb` and `lenspark-hotsand.glb` files.

## License
This project is licensed under the [MIT License](LICENSE).
