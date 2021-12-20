**This information is current as of December 20, 2021.**

### Assigning an enemy prefab to an enemy wave

1. Navigate to the `Waves` folder in **Project Assets**.
2. Right-click, then select `Create`->`Enemy Wave Config`.
3. Assign a name to the new wave.
4. With the wave selected, click the **Lock button** in the **Inspector**.
5. Navigate to the `Prefabs` folder. Drag and drop your enemy prefab into the Inspector next to `Enemy Prefab`.
6. Adjust the `timeBetweenSpawns`, `numberOfEnemies`, and `damageDealt` variables to your liking using the **Inspector**.

### Assigning an enemy wave to the Enemy Spawner

1. Deselect the **Lock button** in the **Inspector**.
2. Select the `Enemy Spawner` game object in the **Hierarchy**.
3. Click the **Lock button** in the **Inspector**.
4. Navigate to the `Waves` folder. Drag and drop your enemy wave into the **Inspector** under `Wave Configs`. This should add an extra element under the `Wave Configs` sub-heading.