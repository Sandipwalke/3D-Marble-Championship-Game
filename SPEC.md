# Marble Championship 3D - Specification

## 1. Project Overview

**Project Name:** Marble Championship 3D  
**Type:** 3D Browser Game  
**Core Functionality:** A high-quality 3D marble racing game where players control a marble through 10 unique stadiums, collecting gems, avoiding obstacles, and racing against time.  
**Target Users:** Casual gamers seeking an engaging, visually rich gaming experience

---

## 2. Visual & Rendering Specification

### Scene Setup
- **Camera:** Third-person follow camera with smooth interpolation, slight orbit on mouse movement
- **Lighting:** 
  - HDR environment lighting with dynamic shadows
  - Ambient occlusion for depth
  - Rim lighting on marbles for premium feel
- **Environment:** Each stadium has unique skybox, fog, and ambient conditions

### Materials & Effects

**Marble Materials:**
- PBR metallic shaders with high reflectivity
- Chrome, gold, obsidian, crystal variants
- Subsurface scattering for translucent marble effects
- Fresnel-based edge glow

**Stadium Materials:**
- Glossy polished floors with reflections
- Metallic/rustic elements per theme
- Emissive accents and neon outlines

**Post-Processing:**
- Bloom (intensity: 0.8, threshold: 0.6)
- Screen-space reflections
- Depth of field (subtle, bokeh)
- Color grading per stadium theme
- Vignette (subtle, 0.3 intensity)
- Chromatic aberration (minimal, 0.002)

