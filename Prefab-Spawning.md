<img width="637" height="375" alt="afbeelding" src="https://github.com/user-attachments/assets/8f1c124f-a8f2-47f9-9b6a-e0907fea523a" />

Using our prefab spawn commands you are able to spawn imported prefabs (using Asset Bundles) easily at runtime while your room is running. While this is likely redundant considering the strength of CL, this was a feature in Tic mod that had some niche use cases.

## Prefab Spawning
 Once you import your prefab, you can spawn it ingame using:

**/spawn [ASSETBUNDLE NAME] [PREFAB NAME] [TAG] [LOCATION] [ROTATION] [SCALE]**

An example of this would be /spawn Trees Tree1 Tree 0,0,0 0,0,0 1,1,1, Which would spawn a uniformly scale 1, unrotated Tree1 prefab from the Trees asset bundle at position 0 0 0 with the tag "Tree".

## Prefab Destroying
Spawned prefabs can also be destroyed by targeting their specific tags. To do this use:

**/kill [TAG]**

Using /kill Tree would kill all spawned object with the Tree tag.


