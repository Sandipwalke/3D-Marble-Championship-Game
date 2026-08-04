# 3D Marble Championship Game

A high-quality 3D marble racing game built with Three.js featuring 10 unique stadiums/worlds.

## Assets Attribution

This game uses the following freely available (CC0/Public Domain) assets:

### Textures
All textures are from **Three.js Examples** (MIT License):
- `assets/textures/floor_diffuse.jpg` - Checkerboard floor texture
- `assets/textures/floor_normal.jpg` - Floor normal map
- `assets/textures/wood_diffuse.jpg` - Wood grain texture
- `assets/textures/brick_diffuse.jpg` - Brick wall texture
- `assets/textures/lava.jpg` - Lava flow texture
- `assets/textures/water_normal.jpg` - Water normal map
- `assets/textures/roughness.jpg` - Roughness map

Source: https://github.com/mrdoob/three.js/tree/master/examples/textures

### HDRI Environment Maps
Environment maps are from **Poly Haven** (CC0 License):
- `assets/hdri/sunset_industrial.hdr` - Industrial sunset HDR
- `assets/hdri/vignaioli_night.hdr` - Night sky HDR

Source: https://polyhaven.com/hdris

### 3D Models (Optional)
Optional GLTF models available from Three.js Examples:
- DamagedHelmet
- Duck
- Flamingo
- Fox

Source: https://github.com/mrdoob/three.js/tree/master/examples/models/gltf

## Running the Game

1. Serve the files using a local web server:
   ```bash
   python -m http.server 8000
   # or
   npx serve .
   ```

2. Open `http://localhost:8000/marble-championship.html` in a browser with WebGL support.

## Controls

- **WASD / Arrow Keys** - Move marble
- **Space** - Boost
- **Shift** - Slow motion
- **ESC** - Pause

## Game Features

- 10 unique themed stadiums
- Collectible gems with particle effects
- Star rating system
- Progressive stadium unlocking
- Post-processing effects (bloom, vignette)
- HDR environment lighting
- Custom marble shader with fresnel rim lighting

## License

This game's code is released under the MIT License.
All external assets retain their original licenses (Three.js - MIT, Poly Haven - CC0).
