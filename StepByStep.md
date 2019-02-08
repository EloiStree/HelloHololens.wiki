# Step by Step

Strong welcome to you that want to learn the secret magic behind the Hololens. Or just experiment it on a short time. 

This step by step is dedicated to introduce the device to developer that have basic of C# and no knowledge of Unity. 
If you are in this case expect to take 1-3 days to make this workshop. 

If you from the web and Unity don't have secret for you.
This workshop should take less that 4 hours.

If you fall on this page randomly. I invite you to take knoweldge of what is this workshop, here : [home](home) 

## The Golden Dickbutt
[![Dickbutt Origin](https://www.dictionary.com/e/wp-content/uploads/2018/07/dickbutt2.jpg)](https://www.dictionary.com/e/memes/dick-butt/)   
_But was is a dickbutt ?_

# DAY 1
_Let's start already !_
## Installation
 - Update your Window 10 to the lastest version
 - Download Unity Hub ([Here](https://unity3d.com/fr/get-unity/download))
 - Install Unity Hub
   - Install Unity 2018.3.4f1
    - [x] Documentation
	- [x] UWP Build Support
	- [x] Windows Build Support (IL2CCP)
	- [x] UWP Build Suppor (.Net)	
- Install [Visual Studio Community 2017](https://visualstudio.microsoft.com/fr/downloads/) (if not installed by Unity)
- Install [Window SDK 10](https://developer.microsoft.com/en-US/windows/downloads/windows-10-sdk)
- Install [Visual Studio SKD 4.6](https://dotnet.microsoft.com/download/visual-studio-sdks?utm_source=getdotnetsdk&utm_medium=referral)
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
    - Can download [here](https://developer.microsoft.com/en-US/windows/downloads/windows-10-sdk) ??Check?? 
  - USB Device
  - Debug 
- Set Player Setting
  - Company name: Eloi Experiments
  - Name: Just lasers Game
  - Other setting
    - Script Run : 4.x
    - Script Backend: .IL2CPP
    - Script API: .Net 4x
### Wait the download and install(3H)
_I have spend hours explaining VR to people. I learned something of it: Let's them try before explaining ! Else you are losing your time. It is the same for the Hololens_
#### What is classic AR ?
_Display information in 3D world using external traggers_    
**Test it! At least watch it:**

#### What is ArKit ARCore AR ?
_Display information in 3D world using external traggers_    
**Test it! At least watch it:**

#### What is classic VR ?
_Immerse a user in an other world_   
**Test it! At least watch it:**
#### What is classic Fake MR ?
_Using the world to track use in space_  
**Test it! At least watch it:**

#### What is classic Hololens MR ? 
_Scan the world to interact with it_    
**Test it! At least watch it:**


#### What the communtiy have already try ?
- [Reddit 2018 (Top)](https://github.com/EloiStree/2018_11_18_HelloHololens/wiki/RedditCheck) - [All video Playlist](https://www.youtube.com/playlist?list=PLFAQMlaJo92LKM-_cJ_PdTVHcPX84_9Vd)
#### Let's tear it down
- https://www.youtube.com/watch?v=zuzK3amWFzg
- [Detail](https://docs.microsoft.com/en-us/windows/mixed-reality/hololens-hardware-details)
## Almost ready
- Go in the "MyFirstHologram" scene
- If you want some fun import the ["Golden Dickbutt"](#AddLater)
- Else add a cube or what ever ;)
- Go and select Build in File > Build
- Create the build in ProjectRoot/Build/MyFirstHologram/ 
- GO take a tea or a coffee.
- When it is compile open the visual studio project created
- Be sure that you target:
  - x86, Debug, USB Device

- On the Hololens unlock the developer mode
  - Bloom > Setting > Update & Security > For Developers > Set On

- ...On your computer unlock the developer mode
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
_Check that every body has the minium knowedlge of Unity_

### Overview
_Let's look around what is Unity_

### Your first script
_Scripts are not really programmation ;)_
- ... Update ? FPS ?
- ... Awake? Start ?
- ... Variable & Inspector ?
- ... Simplicity !
- ... Unity Event ?

### Mesh>Texture>Material>GameObject/Transfomr>Prefab
_

# DAY 2
_Time to code and learn the basic_
## Wifi / IP
1. Boom >Window > Parameter > Wifi > Connect( &  Password)
2. ... Go Wifi Info > Note the IP
3. ... Type the IP in your browser
4. ... Type the ID and Password Required
5. Explore the possibilities :)
d
- ... Pair your device to build without cable
- ... Show your team mate what you see
- ... Explore remote service of the Hololens


## Interaction
_Ok It is cool. But we want code !_
_Let's go we are going to make some interaction_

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
-------------------
35° Field of View
Cortana ? Record, Take photo ?






---------------------------
Hololens & Mixed Reality: The Golden Dickbutt! 

Hololens, Mixed Reality, Adventure, Lasers and ... a golden Dickbutt!

Working on: Hello Hololens & the Golden Dickbutt

- Magic Leap is creating a new boost and a new wave to surf on- Hololens 2 is starting to be whispered- Window Mixed Reality did significant steps for XR- The new Oculus Quest is environment tracked based too- US Army contracted Microsoft for 480$ millions on the HololensWe ask me to make a workshop on this device. I accepted.So let's look around and explore the possibilities and the future.