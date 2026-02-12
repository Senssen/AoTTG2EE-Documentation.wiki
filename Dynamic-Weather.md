<img width="637" height="375" alt="afbeelding" src="https://github.com/user-attachments/assets/1c81f4d4-52fd-4c97-b9f2-a57b6a435eb4" />

The dynamic weather system while rather performance intensive, brings the game's visuals to the next level with its inclusion of volumetric clouds, atmospheric fog, moving celestial objects and a changing atmosphere. 

## How To Use
Very simple, in the weather tab upon creating a room there is now a bool called Dynamic Weather. Check this on for the dynamic weather to instantiate. Keep in mind that this weather will gather every directional light in the map editor and disable it for performance reasons.

## Setting Time
The time works on a cycle of 24 hours. One can simply set this time using the /time set [HOUR] [MINUTE] command. To set the time to morning for example, one would use /time set 7 30.

One can also pause time using /time pause and unpause using /time unpause. This will stop the daycycle in its tracks, allowing you to have a permanent day expedition or game host.

## Setting Weather
The dynamic weather has... weather! The clouds thicken and thin out based on the weather chosen using /weather set [WEATHER NAME].
For example, setting rainy weather would be: /weather set Momo Day Rainy

## Weather List
A list will print in game when inputting an invalid weather type. The list for settable weathers is:
* Momo Day Cloudy
* Momo Day Foggy
* Momo Day Rainy
* Momo Day Clear
* Momo Day


