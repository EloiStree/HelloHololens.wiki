## Start scene 
### Installation and scene
See [Step By Step](StepByStep)
### Add a 3D models
From:
- [Unity Asset store](https://assetstore.unity.com/search/?k=spaceship+price%3A0&order_by=relevance&q=spaceship&q=price%3A0&rows=42)
- [Sketch Fab](https://sketchfab.com/search?features=downloadable&q=spaceship+lowpoly&sort_by=-pertinence&type=models)
- [3D Poly / Block](https://poly.google.com/search/spaceship)


### Focus
_Make the spaceship turn around_
 
``` cs  
using HoloToolkit.Unity.InputModule;
class A: MonoBehabiour, IFocus{...}
 void OnFocusEnter();
 void OnFocusExit();  
```  
### Click
_Make the start menu load the game_
``` cs  
using HoloToolkit.Unity.InputModule;
class A: MonoBehabiour, IInputHandler
void IInputHandler.OnInputDown(InputEventData eventData)
void IInputHandler.OnInputUp(InputEventData eventData)
```  
### Bloom
Don't bloom ;). As it is a reserved action.

### Voice Recognition
_Create a restart action based on the word "Restart"_
PS: Add SpeechInputSource script to the scene
``` cs  
using HoloToolkit.Unity.InputModule;
class A: MonoBehabiour, ISpeechHandler { }
  public void OnSpeechKeywordRecognized(SpeechEventData eventData)
  {
     string text = eventData.RecognizedText;
  }
```  
Note: Recognition take 0.5-2 seconds to trigger

### Spacial audio
_Add spaceship engine sound to the spaceship model_
1. Project Setting > Audio > Spatializer Plugin - MS HRTF Spatializer
2. Add to AudioSource  a AudioEmitter

### Spacial Mapping
_Just for fun, add the spacial mapping to see the environment_
1. Add prefab Spacial Mapping in the scene
2. Add in the manifest "SpatialPerception"
