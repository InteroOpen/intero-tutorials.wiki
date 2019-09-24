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

We will now play with the Intero´s event manager, how the [event manager](todo_event_manager) works is that when an event is generated and sent to the [event queue](todo_queue). All the objects listening to that event are notified, with the specific event object payload.

### Generating Events

For example, 


event queue

## Intero Event Manager



## Simple 2D UI