## Start scene 
### Demo 
_Part of the exercise demonstration_
[![Default Alt](https://img.youtube.com/vi/th2qKnel28o/maxresdefault.jpg)](https://youtu.be/th2qKnel28o)  
https://youtu.be/th2qKnel28o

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

### Near clip
_Want to see object at near distance ?_
1. Go on the object MixedRealityCameraParent > MixedRealityCamera
2. Find the script MixedReality Camera Manager
3. Change "Near Clip" from 0.85 to 0.10
*Warning:* Hololens is not design for near distance.

### Add World Canvas 
_With MRTL the Canvas are directly usable :)_
1. Add Canvas in the scene
2. Change the Canvas to "World"
3. Add Slider in the Canvas
4. Add Button in the Canvas
5. Add a IFocusable on the Button to change slider value when focus   
*Learn more:* [Unity UI](https://unity3d.com/learn/tutorials/s/user-interface-ui)

``` cs
public class LevelManagerBasedOnFocus : MonoBehaviour, IFocusable
{
    public Slider m_levelSlider;
    public int levelToAdd=5;
    public bool m_isFocused;
    public void OnFocusEnter()
    {
        m_isFocused = true;
    }
    public void OnFocusExit()
    {
        m_isFocused = false;
    }
    void Start()
    {
        InvokeRepeating("CheckToAddLevel", 0, 1);
    }
    void CheckToAddLevel()
    {
        if (m_isFocused)
        {
            AddLevel(levelToAdd);

        }

    }
    public  void AddLevel(int levelToAdd)
    {
        m_levelSlider.value += levelToAdd;
    }
}
```  


### On Long Focus
_Keep it simple use the gaze only_
```  cs
using UnityEngine;
using UnityEngine.Events;

public class ActionOnLongFocus : MonoBehaviour, IFocusable
{
    public UnityEvent  m_toDoWhenFocused;
    public float m_triggerTime=2f;
    [Header("Debug")]
    public bool  m_isFocused;
    public float m_currentFocusedTime;
    public bool  m_hasBeenTriggered;

    public void OnFocusEnter() { m_isFocused = true;   }
    public void OnFocusExit(){ m_isFocused = false;   }

    void Update()
    {
        if (m_isFocused)
        {
            m_currentFocusedTime += Time.deltaTime;
            if (!m_hasBeenTriggered && m_currentFocusedTime > m_triggerTime)
            {
                m_hasBeenTriggered = true;
                m_toDoWhenFocused.Invoke();
            }
        }
        else {
            m_currentFocusedTime=0f;
            m_hasBeenTriggered=false;
        }
    }
}
```  
