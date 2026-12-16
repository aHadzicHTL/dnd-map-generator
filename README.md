# D&D Map Generator

A cross-platform desktop application for procedurally generating and editing fantasy maps for the tabletop role-playing game: Dungeons & Dragons. Built with Java 21 and JavaFX.

---

## Why

In tabletop role-playing games, Dungeon Masters frequently need regional maps to anchor adventures and track world geography. Preparing maps typically forces a compromise:

- **Hand-drawing or complex web editors** (e.g., Inkarnate, World Anvil) offer high detail but demand hours of manual asset placement, steep learning curves, or ongoing monthly subscriptions.
- **Pre-made static maps** are fast to obtain but rigid, making it difficult to align terrain, political borders, or points of interest with custom campaign lore.

This project addresses this by providing an offline-first generator that automates initial landscape and settlement generation while retaining manual editing tools so users can adjust the result to match their campaign needs.

---

## Demo Video

https://github.com/user-attachments/assets/e5501798-c91c-440b-82f0-eca5aa605e1f

---

## What (Features)

### Procedural World Generation
- **Terrain & Biomes:** Heightmaps generated via OpenSimplex2 Fractal Brownian Motion (fBm) noise with configurable octaves, scale, sea level, and radial falloff. Generates distinct biomes (mountains, plains, deserts, tundras, swamps, forests) by combining elevation with temperature and rainfall noise fields.
- **Hydrology Simulation:** Automatic tracing of rivers following downhill elevation gradients to bodies of water or low-lying depressions, along with lake formation.
- **Political Geography:** Procedural kingdom and province borders grown across land cells using Voronoi-style cell expansion with configurable Lloyd's relaxation passes for balanced territorial shapes.
- **Context-Aware Points of Interest (POIs):** Placement of kingdom capitals, mountain caves, border dungeons, historical ruins, and rural settlements (spaced via Poisson-disc sampling).

### Interactive Editing & Customization
- **Province Painting:** Interactive brush mode to paint and reassign territory between kingdoms on the fly, with undo support (`Ctrl+Z`).
- **POI Management:** Create, relocate (drag-and-drop), inspect, and edit points of interest (names, types, descriptions, coordinates) through a dedicated editor dialog and list panel.
- **Text Labels:** Add, move, and customize typographic labels across the map.
- **Tactical Grids:** Overlay configurable square or hexagonal grids with adjustable cell dimensions and opacity.
- **Layer Visibility:** Independent toggles for labels, POIs, water features, grid lines, kingdom borders, and territory color fills.

### Performance & Rendering
- **Software Viewport:** Infinite pan and smooth zoom via Canvas rendering without scene graph overhead.
- **Level of Detail (LOD) Cache:** Multi-resolution grid cache to keep navigation responsive even on large map dimensions (up to 2000 × 2000 cells).
- **Asynchronous Pipeline:** Map computation executes in background threads with stage-by-stage progress feedback to prevent UI lockup.

---

## How (Architecture & Engineering)

### Architecture
The application follows the **Model-View-Presenter (MVP)** pattern to decouple procedural generation algorithms and application state from JavaFX UI components:

- **Model (`MainModel`):** Maintains the active `MapGrid`, cell topology, and label collections.
- **Presenter (`MainPresenter`):** Coordinates user events, initiates asynchronous generation passes, manages the paint undo stack, and controls the rendering loop.
- **View (`MainView`):** Programmatic JavaFX layout containing the central rendering canvas, collapsible toolbars, parameter controls, and layer toggles.

### Generation Pipeline
Map generation is structured as a sequential pipeline implementing the `MapGenerationPass` interface:

```
[ TerrainPass ] ──> [ HydrologyPass ] ──> [ KingdomPass ] ──> [ POIPass ]
```

1. **`TerrainPass`:** Evaluates elevation, temperature, and moisture noise arrays; assigns biomes per cell.
2. **`HydrologyPass`:** Identifies highland water sources and traces river pathways down elevation gradients; fills depressions into lakes.
3. **`KingdomPass`:** Places kingdom capitals and expands territories using cost-based path expansion relaxed through Lloyd's algorithm.
4. **`POIPass`:** Evaluates terrain suitability rules (capitals, border intersections, elevation peaks) and runs Poisson-disc sampling for settlements.

If parameters in a later stage change (e.g., adjusting kingdom count or POI density), the generator can bypass earlier unaffected passes to avoid redundant calculations.

### Tech Stack
- **Language:** Java 21 (using Java Platform Module System / JPMS)
- **UI Toolkit:** JavaFX 21 (`javafx.controls`, `javafx.graphics`, Canvas API)
- **Math & Noise:** `FastNoiseLite` (OpenSimplex2, fBm noise)
- **Build System:** Gradle 8 (Kotlin DSL `build.gradle.kts`) with `jlink` plugin for native packaging
- **Testing:** JUnit 5 (Jupiter)

---

## Getting Started

### Prerequisites
- **JDK 21** or later installed and configured on your `PATH`.

### Build & Run

Clone the repository:
```bash
git clone https://github.com/aHadzicHTL/dnd-map-generator.git
cd dnd-map-generator
```

Run the application:
```bash
# On Linux / macOS
./gradlew run

# On Windows
gradlew.bat run
```

Run automated tests:
```bash
./gradlew test
```

Build a self-contained runtime distribution via jlink:
```bash
./gradlew jlink
```

---

## Project Structure

```text
dnd-map-generator/
├── asciidocs/              # System specifications and documentation
├── build.gradle.kts        # Gradle build configuration (Java 21, JavaFX, jlink)
└── src/
    ├── main/
    │   ├── java/
    │   │   ├── module-info.java
    │   │   └── com/mapbuilder/mapbuilder/
    │   │       ├── Launcher.java
    │   │       ├── MapBuilderApplication.java
    │   │       ├── core/
    │   │       │   ├── map/                # Grid, Cell, Biome, Kingdom, POI definitions, LOD cache
    │   │       │   │   └── generator/      # TerrainPass, HydrologyPass, KingdomPass, POIPass
    │   │       │   └── math/               # FastNoiseLite noise algorithms
    │   │       ├── main/                   # MainModel, MainView, MainPresenter (MVP)
    │   │       └── ui/                     # POI editor, list panels, province tools
    │   └── resources/
    │       ├── assets/                     # Fonts, spritesheets, icons
    │       └── styles.css                  # UI stylesheet
    └── test/                               # JUnit test suites
```

---

## Project Background

Developed as a school software engineering project (SYP 2025/2026) at **HTL Leonding**.

**Contributors:**
- Almir Hadzic
- Erik Reitbauer
- Lukas Grünzweil
- Nico Haider
- Ali Hasem
