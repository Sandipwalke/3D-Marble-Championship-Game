# 3D Marble Championship Game

A high-quality 3D marble racing game built with Three.js featuring 10 unique stadiums/worlds with rich visuals and realistic HDR lighting.

## Assets Attribution

This game uses the following freely available (CC0/Public Domain) assets:

### HDRI Environment Maps (14 total)
From **Poly Haven** (CC0 License):
- `neon.hdr` - Industrial powerplant (for Neon City)
- `sunset.hdr` - Industrial sunset
- `night.hdr` - Night vineyard (for Space, Haunted Mansion)
- `forest.hdr` - Forest slope (for Enchanted Forest)
- `meadow.hdr` - Kloppenheim meadow (for Frozen Glacier)
- `temple.hdr` - Dreifaltigkeitsberg (for Ancient Temple)
- `church.hdr` - Church with blue sky
- `fireplace.hdr` - Warm fireplace (for Volcanic Forge)
- `sunflowers.hdr` - Sunflowers field (for Desert Oasis)
- `river.hdr` - Lilienstein riverside (for Underwater Realm)
- `desert_night.hdr` - Satara night desert
- `city.hdr` - San Giuseppe bridge
- `studio.hdr` / `studio2.hdr` - Studio lighting (for Crystal Cavern)

Source: https://polyhaven.com/hdris

### Textures (9 total)
From **Three.js Examples** (MIT License):
- `floor_diffuse.jpg` - Checkerboard floor
- `floor_normal.jpg` - Floor normal map
- `wood_diffuse.jpg` - Wood grain
- `brick_diffuse.jpg` - Brick wall
- `lava.jpg` - Lava flow
- `water_normal.jpg` / `waternormals.jpg` - Water normal maps
- `roughness.jpg` - Roughness map

Source: https://github.com/mrdoob/three.js/tree/master/examples/textures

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

## 10 Stadiums with Unique Themes

1. **Neon City** - Cyberpunk with neon pillars, glowing towers, animated grid
2. **Ancient Temple** - Golden ruins with brick textures, warm lighting
3. **Frozen Glacier** - Ice crystals with transmission/glass materials, blue tones
4. **Volcanic Forge** - Glowing lava pools, volcanic rocks, orange atmosphere
5. **Space Station** - Floating asteroids with animation, dark environment
6. **Enchanted Forest** - Trees, mushrooms, green atmosphere
7. **Desert Oasis** - Cacti, sand dunes, warm sunset lighting
8. **Haunted Mansion** - Tombstones, floating lanterns, dark purple atmosphere
9. **Underwater Realm** - Coral formations, swaying seaweed, blue-green tones
10. **Crystal Cavern** - Prismatic iridescent crystals with rainbow effects

## Game Features

- **HDR Environment Lighting** - Unique HDRI per stadium for realistic reflections
- **Themed Obstacles & Decorations** - Each stadium has unique 3D elements
- **Dynamic Animations** - Floating asteroids, swaying seaweed, glowing lava
- **PBR Materials** - Proper metalness, roughness, transmission, iridescence
- **Post-Processing** - Bloom, vignette for cinematic look
- **Custom Marble Shader** - Fresnel rim lighting, subsurface scattering effect
- **Collectible Gems** - Particle effects on collection
- **Star Rating System** - 1-3 stars based on score
- **Progressive Unlocking** - Complete stadiums to unlock new ones

## License

This game's code is released under the MIT License.
All external assets retain their original licenses (Three.js - MIT, Poly Haven - CC0).
