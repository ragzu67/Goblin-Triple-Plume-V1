# Goblin Engine V1

An Android-friendly Spaceflight Simulator blueprint for a high-thrust, three-engine cluster. Red, purple, and blue accents identify the three requested plume channels.

> **Vanilla SFS limitation:** A blueprint cannot add animated particle effects or recolor engine exhaust. In-game, the three stock Frontier engines use their normal exhaust effect. The colors on the build are static housing accents; the concept preview shows clean, smoke-free colored plumes for visualization only.

![Goblin Engine V1 concept preview](Blueprints/Goblin%20Engine%20V1/preview.svg)

## Package contents

- `Goblin Engine V1.bp` — standalone SFS blueprint JSON export
- `Blueprints/Goblin Engine V1/Blueprint.txt` — SFS blueprint data
- `Blueprints/Goblin Engine V1/Version.txt` — blueprint version (`1.6.0.22`)
- `Blueprints/Goblin Engine V1/preview.svg` — static concept preview
- `Goblin Engine V1.zip` — Android-ready blueprint folder package

The `.bp` export and `Blueprint.txt` contain the same blueprint data. For Android, unzip `Goblin Engine V1.zip` into the game's `Saving/Blueprints` directory. If starting from the `.bp` file, place it in a folder named `Goblin Engine V1` under `Saving/Blueprints` and rename it `Blueprint.txt`.

## Android install

1. Download or clone this repository and extract it if needed.
2. Copy the `Goblin Engine V1` folder into the game's `Saving/Blueprints` directory.
3. Open Spaceflight Simulator's blueprint list and load **Goblin Engine V1**.

The exact save path varies by SFS release and Android version. On Android 11 and later, use a file manager that can access the game's `Android/data` folder.

## Build

The blueprint uses one wide fuel tank, three stock Frontier engines, five stock struts as fuel-line/cable details, and small red/purple/blue fuel-tank accents on the engine mount. The struts are visual details and do not alter engine behavior.

If a newer SFS version changes blueprint compatibility, open the blueprint in-game and resave it from the build screen.
