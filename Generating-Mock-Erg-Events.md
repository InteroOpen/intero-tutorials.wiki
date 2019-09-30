We will now generate mock erg events every second, which will help us test our app without having to connect to a real erg. This tutorial starts off from [Playing with events](https://github.com/savashito/intero-tutorials/wiki/Playing-With-Events).

## Updating Tutorial1EventGenerator

We will start by opening **Tutorial1EventGenerator.cs**. Then, from the **Start** function, we move
```c#
ErgDataEvent e = new ErgDataEvent(ergData);
InteroEventManager.GetEventManager().SendEvent(e);
```
to the **Update** function, resulting in the following code:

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
    }

    // Update is called once per frame
    void Update()
    {
		ErgDataEvent e = new ErgDataEvent(ergData);
		InteroEventManager.GetEventManager().SendEvent(e);
    }
}
```
We go back to the unity editor and hit the run button.
We will see that we now get many event calls from our event listener, displaying:
> got ergData [pace: 0,t: 0,d: 0,spm: 0, avgPower: 0, i: 0]

![1collapsed](https://user-images.githubusercontent.com/288289/65623385-4c992b00-df8d-11e9-8bcc-4d482a3c2fa9.png)
When we hit the collapse button, we should see each individual call:
![2uncollapsed](https://user-images.githubusercontent.com/288289/65623386-4c992b00-df8d-11e9-9893-d8d1d81f5d6d.png)
We will now add a variable to add distance and time. We do this by adding the following lines under the **Update** function.
```c#
ergData.distance = 1 + ergData.distance;
ergData.time = 1.0f/60.0f + ergData.time;
``` 

This generates the following output:
![3UpdtatingTimeDistance](https://user-images.githubusercontent.com/288289/65623387-4c992b00-df8d-11e9-82bd-eb51ec24aab8.png)
Every time the **Update** function is called, we increase the distance by one, and the time by 1/60. The reason we increase the time by 1/60 is because the default configuration of Unity is that the **Update** function is called 60 times per second: [Unity Update Documentation](https://docs.unity3d.com/ScriptReference/MonoBehaviour.Update.html). The behavior of the function being called 60 times per second is not guaranteed and can result in poor mock data behavior. Furthermore, this default configuration generates too many events, which is unrealistic and could lead to poor performance in an app.

## Improving Erg Mock Events
We will start by limiting the number of events generated every second. This can be achieved by adding a variable to track how many times the **Update** function has been called. We will now add the following field variable beneath the ```public class Tutorial1EventGenerator : MonoBehaviour```:
```c#
int updateCount = 0;
```
Every time the **Update** function is called, we want to add one value to the counter, **updateCount**. We do this by adding the following line to the **Update** function:
```c#
updateCount++;
```
Only when the counter exceeds a value, such as 10 for example, we want to generate a new erg event.
We do this by wrapping the call that generates the event (``` InteroEventManager.GetEventManager().SendEvent(e); ```) with a conditional that checks if the **Update** function has been called 10 times since the last call:

```c#
        if (updateCount > 10)
        {
            updateCount = 0;
            InteroEventManager.GetEventManager().SendEvent(e);
        }
```

Your **Update** function should look something similar to:
```c#
void Update()
{
    updateCount++;
    ergData.distance = 1 + ergData.distance;
    ergData.time = 1.0f/60.0f + ergData.time;
    ErgDataEvent e = new ErgDataEvent(ergData);
    if (updateCount > 10)
    {
        updateCount = 0;
        InteroEventManager.GetEventManager().SendEvent(e);
    }
}
```

Additionally, we can save some more processing resources by only updating the calculation of distance, speed, and the creation of the ErgDataEvent object when 10 **Update**'s happen. This can be done by moving 
```c# 
ergData.distance = 1 + ergData.distance;
ergData.time = 1.0f/60.0f + ergData.time;
ErgDataEvent e = new ErgDataEvent(ergData);
```
into the conditional statement, resulting in:

```c#
void Update()
{
    updateCount++;
    if (updateCount > 10)
    {
        ergData.distance = 1 + ergData.distance;
        ergData.time = 1.0f/60.0f + ergData.time;
        ErgDataEvent e = new ErgDataEvent(ergData);
        updateCount = 0;
        InteroEventManager.GetEventManager().SendEvent(e);
    }
}
```
Now we will work to produce more realistic data. **UnityEngine** provides a useful variable:
```c#
Time.timeSinceLevelLoad;
```
This variable holds the time progressed since the scene was loaded. We will use this variable in the **Update** function, and declare the following variable:
```c#
float time = Time.timeSinceLevelLoad;
```
Additionally, we calculate distance from the **pace** variable, rather than just adding a fixed distance every frame. **pace** is a variable that indicates the time it takes in seconds to travel 500m. This metric is used by Concept2 machines to indicate how fast you are going. For a machine such as the bikeerg, it’s 1,000m as opposed to 500m. We're going to make the **pace** variable available to be modified from the Unity editor. We do this by added a public field variable called **pace** just below the public class Tutorial1EventGenerator : MonoBehaviour
```c#
public float pace;
```
```c#
float distance = 500 * (time / pace); // Distance in meters
```
The resulting code is:
```c#
using Intero.Common;
using Intero.Events;
using UnityEngine;

public class Tutorial1EventGenerator : MonoBehaviour
{
    int updateCount = 0;
    public float pace;

    // Start is called before the first frame update
    ErgData ergData;
    void Start()
    {
        ergData = new ErgData();

    }

    // Update is called once per frame
    void Update()
    {
        float time = Time.timeSinceLevelLoad;
        float distance = 500 * (time / pace); // Distance in meters
        updateCount++;
        ergData.distance = 1 + ergData.distance;
        ergData.time = 1.0f / 60.0f + ergData.time;
        ErgDataEvent e = new ErgDataEvent(ergData);
        if (updateCount > 10)
        {
            updateCount = 0;
            InteroEventManager.GetEventManager().SendEvent(e);
        }
    }
}
```
The output of this code is:
![4ZeroPace](https://user-images.githubusercontent.com/288289/65623388-4c992b00-df8d-11e9-98ba-0ddb40664a25.png)
By default, the **pace** variable is zero, so this generates an error in the calculation of the distance. This can be fixed by setting the **pace** variable to any value; for example, if we want a **pace** of 2:00/500m, we should set the **pace** to be 120. We do this directly from the unity editor, by selecting **Tutorial1GenerateEvents** on the hierarchy tree. Then under inspector, we set the **pace** parameter from the **Tutorial1GenerateEvents** script to 120
![5SetPace](https://user-images.githubusercontent.com/288289/65623390-4d31c180-df8d-11e9-9c5a-7ea9900795f4.png)

**Congratulations! You've now completed Part 3!**

