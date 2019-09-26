We will now visualize the data received by the *ErgData event*. We will create a 2d canvas, and display the variables inside the ergData object and then show them on the text UI element. Furthermore, we will set the screen size to be the one of an iPhone SE.

This tutorial starts off from [Generating Erg Mock Events](Generating-Erg-Mock-Events) tutorial, you can also download the starting project file from [here](mock_events).

## 2D Canvas

We start by creating a 2d canvas and text UI. We do this by right clicking on the hierarchy tree from the Unity editor window, and selecting UI and Text.

Image 1 create text

We select the text and in the inspector window, we set the name to TimeStatic.
Then we select Game on the top bar (next to Scene), and add another aspect ratio for an iPhone Screen. We do this by clicking the dropdown menu with the label "free aspect" and then clicking the plus sign. In the popup window, set:
* label: iPhoneSEPortrait 
* type: Fixed resolution
* Width: 640 
* Height: 1136  

Image 2 Add aspect ratio iphone

This will make the app screen the size of the iPhone SE in portrait mode, this will help us position the labels and text for our UI that displays the erg events. 

We now go back to the hierarchy tree and select the text we added before.
In the inspector window.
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
Image 3 TextStatic inspector

We copy and paste TimeStatic from the hierarchy tree. We rename the new UI Element TimeText, and set in the inspector window: 
Under **Rect Transform** we set:
* Pos X: 50
* Pos Y: 300
* Pos Width: 360
* Pos Height: 800
Under **Text (Script)** we set:
* Text: _120_
* Font: _Arial_
* Font Size: _40_

Now we will add a white panel as a background for our text to make it easier to read.
We right click Canvas under the hierarchy tree, then select UI, and Panel.
In the hierarchy tree we drag the Panel so its above TimeStatic and TimeText, but still nested bellow the Canvas:

Image 4 Panel with Text

We will now copy and paste TimeStatic and TimeText, and rename the new components as DistanceStatic and DistanceText. Select both components, and under inspector set the **Pos Y** to 250.

Select DistanceStatic, and under inspector **Text (Script)**, and **Text** set it to: _distance:_
Select DistanceText, and under inspector **Text (Script)**, and **Text** set it to: _300 m_
 
Image 5 Disntace component

Now repeate the same steps for Pace, Power, SPM, and Calories, so your hierarchy tree looks like:

Image 6 all componnets

## Canvas Controller script

We will now create a canvas controller script that listens to the erg events. 
Select Canvas from the **Hierarchy tree**, then click on **Add Component** on the inspector window. Type **ErgCanvasController**, Click on **New Script**, and **Create and Add**.
Open the script by double clicking on the added **ErgCanvasController** script.

Now we will do something similar to what we did on the [Listening to Events](Playing-With-Events#listening-to-events) tutorial.

We will add the Intero.Event library:

```c#
using Intero.Events;
```
Also, remember to remove:

```c#
using System.Collections;
using System.Collections.Generic;
```

Now implement the [IListenerErg](IListenerErg) interface, by adding:
```c#
public class ErgCanvasController : MonoBehaviour, IListenerErg
```

left-click on IListenerErg and selecting Quick Fix from the menu.
Then select Implement interface explicitly.
This will add two new methods, **IListenerErg.OnErgDataEvent** and **IListenerErg.OnStrokeDataEvent**

Inside the **IListenerErg.OnErgDataEvent**, we will remove:

```c#
throw new System.NotImplementedException();
``` 
Add a **Debug.Log** to printout the payload to the terminal:

```c#
UnityEngine.Debug.Log("got ergData " + ergDataEvent.ergData);
```



