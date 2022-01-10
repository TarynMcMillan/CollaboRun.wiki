**This information is current as of January 10, 2022.**

1. In the **Project Assets** window, open the **Prefabs** folder. Then click on **Obstacles**.
2. Select one of the existing obstacles in this folder, then press **CTRL-D** to duplicate it.
3. Right-click your new obstacle asset, then select **Rename** to give your asset a new name.
4. Double click the asset to open it in the prefab editor window. In the **Hierarchy**, you will now see a parent object with the asset name plus several child objects containing the sprites for that asset.
5. Select a child object and lock the **Inspector**. Drag and drop your desired sprite into the **Inspector** in the `Sprite Renderer` component. Do this for each of the child objects. Feel free to delete and/or add children to achieve a certain look for your asset.
6. To return to the **Hierarchy**, click the small left-facing arrow next to the prefab name in the **Inspector**. Select the `Obstacle Spawner` asset in the **Hierarchy**. 
7. Drag and drop your obstacle prefab into the **Inspector** under **Obstacles** in the `Obstacle Spawner` component. This will add another element to the public `obstacles` list in the `ObstacleSpawner` class.
8. Your obstacle should now appear randomly when the game is in Play mode! Should you need to remove your obstacle, simply re-select it in the `Obstacle Spawner` component and click the minus button twice. 