### Color Palette
Each stadium has a unique dominant color scheme:
1. **Neon City** - Cyberpunk purples/pinks (#9D4EDD, #FF006E)
2. **Ancient Temple** - Golds/browns (#C9A227, #8B4513)
3. **Frozen Glacier** - Icy blues/whites (#00B4D8, #CAF0F8)
4. **Volcanic Forge** - Reds/oranges (#FF4500, #FF6B35)
5. **Space Station** - Deep blues/silvers (#1A1A2E, #C0C0C0)
6. **Enchanted Forest** - Greens/golds (#228B22, #FFD700)
7. **Desert Oasis** - Sands/teals (#F4A460, #20B2AA)
8. **Haunted Mansion** - Purples/grays (#4A0E4E, #2F2F2F)
9. **Underwater Realm** - Aquas/corals (#00CED1, #FF7F50)
10. **Crystal Cavern** - Rainbow prismatic effects

---

## 3. Game Mechanics

### Core Gameplay
- **Controls:** WASD/Arrow keys for movement, Space for boost, Shift for slow-mo
- **Physics:** Realistic marble rolling with momentum, friction, and bounce
- **Objectives:** Collect gems, reach checkpoints, avoid hazards

### Scoring System
- Gems: 100 points each
- Time bonus: 10000 - (time in seconds × 10)
- Perfect run bonus: 5000 points
- Combo multiplier for consecutive gem collects

### Progression
- Unlocked stadiums based on completion
- Star rating (1-3) per stadium based on score
- Total gems collected across all stadiums

---

## 4. Stadium Specifications

### Stadium 1: Neon City
- **Layout:** Urban streets with ramps and loops
- **Hazards:** Moving neon barriers, laser grids
- **Collectibles:** 30 gems, time limit 90s
- **Theme:** Synthwave/cyberpunk

### Stadium 2: Ancient Temple
- **Layout:** Ruined corridors with crumbling platforms
- **Hazards:** Rolling boulders, spike traps
- **Collectibles:** 25 gems, time limit 120s
- **Theme:** Indiana Jones meets marble chaos

### Stadium 3: Frozen Glacier
- **Layout:** Slippery ice paths over bottomless pits
- **Hazards:** Ice shards, freezing mist zones
- **Collectibles:** 35 gems, time limit 100s
- **Theme:** Slippery physics challenge

### Stadium 4: Volcanic Forge
- **Layout:** Lava channels with narrow bridges
- **Hazards:** Lava geysers, falling embers
- **Collectibles:** 25 gems, time limit 90s
- **Theme:** Intense survival racing

### Stadium 5: Space Station
- **Layout:** Zero-gravity sections, rotating modules
- **Hazards:** Asteroid debris, tractor beams
- **Collectibles:** 40 gems, time limit 110s
- **Theme:** Floaty, momentum-based

### Stadium 6: Enchanted Forest
- **Layout:** Mushroom paths, tree canopies
- **Hazards:** Venomous plants, falling leaves
- **Collectibles:** 30 gems, time limit 100s
- **Theme:** Whimsical and magical

### Stadium 7: Desert Oasis
- **Layout:** Sand dunes with hidden quicksand
- **Hazards:** Tumbleweeds, sandstorms
- **Collectibles:** 35 gems, time limit 95s
- **Theme:** Sweeping vistas

### Stadium 8: Haunted Mansion
- **Layout:** Dark corridors, hidden passages
- **Hazards:** Ghosts, creaky floors, swinging chandeliers
- **Collectibles:** 25 gems, time limit 130s
- **Theme:** Spooky atmosphere

### Stadium 9: Underwater Realm
- **Layout:** Coral reefs, underwater caves
- **Hazards:** Electric eels, crushing currents
- **Collectibles:** 35 gems, time limit 105s
- **Theme:** Bioluminescent beauty

### Stadium 10: Crystal Cavern
- **Layout:** Prismatic tunnels, mirror puzzles
- **Hazards:** Light beams, crystal spikes
- **Collectibles:** 45 gems, time limit 120s
- **Theme:** Ultimate visual showcase

---

## 5. UI Specification

### HUD Elements
- Current score (top-right, animated)
- Timer countdown (top-center, pulsing when low)
- Gem counter with icon (top-left)
- Current stadium name (bottom-center, fades after 3s)
- Speed indicator (bottom-right)

### Menu Screens
- **Main Menu:** Animated marble logo, stadium selection carousel
- **Stadium Select:** 10 stadium cards with preview images, star ratings
- **Pause Menu:** Resume, restart, quit options
- **Results Screen:** Score breakdown, star rating reveal, next stadium button

### Typography
- Primary font: "Orbitron" (futuristic, readable)
- Secondary font: "Rajdhani" (clean UI text)

### Visual Style
- Glassmorphism panels with blur
- Animated gem icons
- Particle effects on UI interactions
- Smooth transitions (300ms ease-out)

---

## 6. Audio Specification

### Sound Effects
- Marble rolling (velocity-based pitch)
- Gem collection (sparkle chime)
- Boost activation (whoosh)
- Hazard hit (impact sound)
- Menu navigation clicks

### Background Music
- Per-stadium ambient tracks
- Synthwave for Neon City
- Orchestral for Ancient Temple
- Ambient for others

---

## 7. Technical Specification

### Framework
- Three.js r158+ for 3D rendering
- Single HTML file with embedded CSS/JS
- WebGL 2.0 with fallback

### Performance Targets
- 60 FPS on mid-range hardware
- Progressive loading for textures
- LOD system for distant objects

### Asset Sources
- Procedurally generated 3D geometry
- PBR textures from polyhaven.com (CC0)
- Custom shaders for special effects
- Environment maps from HDRIHeaven

---

## 8. Acceptance Criteria

1. ✅ Game loads and displays main menu
2. ✅ All 10 stadiums are selectable and playable
3. ✅ Marble responds to WASD/Arrow controls smoothly
4. ✅ Gems are collectible with visual/audio feedback
5. ✅ Each stadium has unique visual theme
6. ✅ Timer counts down and ends game appropriately
7. ✅ Score displays and updates in real-time
8. ✅ Results screen shows after completing a stadium
9. ✅ Post-processing effects are visible
10. ✅ Game runs at acceptable framerate
11. ✅ Responsive to different screen sizes
12. ✅ No console errors during gameplay
