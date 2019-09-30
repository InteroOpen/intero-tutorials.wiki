We will now visualize the data received by the *ErgData event*. We will create a 2d canvas, display the variables inside the ergData object, and show them on text UI elements. Furthermore, we will set the screen size to be the size of an iPhone SE.

This tutorial starts off from [Generating Mock Erg Events](Generating-Mock-Erg-Events) tutorial. You can also download the starting project file from [here](mock_events).

## 2D Canvas

We start by creating a 2d canvas and text UI. We do this by right-clicking on the hierarchy tree from the Unity editor window and selecting UI and Text.

![1 CreateText](https://user-images.githubusercontent.com/288289/65821547-a6535c80-e1fc-11e9-9942-3aae181f6514.png)

We select the text, and in the inspector window, we set the name to TimeStatic.
Then we select Game on the top bar (next to Scene), and add another aspect ratio for an iPhone Screen. We do this by clicking the dropdown menu with the label "free aspect" and then clicking the plus sign. In the popup window, set:
* Label: iPhoneSEPortrait 
* Type: Fixed resolution
* Width: 640 
* Height: 1136  

![2 AspectRatio](https://user-images.githubusercontent.com/288289/65821548-ab181080-e1fc-11e9-8341-3dd2337872e0.png)

This will make the app screen the size of the iPhone SE in portrait mode, which will help us position the labels and text for our UI that displays the erg events. 

We will now go back to the hierarchy tree and select the text we added before. Head to the inspector window.

Under **Rect Transform** we set:
* Pos X: -80
* Pos Y: 300
* Pos Width: 360
* Pos Height: 800

Under **Text (Script)** we set:
* Text: time:
* Font: Arial
* Font Size: 40

Resulting in:

![3 TextStatic](https://user-images.githubusercontent.com/288289/65821549-ab181080-e1fc-11e9-8b61-7ba5cc57ec6d.png)

We copy and paste TimeStatic from the hierarchy tree. We rename the new UI Element TimeText, and head back to the inspector window: 

Under **Rect Transform** we set:
* Pos X: 50
* Pos Y: 300
* Pos Width: 360
* Pos Height: 80

Under **Text (Script)** we set:
* Text: _120_
* Font: _Arial_
* Font Size: _40_

Now we will add a white panel as a background for our text to make it easier to read.
We right-click on Canvas under the hierarchy tree, then select UI, and Panel.
In the hierarchy tree, we drag the Panel so that it is above TimeStatic and TimeText, but still nested bellow the Canvas:

![4 Panel ](https://user-images.githubusercontent.com/288289/65821550-abb0a700-e1fc-11e9-9552-566b34107ef3.png)

We will now copy and paste TimeStatic and TimeText and rename the new components as DistanceStatic and DistanceText. Select both components, and under inspector set the **Pos Y** to 250.

Select DistanceStatic, and under the inspector **Text (Script)**, and **Text**, set it to: _distance_

Select DistanceText, and under the inspector **Text (Script)**, and **Text**, set it to: _300 m_
 
![5 Distance](https://user-images.githubusercontent.com/288289/65821551-abb0a700-e1fc-11e9-8366-c87b77f7d8ae.png)

Now repeat the same steps for Pace, Power, SPM, and Calories, so your hierarchy tree looks like:

![6 all componnets](https://user-images.githubusercontent.com/288289/65821552-abb0a700-e1fc-11e9-9bb2-239c96e936b8.png)

## Canvas Controller script

We will now create a canvas controller script that listens to the erg events. 
Select Canvas from the **Hierarchy tree**, then click on **Add Component** on the inspector window. Type **ErgCanvasController**, Click on **New Script**, and **Create and Add**.
Open the script by double-clicking on the added **ErgCanvasController** script.

Now we will do something similar to what we did in the [Listening to Events](Playing-With-Events#listening-to-events) tutorial.

We will add the:
* Intero.Event library, to listen to erg events.
* Intero.Common library, to use the ErgData object.
* UnityEngine.UI library, to change properties on Text components.

We do this by adding the following code:
```c#
using Intero.Events;
using Intero.Common;
using UnityEngine.UI;
```
Also, remember to remove:

```c#
using System.Collections;
using System.Collections.Generic;
```
Add the following class field variables under ```public class ErgCanvasController : MonoBehaviour```:

```c#
public Text TimeText;
public Text DistanceText;
public Text PaceText;
public Text PowerText;
public Text SPMText;
public Text CaloriesText;
```
Now we will set all of the component's text to zero, as soon as the app starts. We do this by adding the following inside of the **Start** function:

```c#
TimeText.text = "0 s";
DistanceText.text = "0 m";
PaceText.text = "0:00 s";
PowerText.text = "0 w";
SPMText.text = "0";
CaloriesText.text = "0";
```

The Script should look something like this:

```c#
using UnityEngine;
using Intero.Events;
using Intero.Common;
using UnityEngine.UI;

public class ErgCanvasController : MonoBehaviour
{
    public Text TimeText;
    public Text DistanceText;
    public Text PaceText;
    public Text PowerText;
    public Text SPMText;
    public Text CaloriesText;

    // Start is called before the first frame update
    void Start()
    {
        TimeText.text = "0 s";
        DistanceText.text = "0 m";
        PaceText.text = "0:00 s";
        PowerText.text = "0 w";
        SPMText.text = "0";
        CaloriesText.text = "0";

    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
```
### Connecting Text components to ErgCanvasController Script.

Head back to the Unity Editor window, and select Canvas. In the inspector window, rename the component to **ErgCanvas**, scroll down to the **ErgCanvasController (Script)**, and drag **TextTime** from the hierarchy tree to the **TimeText** slot under the **ErgCanvasController (Script)**. 
It should look like this:
![7 canvas](https://user-images.githubusercontent.com/288289/65821553-abb0a700-e1fc-11e9-9752-7ad0bfc17d7f.png)

Do the same thing for all of the other text components, resulting in:

![Image8](https://user-images.githubusercontent.com/288289/65821554-abb0a700-e1fc-11e9-99c6-12af45bc5243.png)

Now click run to start the app. This should result in:

![Image9](https://user-images.githubusercontent.com/288289/65821555-ac493d80-e1fc-11e9-84db-168e845b10ff.png)


*** Updating UI with ErgData events *** 

We will update our UI with the ergData events

Now implement the [IListenerErg](IListenerErg) interface, by adding:
```c#
public class ErgCanvasController : MonoBehaviour, IListenerErg
```

Left-click on IListenerErg and select Quick Fix from the menu.
Then select Implement interface explicitly.
This will add two new methods, **IListenerErg.OnErgDataEvent** and **IListenerErg.OnStrokeDataEvent**

Inside the **IListenerErg.OnErgDataEvent**, we will remove:

```c#
throw new System.NotImplementedException();
``` 
Get the ergData object by adding:

```c#
ErgData ergData = ergDataEvent.ergData;
```
Now we will use the ergData object to set each individual text of the UI accordantly:

```c#
ErgData ergData = ergDataEvent.ergData;
TimeText.text = ergData.time + " s";
DistanceText.text = ergData.distance+" m";
PaceText.text = ergData.pace+" s";
PowerText.text = ergData.avgPower + " w";
SPMText.text = ergData.spm + "";
CaloriesText.text = ergData.calories+"";
```
Additionally, on the **Start** function, we have to add our object listener to the *Intero Event Manager*:
```c#
InteroEventManager.GetEventManager().AddListener(this);
```

Your resulting code should look something similar to this:
```c#
using UnityEngine;
using Intero.Events;
using Intero.Common;
using UnityEngine.UI;

public class ErgCanvasController : MonoBehaviour, IListenerErg
{
    public Text TimeText;
    public Text DistanceText;
    public Text PaceText;
    public Text PowerText;
    public Text SPMText;
    public Text CaloriesText;
    void IListenerErg.OnErgDataEvent(ErgDataEvent ergDataEvent)
    {
        ErgData ergData = ergDataEvent.ergData;
        TimeText.text = ergData.time + " s";
        DistanceText.text = ergData.distance+" m";
        PaceText.text = ergData.pace+" s";
        PowerText.text = ergData.avgPower + " w";
        SPMText.text = ergData.spm + "";
        CaloriesText.text = ergData.calories+"";
    }

    void IListenerErg.OnStrokeDataEvent(StrokeDataEvent strokeDataEvent)
    {
        throw new System.NotImplementedException();
    }

    // Start is called before the first frame update
    void Start()
    {
        TimeText.text = "0 s";
        DistanceText.text = "0 m";
        PaceText.text = "0:00 s";
        PowerText.text = "0 w";
        SPMText.text = "0";
        CaloriesText.text = "0";
        InteroEventManager.GetEventManager().AddListener(this);
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
```
When starting the app, the output should update the UI with the ergData events and display on the console. If the distance reads as "infinity," go to the InteroEventGenerator inspector window and set the pace to 120 or whatever pace you wish.

![image10](https://user-images.githubusercontent.com/288289/65821556-ac493d80-e1fc-11e9-963a-a3fe0a66ebf7.png)

Congratulations! You have now completed Part 4!

