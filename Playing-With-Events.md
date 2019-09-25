This tutorial assumes that you have created a new project and have already imported Intero's API Unity Package, which is explained in the [Getting Started Tutorial](https://github.com/savashito/intero-tutorials/wiki/Tutorial-1%3A-Getting-Started).

We will now play with [Intero´s Event Manager](Event-Manager) to become familiar with how the API modules communicate between each other.

To understand how events work, we will now create two new scripts: one that generates events and another one that listens to them.

* Scripts/Tutorial1EventGenerator.cs
* Scripts/Tutorial1EventListener.cs

We do this by right-clicking on the project window and selecting Create, Folder.  
Name the folder **Scripts**.

If you have trouble finding the project windows, I suggest going to the [Unity Documentation](https://docs.unity3d.com/Manual/LearningtheInterface.html) for a good understanding about the unity editor UI layout.

![new_folder](https://user-images.githubusercontent.com/288289/65549787-d5f42300-dee3-11e9-85a0-4b4b3a70f79b.png)

After the folder is created, we double click the folder and create the new script by right-clicking and selecting Create, C# Script.  

We name the first script **Tutorial1EventGenerator.cs**

![new_script](https://user-images.githubusercontent.com/288289/65549793-d987aa00-dee3-11e9-9082-e625c49585d8.png)

We create the second script by right-clicking and selecting Create, C# Script.  
Name the second script **Tutorial1EventListener.cs**

Then, we double click the **Tutorial1EventGenerator.cs** script to start coding!

![open_script](https://user-images.githubusercontent.com/288289/65549797-db516d80-dee3-11e9-9478-d905a22a313b.png)

### Generating Events

After opening **Tutorial1EventGenerator.cs**, the following window should appear with the generated code:

![vs_open](https://user-images.githubusercontent.com/288289/65549802-de4c5e00-dee3-11e9-904d-237d121d9528.png)

Make sure that the class name is the same as the file name, meaning that you should see:

```c#
public class Tutorial1EventGenerator : MonoBehaviour
```

We will remove System.Collections and System.Collections.Generic, which are libraries we will not use for this tutorial.

```c#
using System.Collections;
using System.Collections.Generic;
```

In this class we will generate an [ErgDataEvent](ergdataevent) on the Start method.
We will do this by adding the following libraries:
```c#
using Intero.Common;  
using Intero.Events;
```

We also create a new ErgData object inside our class:

```c#
ErgData ergData;
```

and initialize the ergData object in the Start method:
```c#
        ergData = new ErgData();
```
Then, we create an ErgDataEvent object and send the event to the Intero's [Event Manager Queue](eventmanagerqueue):
```c#
        ErgDataEvent e = new ErgDataEvent(ergData);
        InteroEventManager.GetEventManager().SendEvent(e);
```
The final code should look something like this:

```c#
using Intero.Common;
using Intero.Events;
using UnityEngine;

public class Tutorial1EventGenerator : MonoBehaviour
{
    // Start is called before the first frame update
    ErgData ergData;
    void Start()
    {
        ergData = new ErgData();
        ErgDataEvent e = new ErgDataEvent(ergData);
        InteroEventManager.GetEventManager().SendEvent(e);
    }

    // Update is called once per frame
    void Update()
    {

    }
}
```

### Generating Events

Now we will open **Tutorial1EventListener.cs**. We will add the Intero.Event library:

```c#
using Intero.Events;
```
Also, remember to remove:

```c#
using System.Collections;
using System.Collections.Generic;
```
Double check that the class name is the same as the file name, meaning that you should see:

```c#
public class Tutorial1EventListener : MonoBehaviour
```

Now it is time to implement the [IListenerErg](IListenerErg) interface, by adding:
```c#
public class Tutorial1EventListener : MonoBehaviour, IListenerErg
```

If we hover over IListenerErg, we will get the following error: 
```
'Tutorial1EventListener' does not implement interface member 'IListenerErg.OnErgDataEvent(ErgDataEvent)'
'Tutorial1EventListener' does not implement interface member 'IListenerErg.OnStrokeDataEvent(ErgDataEvent)'
```
![1Hover_IListenerErg](https://user-images.githubusercontent.com/288289/65564892-f5a33f80-df13-11e9-8b92-4119ee5cf92e.png)

This can be automatically fixed by left-clicking on IListenerErg and selecting Quick Fix from the menu.
![2Leftclick_IListener](https://user-images.githubusercontent.com/288289/65564686-46666880-df13-11e9-80f3-603ac4a3e145.png)

We will then click on the new menu that appears and select Implement interface explicitly,

![3click_implement explicit](https://user-images.githubusercontent.com/288289/65564938-166b9500-df14-11e9-8a7b-3d79b11400ea.png)

This will add two new methods, **IListenerErg.OnErgDataEvent** and **IListenerErg.OnStrokeDataEvent** and will generate the following code:

![4implentedExplicit](https://user-images.githubusercontent.com/288289/65564962-2b482880-df14-11e9-8b08-aca755dde77e.png)

Inside the **IListenerErg.OnErgDataEvent**, we will remove:

```c#
throw new System.NotImplementedException();
``` 
Add a **Debug.Log** to printout the payload to the terminal:

```c#
UnityEngine.Debug.Log("got ergData " + ergDataEvent.ergData);
```

We will rename the **Start** function from Unity to **Awake**. Awake is called before Start, if you are interested in learning more, visit [awake and start](https://learn.unity.com/tutorial/awake-and-start#) tutorial from Unity.

Inside the Awake function, we will add our **Tutorial1EventListener** to the **Intero Event Manager** event queue with following line:

```c#
InteroEventManager.GetEventManager().AddListener(this);
```

The final code for **Tutorial1EventListener** should look something like:

```c#
using Intero.Events;
using UnityEngine;

public class Tutorial1EventListener : MonoBehaviour, IListenerErg
{
    void IListenerErg.OnErgDataEvent(ErgDataEvent ergDataEvent)
    {
        UnityEngine.Debug.Log("got ergData " + ergDataEvent.ergData);
    }

    void IListenerErg.OnStrokeDataEvent(StrokeDataEvent strokeDataEvent)
    {
        throw new System.NotImplementedException();
    }

    // Start is called before the first frame update
    void Awake()
    {
        InteroEventManager.GetEventManager().AddListener(this);
    }

    // Update is called once per frame
    void Update()
    {
        
    }
}
```

Now let's go back to the Unity Editor window, left click on the hierarchy window, and create a new Empty Object.
![1 NewObject](https://user-images.githubusercontent.com/288289/65605161-43e52c80-df6e-11e9-8565-4623b4a999ad.png)
Select the object, open the inspector window, and rename it to **Tutorial1EventGenerator**.
![2 renameObject](https://user-images.githubusercontent.com/288289/65605207-5495a280-df6e-11e9-86d5-34b52ed49b85.png)
In the inspector window, add a new component and select **Tutorial1EventGenerator.cs**
![3select GenerateEv](https://user-images.githubusercontent.com/288289/65605204-53fd0c00-df6e-11e9-9ecd-9e55b7fed069.png)

Create a new Empty Object again from the hierarchy window and rename it to **Tutorial1EventListener**.
In the inspector window, add a new component and select **Tutorial1EventGenerator.cs**.

Unity Editor window should look like this:
![4 final](https://user-images.githubusercontent.com/288289/65605205-53fd0c00-df6e-11e9-80e9-b4e3a1850975.png)
Click play and go to the console window.
The following message should be outputted:
> got ergData [pace: 0,t: 0,d: 0,spm: 0, avgPower: 0, i: 0]

![5 Final run](https://user-images.githubusercontent.com/288289/65605206-5495a280-df6e-11e9-93d9-315645198112.png)
**Congratulations! You have completed your first tutorial!**