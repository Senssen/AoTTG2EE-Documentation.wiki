
<img width="637" height="375" alt="image" src="https://github.com/user-attachments/assets/4a9ac05a-f893-467b-a1b1-cc07e843dfa9" />


Using Asset Bundles you are able to import custom scenes and prefabs easily into the game and have them accessible in the map editor and for using commands. To teach you this properly we have provided a small example repository you can use, or just grab the script from that you'll need. This short tutorial assumes some eptness with Unity and knowing the basics of asset bundle loading in AoTTG2. If not, you can find extra documentation here: https://aottg2.gitbook.io/custom-maps/custom-map-tutorial/custom-assets

## Repository
The script to generate asset bundles can be found in this repository in **Assets > Editor:**

https://github.com/Senssen/Aottg2EE-AssetBundles

You may also use this repository as an example for this short tutorial. The script works in any other repository though, whether you use your own or base game's. Keep in mind this game uses Unity 2023.1.22f1 and you should use this for whatever repository you use as well. You can add the provided repository to Unity Hub using Add Project from Disk after setting up your folder. Keep in mind that you should also put the script into **Assets > Editor** no matter what repository you're using.

<img width="445" height="335" alt="image" src="https://github.com/user-attachments/assets/c6f3e332-b2c4-4ea0-8d7b-454f1402873b" />

<img width="800" height="200" alt="image" src="https://github.com/user-attachments/assets/a9fbb3fe-dfdf-4657-a802-9b0221795724" />

## Scene Asset Bundles versus Prefab Asset Bundles
We'd like to make people aware that you cannot have asset bundles hold scenes and prefabs together. It is one or the other. This is a technical limitation. You are able to bundle multiple scenes and multiple prefabs together, but you can not mix them.

## Exporting Asset Bundles
We have provided an ExampleScene and ExamplePrefab in the Examples folder. If you set up your own scene and prefab, you're free to use those as well. Right-click the prefabs or scenes you wish to bundle together into an asset bundle and click Build Asset Bundle. This will generate files into a Bundles folder that you can find in Assets > Bundles. Only worry about the files that refer to the asset bundle you created, these files tend to be heavier.

<img width="637" height="375" alt="image" src="https://github.com/user-attachments/assets/9aa0793e-6153-43f6-b5a0-f527da3bbe81" />

<img width="1001" height="546" alt="image" src="https://github.com/user-attachments/assets/9611df21-f763-43a4-9934-6c23ab3cbb2a" />

## Importing Asset Bundles
Just like base game, you place the generated files into **Documents > AoTTG2EE > CustomAssets.** This will allow you to access them in the Map Editor in Options > Custom Assets. Just click add and write the asset bundle's name and click save. This will load your asset bundle into this map script. You can obviously make use of the URL as well, just make sure that you put in a direct download to the asset bundle. Once again, refer to the AoTTG2 documentation if you are unsure of how it works.

<img width="637" height="375" alt="image" src="https://github.com/user-attachments/assets/d9bb2138-8781-4b58-9a99-147e56c9ca40" />


And with this you're done. For scene loading and prefab spawning, refer to their own wiki pages.




