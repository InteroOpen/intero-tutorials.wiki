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
A progress bar will show up, and will take one min to create the Xcode Project.

image4 buikd

inside the build folder, you should have something similar to:

image5 build

Double click the **Unity iPhone project** to open it with Xcode, if Xcode is not install, please install it first.

## Configuring XCode and running on iPhone

Now we will configure Xcode to run the app on an iPhone. On Xcode, we select, from the left menu, we select **Unity iPhone**, then we select **Automatic manage signing**.

image6 sing

on the popup that appears, click **Enable Automatic**.

image 7 automatic

Then click on **Provisioning Profile**, select **Add an Account...**.

image 8 select profile

From the new windows that popups, sign in with your Apple ID:

image 9

Close the window to go back to Xcode, go all the way to the bottom, and in the **Linked Frameworks and Libraries** click the plus sign to add a new library:

image 10 add ble

From the popup window, type blu, and select **CoreBluetooth.framework**, and click add.

image 11 BLE

Now it's time to compile and run it on your iPhone, connect your iPhone via bluetooth to the computer.
Click on **Generic iOS Device**, and select the name of your the iPhone:

Image 12 select iPhone,

Click on the play button, and it should compile and run on the phone:

Image 13 play button

On the phone it should show the UI 

## Connecting to PM5

Now we will do something more fun, which is to connect via Bluetooth Low Energy to the PM5 to extract the real telemetry data information.

Go back to Unity, go into the **InteroAPI** folder, then **BLE**, and **Prefab**. Drag **BLEReciever** to the bottom of the **hierarchy tree**. Select **BLEReciever** prefab and set the **Erg Simulator (Script)** to off.

Image 15 drag BLE Receiver 