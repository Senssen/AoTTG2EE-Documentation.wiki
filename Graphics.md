<img width="637" height="375" alt="afbeelding" src="https://github.com/user-attachments/assets/d06c7fe5-cb93-402a-bf32-86a188c57600" />

A lot of new visuals have been added to the mod, and to make sure the less powerful PCs aren't left out, we have provided a bunch of settings to go along with it. The graphic settings from base AoTTG2 still apply too.

## LOD (Level of Detail)
We use Level of Detail on some models, which basically means they get lowered to lower poly or even 2D sprite models to reduce rendering overhead. This isn't as obvious, but is controlled by your Preset Quality.

## Cloud Settings
Our volumetric clouds are not the easiest thing to run, and thus you can set their quality lower or disable them entirely to gain a good boost to your frames. Note that disabling volumetric clouds does not get rid of the clouds, but changes them to regular noise based ones.

<img width="472" height="277" alt="afbeelding" src="https://github.com/user-attachments/assets/2092620b-4ed5-4eb1-b4af-9860b0430712" />

## Terrain Settings
Terrain is among the heaviest things in Unity. We use a Microsplat package to help this, but generally due to Unity's dated way of handling this object, there's not much we can really do. 

We did provide a pixel error setting though. Pixel error basically is LOD for terrain and dictates its accuracy when reading the heightmap. Higher values are thus more performant but also make the terrain more jagged and inaccurate. The max is 200.
### Detail Sliders
We have also provided detail sliders. These will be your first major hit to FPS usually, setting the distance or density too high. You can really only have one or the other. If you prefer lush grass, keep your density high and distance lower, if you prefer distant foliage, do the opposite. Tree distance is for terrain trees, it is likely some maps do not use terrain trees and just have prefabs placed. This setting will not work for those.

<img width="472" height="277" alt="afbeelding" src="https://github.com/user-attachments/assets/2f42f882-b200-461d-8dd8-c498a3e6dcd3" />

## Volumetric Fog
A simple bool that enables Volumetric/Atmospheric Fog. This image effect fog allows for correct blending between the horizon and cloud level, and allows light to scatter through it. This fog is layered ontop of the Unity Fog. You can disable this for a light improvement on performance, at the cost of a worse horizon.



