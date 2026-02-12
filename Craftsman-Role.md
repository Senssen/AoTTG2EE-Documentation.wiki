<img width="637" height="375" alt="image" src="https://github.com/user-attachments/assets/c413846f-a9a7-4e13-854f-4a6984f70755" />

The **Craftsman** role replaces the old Builder role in the mod. It expands upon the original concept by introducing additional functionality while removing frustrating mechanics, such as the old placement system.

## How to Use

The Craftsman role is assigned by the **Master Client** through the Expedition players tab. To access this tab, press the pause button and select **Expedition**. Once a player receives the role, they gain access to the **Craftsman Menu**. The keybind for opening this menu can be found under the **Human keybinds** tab.

<img width="472" height="277" alt="image" src="https://github.com/user-attachments/assets/5c177280-7681-4416-add5-8a3db34fa18b" />

## Placing Objects
Opening the menu displays a list of available **placeable objects**. Selecting an object will:

* Close the menu
* Display a blue-tinted preview of the selected object
* Activate **Builder Mode**, temporarily disabling certain actions

<img width="472" height="277" alt="image" src="https://github.com/user-attachments/assets/c74daaac-67cc-4220-b9b6-6333e5d99edc" />


To place the object, use the **Place Object** keybind.

## Deleting Objects

Holding the **Delete Object** keybind will temporarily hide the preview object.
While holding this keybind, you can remove previously placed objects.

<img width="472" height="277" alt="image" src="https://github.com/user-attachments/assets/81cb76b0-c1a8-4681-beee-ceaf50c6b9de" />

To exit Builder Mode entirely, press the **Escape** key.

## Snapping & Rotation

Placeable objects contain predefined **snap points**. When compatible snap points align, objects will automatically snap together, allowing for easier and more precise building.

Snap points are positioned logically. If an object refuses to snap, it likely does not have a compatible snap point in that position.

When an object preview is snapped, you can rotate it in preset directions using the **Rotate Object** keybind.


## Restraining Weapon & Special Objects

The Craftsman is responsible for placing certain **special objects**, including the Restraining Weapon, which can be used by other roles.

Many of these special objects require a **build time**. During construction:

* The Craftsman enters an animation loop
* The object completes after the build timer finishes

The build process can be interrupted by pressing **Jump**, but doing so will reset the build progress.


## Export & Import
Built placeables on a map can be exported and imported so they can be carried over by hosts. To export you can use:

/exportcraftsman [filename] [worldOrigin]

The world origin being a bool that decides whether the object uses a centralized average origin or the origin is set to 0 0 0. You would use this if you want to conveniently spawn the objects where they were built back into the map.

To import you can use:

/importcraftsman [filename] [pos x,y,z] [rotation x,y,z]

You can of course leave these empty to default to 0,0,0. Scale has not been provided as placeables can't be scaled.


