# Step by Step

Strong welcome to you that want to learn the secret magic behind the Hololens. Or just experiment it on a short time. 

This step by step is dedicated to introduce the device to developer that have the basic knoweldge of C# and no knowledge of Unity. 
If you are in this case expect to take 1-3 days to make this workshop. 

If you from the web and Unity don't have secret for you.
This workshop should take less that 4 hours.

If you fall on this page randomly. I invite you to take knoweldge of what is this workshop, here : [home](home) 


# DAY 1
_Let's start already !_
## Installation
 - Update your Window 10 to the lastest version
   - Do until you are sure to be updated to last version.
   - If you don't want to update. It can block in the workshop at some points. If you want to hack around finding why. Feel free to don't update.
 - Download Unity Hub ([Here](https://unity3d.com/fr/get-unity/download))
 - Install Unity Hub
   - Install Unity 2018.3.4f1
    - [x] Documentation
	- [x] UWP Build Support
	- [x] Windows Build Support (IL2CCP)
	- [x] UWP Build Suppor (.Net)	
- Install [Visual Studio Community 2017](https://visualstudio.microsoft.com/fr/downloads/) (if not installed by Unity)
- Install [Window SDK 10](https://developer.microsoft.com/en-US/windows/downloads/windows-10-sdk)
- Install [Visual Studio SDK 4.6](https://dotnet.microsoft.com/download/visual-studio-sdks?utm_source=getdotnetsdk&utm_medium=referral)
- Restart your computer
- Download Mixed Reality Tookit ([here](https://github.com/Microsoft/MixedRealityToolkit-Unity/releases))
   - HoloToolkit-Unity-2017.4.3.0.unitypackage
   - HoloToolkit-Unity-Examples-2017.4.3.0.unitypackage
 - Launch Unity Hub
   - Create Unity Account [here](https://id.unity.com/account/new)
   - New project(Name: "Just Lasers Game")
- Import [HoloToolkit-Unity-2017.4.3.0.unitypackage](https://github.com/Microsoft/MixedRealityToolkit-Unity/releases/download/2017.4.3.0/HoloToolkit-Unity-2017.4.3.0.unitypackage)
- Import [HoloToolkit-Unity-Examples-2017.4.3.0.unitypackage](https://github.com/Microsoft/MixedRealityToolkit-Unity/releases/download/2017.4.3.0/HoloToolkit-Unity-Examples-2017.4.3.0.unitypackage)
- Switch Platform to Univerasl Window Program
  - File > Build Setting > Select UWP > Switch Platform
- Create a new scene  (File> new scene  , Save "MyFirstHologram")
- Apply modification to scene:
  - Mixed Reality Toolkit > Configuration > Apply Scene Setting
- Apply Modification to project: 
  - Mixed Reality Toolkit > Configuration > Apply Project Setting
- Apply UWP Capacity to project: 
  - Mixed Reality Toolkit > Configuration > Apply UWP Capability
    - Use Microphone
    - Spatial Perception
- Set Build information 
  - Hololens, x86, D3D
  - Last installed SDK
  - Target version 10.0.17763.134
    - Latest release for HoloLens: Windows 10 October 2018 Update (10.0.17763.134) 
    - Can download [here](https://developer.microsoft.com/en-US/windows/downloads/windows-10-sdk)
  - USB Device
  - Debug 
- Set Player Setting
  - Company name: Eloi Experiments
  - Name: Just lasers Game
  - Other setting
    - Script Run : 4.x
    - Script Backend: .IL2CPP
    - Script API: .Net 4x
### Wait the download and install (3H)
_I have spend hours explaining VR to people. I learned something of it: Let's them try before explaining ! Else you are losing your time. It is the same for the Hololens_
#### What is classic AR ?
_Display information in 3D world using external traggers_    
**Test it! At least watch it:**   
(WIP)
#### What is ArKit ARCore AR ?
_Display information in 3D world using external traggers_    
**Test it! At least watch it:**   
(WIP)

#### What is classic VR ?
_Immerse a user in an other world_   
**Test it! At least watch it:**   
(WIP)

#### What is classic Fake MR ?
_Using the world to track use in space_  
**Test it! At least watch it:**   
(WIP)

#### What is classic Hololens MR ? 
_Scan the world we interact with_    
**Test it! At least watch it:**   
(WIP)

#### What is XR ?
_Community trolling about Window Mixed Reality ;)_  



#### What the communtiy have already try ?
- [Reddit 2018 (Top)](https://github.com/EloiStree/2018_11_18_HelloHololens/wiki/RedditCheck) - [All video Playlist](https://www.youtube.com/playlist?list=PLFAQMlaJo92LKM-_cJ_PdTVHcPX84_9Vd)
#### Let's tear it down
- [Video of what is inside](https://www.youtube.com/watch?v=zuzK3amWFzg)
- [Detail documentation](https://docs.microsoft.com/en-us/windows/mixed-reality/hololens-hardware-details)

#### Where to learn about Unity ?
- [Unity Learn](#) //when interne access
- [Eloi - Unity Starter Kit](http://unity.jams.center)
- ... Some links

## Almost ready
- Go in the "MyFirstHologram" scene
- For my part I imported the ["Replicator of SG-1"](https://sketchfab.com/3d-models/replicator-0935ea47f04b4dbdb2a8b367a42d8c00)
  - Model on ["SketchFab"](https://sketchfab.com/search?features=downloadable&q=star+wars&sort_by=-pertinence&type=models)
  - Model on ["Google Blocks"](https://poly.google.com/search/star%20wars)
  - What ever you want ;)
- Go and select Build in File > Build
- Create the build in ProjectRoot/Build/MyFirstHologram/ 
- Go take a tea or a coffee.
- When it is compile open the visual studio project created
- Be sure that you target:
  - x86, Debug, USB Device

- On the Hololens unlock the developer mode
  - Bloom > Setting > Update & Security > For Developers > Set On

- On your computer [unlock the developer mode](https://www.youtube.com/watch?v=-gnPULqe1MY)
- Pair the Hololens 
  - Bloom > Setting > Update & Security > For Developers > Pair
  - Launch Visual Studio Build your app for USB or Remote
  - Enter the Pair number in the appearing dialogue window
- Connect the Hololens with a USB Cable
- Make sure the Hololens is on
- Click on USB Device
- Visual ask if you want to rebuild: Accept
- Take a cookie and make a break.
- If he did not push it and it compiled, Click again to USB Device to push with the Hololens on your head
- Tad aha :) ! You first Dickbutt Hologram.

## Let's speak about Unity
_Check that every body has the minium knowledge of Unity_


### Overview
_Let's look around what is Unity_
- Object : Inspector
- Objects : Hierarchy
- Level : Scene
- Levels : Project
- Let's Play : Game
- Script : Inspector & Visual Studio 
- Debug : Console
- Setting : Top Menu
- Cheat code : Asset store
- Game : Build & Run
[... See more](FirstStepInUnity)

### Mesh>Texture>Material>GameObject/Transfom>Prefab
- What is a mesh ?
- What is a texture ?
- What is a material ?
- What is a shader ?
- What is a GameObject ?
- What is a Transform ?
- What is a MonoBehaviour ?
- Why we speak about "As easy as a drag & drop" in Unity ?
- What is a prefab ?
- What is a Unitypackage ?
[... See more](FirstAssetInUnity)


### Your first script
_Scripts are not really programmation ;)_
- What is a Drawcall ? FPS ?
- Update ?
- Awake? Start ?
- Scripts vs classic C# ?
- Variable & Inspector ?
- Simplicity !
- Unity Event ? Why not delegate ?
- Game Designer ?   
[... See more](FirstScriptInUnity)


# DAY 2
_Time to code and learn the basic_
WIP UDEMY: - https://github.com/EloiStree/HelloHololens/wiki/UdemyHololensNote
## Wifi / IP
1. Bloom > Window > Parameter > Wifi > Connect(& Password)
2. Go Wifi > Advance info > Note the IP
3. On the PC browser, type the IP
4. Submit the ID and the password required
5. Explore the possibilities :)

Main Wifi Service:
- Access to 3D
- Access to preview
- Access to device information
  - GPU
  - Heat
  - Process

## Interaction
_Ok It is cool. But we want code !_  
_Let's go we are going to make some interaction._  

## Download: Exercice scene
_Drag & Drop is your friend in Unity_



## Gaze
_Never look the dickbutt in the eyees!_
- ... Use gaze to detect if the user look the dickbutt in the eyes.
- ... Play a music if watching in the dickbutt direction
- ... Add Hololens **cursor** information
## Camera Viewport
_By the hight authority of the Dickbutt you are now blind !_
- ... Display a texture over the field of view of the camera 
- ... Introduce my tool to allow recording with a border to the field of view
## Audio Restart
_Now that you are blind forever... I suppose you want to restart the game ?_
- ... Add the audio listener to to restart the game when the user say "Exit", "Restart"...
### Hand Positions
_Can we touch our lord ?!_
- ... Make a sound warning sound and particules appear when the hand is near the Dickbutt
### Grab it
_As all good archeologist... Let's stole it :)_
- ... Play a music if the user focus the dickbutt
- ... Detect a *Air Tap* of the user to take dickbutt
- ... Dickbutt follow the user hand until it is not detected or clicked again.

### Spacial Audio
_Let's make the player stress_
- ...When the dickbutt is stolen. The building is shaking (dust particule system) & sound of the place falling appart.
/!\ Human are good and shit in audio ! Up back don't work. But it is not the hololens ... Add Example

### Text are super readable
_Gardian of the galaxy & Ghost in the shell like_
- ... Add useless information in the UI for cool impression
- ... Add Warning message displayer to speak with the player

# Day 3
_When you enter this rabbit hole, you never leave_
## Let's go deeper

### Floor: Adjust to the ground
_Let's play with the real world_
- ... Use player camera start height to adjsut the pillard to the ground
### Spatial: Hololens is about moving
_Let make him move! Mouaahah_
- ... When the Dickbutt is stolen add laser that burn the player if his head touch laser
- ... add spatial mapping collider to make the laser collide with read world
### Field of view: Shader and field of view
_Burn to death!_
- ... Print laser burn on the texture in front of the camera.
### Field of view: The outside world !
_The angels are back !_
- ... Make statue move when you don't look them. If there are at 0.5 cm of the player and the player look them. Trigger a jump scare audio and kill him.

### Victory
#### World Canvas UI interaction
_Oh yeah !_
- ... add Fade In/Out & level load
- ... add a UI display of the score
- ... add a button to restart the challenge
### Defeat
#### Spacial Anchor Point
_Body on the ground_ 
- ... Use player prefab to remember where the player was death
- ... Use World anchor point to display the death player for eternity ;)
- ... Add reset button to remove anchor (Audio)  

### Spatial understanding
_Humm... Hummm..._
The spatial understanding is cool subject.   
But as I am working on Hololens, Magic Leap, Oculus Go, WMR...   
I don't like to be purely linked to Microsoft code.      
You can find information here on  the subject:
- ...       

But if you like the subject, let's code a quick and dirty spatial understanding tool on ZED Mini & Window Mixed Reality and apply it to the mesh collider of Hololens.    
**(Big WIP Contact me if not implemented when you read this)**



## Bonus
### Battery
_The only death you can't survice !_
- ... Display the battery state in the game as deathline.
### XBOX & Controllers
_A game in game_
- ... If the user use a controller, a drone appear that he can controlle in the environment.

### Publish the your game Online ?
_The last 10% are the 90% of the work_
- ... Create account Window Developer
- ... Publish a classic UWP
- ... Publish a Hololens UWP


# 3000€ to 5000€ (o__o') !
_What if I said to you, there is an other way ? 

## Buy an Window Mixed Reality (200€-500€)
_Low cost but a good choice_

## Import Hololens Simulator for WMR
_Like the Hololens but not the Hololens_



# What now ?
_Explore, discover, create... Have fun !_

After this workshop, the world is to your door.   
So many subject to explore and to learn to use in your games.  
## Performance
The Hololens is low processor device.
It means that you should learn to optimise your game:  
- To make it run 60 FPS
- To spare the battery

Here are some link to learn that:   
- [ECS Unity](https://unity3d.com/fr/learn/tutorials/topics/scripting/introduction-ecs)
- ...

## Universal Window Application for MR
The Hololens can be use outside of game as an 

--------------------
# USB Key
 - Unity HUB Installer
 - Unity 2018.3.4f1 Installer
 - HoloToolkit-Unity-2017.4.3.0.unitypackage
 - HoloToolkit-Unity-Examples-2017.4.3.0.unitypackage
 - DickButt Unity Package 

