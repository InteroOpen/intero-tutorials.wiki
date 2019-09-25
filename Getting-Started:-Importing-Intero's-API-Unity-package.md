### Prerequisites 

## Install Unity
This tutorial assumes you have some experience with Unity or Game development. If that's not the case, please download Unity, and read more at:
[Unity Official Website](https://unity.com/)

After having installed Unity,

## Import Unity Package
We will start by creating a project from scratch. Open Unity, select 2d, select a name, and create a new 2d project by clicking on "create." 

![New project](https://user-images.githubusercontent.com/288289/65459500-ac6cc600-de15-11e9-9dee-aacf9928b0bd.png)

After creating a new project, the Unity editor window should appear:
![Unity Editor window](https://user-images.githubusercontent.com/288289/65459938-8136a680-de16-11e9-8ff9-fb0daf70c206.png)
Now we will import the latest Unity Package for Intero's API, which can be downloaded from the github repo:

[InteroAPI.unitypackage](https://github.com/savashito/intero-tutorials/raw/master/Exports/InteroAPI.unitypackage)

Select from the top menu bar: Assets, Import Package, Custom Package. Then select InteroAPI.unitypackage, which you just downloaded from the link above.

![Import Custom Package](https://user-images.githubusercontent.com/288289/65464592-c90dfb80-de1f-11e9-8dab-15fec09df9c5.png)
Then, click All, make sure InteroAPI and Tutorials are checked, and click import.
![Import All](https://user-images.githubusercontent.com/288289/65466011-45eea480-de23-11e9-88b0-933473c61645.png)

After everything is imported, you should have a new folder next to Scenes, called InteroAPI

![API imported](https://user-images.githubusercontent.com/288289/65477155-0936a380-de4b-11e9-99ac-abcd1f88d200.png)

## Playing with events

We will now play with [Intero´s Event Manager](eventmanager) to become familiar with how the API modules communicate between each other.

To understand how events work, we will now create two new scripts: one that generates events and another one that listens to them.

* Scripts/Tutorial1EventGenerator.cs
* Scripts/Tutorial1EventListener.cs

We do this by right-clicking on the project window and selecting Create, Folder.  
Name the folder **Scripts**.

If you have trouble finding the project windows, I suggest going to the [Unity Documentation](https://docs.unity3d.com/Manual/LearningtheInterface.html) for a good understanding about the unity editor UI layout.

![new_folder](https://user-images.githubusercontent.com/288289/65549787-d5f42300-dee3-11e9-85a0-4b4b3a70f79b.png)

After the folder is created, we double click the folder, and create the new script, by right clicking and selecting Create, C# Script.  

We name the first script **Tutorial1EventGenerator.cs**

![new_script](https://user-images.githubusercontent.com/288289/65549793-d987aa00-dee3-11e9-9082-e625c49585d8.png)

We create the second script, by right clicking and selecting Create, C# Script.  
Name the second script **Tutorial1EventListener.cs**

Then, we double click the **Tutorial1EventGenerator.cs** script to start coding!

![open_script](https://user-images.githubusercontent.com/288289/65549797-db516d80-dee3-11e9-9478-d905a22a313b.png)

**Congrats!! you have imported Intero's API Unity package!!**. Now go to [Tutorial 1, Playing with events](https://github.com/savashito/intero-tutorials/wiki/Playing-With-Events) to have some more fun!



## Intero Event Manager

17253742 V000439887
The [event manager](todo_event_manager) works by updating all objects listening to particular event type, when an event is generated and sent to the event Manager.
The event listeners objects are stored in specific [event queue type](todo_queue) events. All the objects listening to that event are notified, with the specific event object payload.

## Simple 2D UI