So, today I made preparations for my tilemap. This was pretty easy!  
In GameMaker you can simply create a Tileset and it is basially completely prepared for you. A tileset is basically a set of 16x16 pixel blocks where you can implement your objects/obstacles/artworks(:D).  
By using a 64x64 sprite (basically just the visual reference for the game, similar to a photo) I can make 16 "tiles" (64/16^2 ["/16" because I want 16x16 pixel blocks since I am a beginner at pixelart and it is easier to create). Afterwards a tileset can be created and use the sprite created.  
![tileset](https://github.com/CdFerneding/hampter/assets/118690594/b54ec753-688d-4934-820e-09503184d177)  
I will work on a better Tileset from now on.  
***  
The "obstacle" is just another instance layer with invisible wall objects (the wall objects from Chapter 1).  
![uncheck walls "visible"](https://github.com/CdFerneding/hampter/assets/118690594/3a970e84-a9be-4864-8e7e-e06b5957651f)  
Now the walls can be used just like before, but the are invisible in the Game.  
![walls used](https://github.com/CdFerneding/hampter/assets/118690594/8e2ab49b-aec1-4fe7-ab69-ae08c79de1f0)  
***
The camera was pretty easy as well, since it is basically build in in Game Maker already. We can set "Object following" to hampter and it works fine already. We only need to change the "Horizantal Border" and "Vertical Border" Setting. This setting states how many pixels our hampter needs to be to the viewport (/camera edge) for the camera to start following the player.  
![setup camera](https://github.com/CdFerneding/hampter/assets/118690594/62f44672-4eaa-4add-b9e7-753ffd38a307)  
Since I want hampter in the middle I set it to half the viewport size.  
  
GIF of my test level:  
![Chapter2GIF](https://github.com/CdFerneding/hampter/assets/118690594/a7270161-2641-4e8b-b16f-2a581587077c)  
  
Thats it <3  