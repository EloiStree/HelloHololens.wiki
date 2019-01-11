## Udemy Hololens Course Note


### Design
- Gaze: Whe people are looking
- Cursor: White point not removable in center of the eyes
- Air Tap: 
  - Index up: focus
  - Index close: click/drag
- Bloom
- 3D spacial sound.
- Keyword recognize / Cortana
- Spatial Anchor
- Spatial Mapping



## Blocked
- [Pair / Deploy device](https://docs.microsoft.com/en-us/windows/mixed-reality/using-visual-studio#deploying-an-app-over-wi-fi-hololens)
  - https://youtu.be/ZhoPQguziNg
- [Connect to the Hololens by IP](https://youtu.be/7HFRaF1YWPg)

## To try
- Apparently we can ask Cortana tot take a photo

## Cool stuff
- you can pair device easily
  - Tap With Us
  - Keyboard
  - Mouse ?
  - Hololens Clicker
  - Xbox Window Controller (Bluetooth version)


------------
The girl use the Hololens since 3 years.
And she said: the main issue I encounter, but did not talk about:
- Time wearing the device
- Battery life time.


------------
## Note
- Impossible to use audio headset, due to the position of the hololens near the ear


--------------
#Coding
## Classic
### Focus
 
``` cs  
using HoloToolkit.Unity.InputModule;
class A: MonoBehabiour, IFocus{...}
 void OnFocusEnter();
 void OnFocusExit();  
```  
### Click

``` cs  
using HoloToolkit.Unity.InputModule;
class A: MonoBehabiour, IInputHandler
void IInputHandler.OnInputDown(InputEventData eventData)
void IInputHandler.OnInputUp(InputEventData eventData)
```  
### Voice Recognition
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
1. Project Setting > Audio > Spatializer Plugin - MS HRTF Spatializer
2. Add to AudioSource  a AudioEmitter

### Spacial Mapping
1. Add prefab Spacial Mapping in the scene
2. Add in the manifest "SpatialPerception"

## Good to know
### Hand Detected feedback
_Give a feed back on the cursor out of the game that it is over a object_
https://www.udemy.com/mixed-reality-with-microsoft-hololens/learn/v4/t/lecture/12976208?start=0





