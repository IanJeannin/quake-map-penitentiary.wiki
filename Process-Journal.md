# Process Journal
## 4/20/2020 An Introduction to the Map Concept
Going into the design process, I want to clarify my thoughts and decisions for this map. 

This map can be split into 4 main areas: the beginning, the central hold, zombie-land, and and main holding cells. 
### The Beginning:
This area is the entrance to the penitentiary, and serves as the introductory area. It is mostly filled with Grunts and Rottweilers. 
### The Central Hold:
This map is the primary focal point of the map. The player will return here multiple times, with more enemies spawning in each time. It contains three large cell doors, locked behind three metal bolts. Each time the player presses one of the key buttons, a bolt will slide out of place, setting the stage for the final boss fight once every bolts has been triggered. 
### Zombie-Land: 
This area of the map (containing a courtyard and dining hall) is filled with Zombies, Grunts, and Knights. The player only receives the Grenade Launcher at the end of the level, meaning they will have to focus on avoiding the zombies until they are prepared to finish them off. 
### The Main Holding Cells:
This area is octagonal in shape, with main short hallways and side rooms. The key button is in the northern end. In the center of this area is a large octagonal room, the floor of which is made of octagonal pillars that will rise up, releasing monsters trapped inside. As the player kills monsters, more will continue to spawn in, and the terrain will grow more difficult to navigate. 

## 4/20/2020 Top-Down Map
<img src="https://user-images.githubusercontent.com/36770934/79791148-d4c09280-831a-11ea-9b86-297fe1d62c74.png" width="800">

## 4/30/2020 Update to Map Layout
While I'm really excited about the Main Holding Cells room (O on the map), and the waves of enemies the player will face, I found than when greyboxing the map, the areas around were extremely bland. Additionally, due to allowing the player to either go to the key first or to the Main Holding Cells first, I found it much harder to plan the encounters on the route. So, here's a quick update of the map layout, featuring newly shaped rooms and a singular path (with some side rooms). 

<img src="https://user-images.githubusercontent.com/36770934/80739231-181dbc80-8ae4-11ea-8e32-1633bc612c1c.png" width="400">

## 4/30/2020 Greybox with Triggers
For this update, I've completed the majority of the greyboxing of Penitentiary, though there are some bugs to work out involving doors and triggers. Right here is a link, that will take you to a walkthrough of the level as it currently is!
https://youtu.be/f5b2mWgzhz4

## 5/7/2020 Greybox Update
First, a quick glance at the in-engine top-down map!

<img src="https://user-images.githubusercontent.com/36770934/81325134-ef5a7180-9065-11ea-8b55-1d9fc0ff3dbb.png" width="400">

Next, let's talk about the most difficult to design room in this map. You can probably tell from the map above, or if you've read through the previous updates, the Main Holding Cells is a room where the floor is made up of octagonal pillars, with monsters inside. When the player presses a button, the pillars will start to rise up, adding more and more enemies into the room. This gave me quite a few issues, and I restarted the room 3 times. (Then I discovered the "Don't Link" property of doors, which solved every issue I had in just two minutes. 

One design challenge of the room was making a ramping difficulty, while still limiting enemies. I didn't want to use Grunts, Enforcers, or Dogs, because they are meant to be the guards of the prison, and so it wouldn't make sense for them to be in a cell. I originally planned to use Zombies as the cannon fodder, but then I ran into an issue with the split paths. If the player takes the right path leading to this room first, they wouldn't have the grenade launcher yet, leading this room unable to be completed. Instead, I killed two birds with one stone, solving another issue with a lack of ammo and health by replacing a number of the planned enemies with consumables, and upgrading the others into Death Knights. 

This had an added bonus. Due to the Death Knights ranged attack have such a large area of effect, it has a tendency to cause infighting. With so many monsters attacking at one time, it lightens the burden of the player, and really makes them feel like they're in a jailbreak!

## 5/7/2020 Greybox Walkthrough 
A quick update linking a video walkthrough of the greybox of Penitentiary, now with enemies!
https://youtu.be/WXZRC7FZtK8

## 5/14/2020 Release Walkthrough!
Penitentiary has now been released! You can check it out in the "Releases" tab, or watch a video walkthrough of the map here: https://youtu.be/VaSv4WJm2VI