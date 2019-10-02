We will now run the code directly to an iPhone, and connect to a physical PM5 Concept2 Erg.

This tutorial starts off from [Visualizing ErgData on the screen](Visualizing-ErgData-on-the-screen) tutorial, you can also download the starting project file from [here](Visualizing-ErgData-on-the-screen). After opening the Unity project, open the Scene you have been working on from the previous tutorials, or open Sample Scene.

## Compiling project to XCode

Now we will configure the build settings for iOS, we do this by clicking file on the top menu and selecting **Build Settings**. The build settings should appear, select **Add Open Scenes**, select your current Scene, and click in iOS, and click on the **Switch Platform** button. You might need to install the iOS module if you haven't done so.

image 1SwitchPlatformIphone

After switching to iOS build, close the **Build Settings** window, and select the **Game** window. Now we will change the aspect ratio to an iPhone SE in portrait mode. We do this by clicking on **Free aspect** (or the previous configuration that you selected) and selecting iPhone5/5S/SE Portrait (640x1136) from the dropdown menu. Configuring the build settings to iOS automatically adds the aspect ratios of the most recent iPhones and iPads, this is useful for checking that your app will visualize correctly on different iOS devices.

image2 Apectratio
 
Now we will run the code on Unity, just to check that everything is still working. We should get the following output:

image3 checking work

Now reopen the **Build Settings** window again by clicking file on the top menu and selecting **Build Settings**. Click on **Build**, a window will appear asking where to save the build file, create a Build folder in the project directory, select it and click ok.
A progress bar will show up, and will take one min to create the XCode Project.

image4 buikd

inside the build folder, you should have something similar to:

image5 build


## Configuring XCode and running on iPhone



## Connecting to PM5