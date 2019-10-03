We will now run the code directly to an iPhone, and connect to a physical PM5 Concept2 Erg.

This tutorial starts off from [Visualizing ErgData on the screen](Visualizing-ErgData-on-the-screen) tutorial, you can also download the starting project file from [here](Visualizing-ErgData-on-the-screen). After opening the Unity project, open the Scene you have been working on from the previous tutorials, or open Sample Scene.

## Compiling project to XCode

Now we will configure the build settings for iOS, we do this by clicking file on the top menu and selecting **Build Settings**. The build settings should appear, select **Add Open Scenes**, select your current Scene, and click in iOS, and click on the **Switch Platform** button. You might need to install the iOS module if you haven't done so.

![1SwitchPlatformIphone](https://user-images.githubusercontent.com/288289/66131056-5f78b480-e5b8-11e9-8692-72bdb0853152.png)

After switching to iOS build, close the **Build Settings** window, and select the **Game** window. Now we will change the aspect ratio to an iPhone SE in portrait mode. We do this by clicking on **Free aspect** (or the previous configuration that you selected) and selecting iPhone5/5S/SE Portrait (640x1136) from the dropdown menu. Configuring the build settings to iOS automatically adds the aspect ratios of the most recent iPhones and iPads, this is useful for checking that your app will visualize correctly on different iOS devices.

![2 AspectRatio](https://user-images.githubusercontent.com/288289/66131057-5f78b480-e5b8-11e9-88b4-d76d21475d03.png)
 
Now we will run the code on Unity, just to check that everything is still working. We should get the following output:

![3 checking work](https://user-images.githubusercontent.com/288289/66131058-5f78b480-e5b8-11e9-8111-47c4fee4d642.png)

Now reopen the **Build Settings** window again by clicking file on the top menu and selecting **Build Settings**. Click on **Build**, a window will appear asking where to save the build file, create a Build folder in the project directory, select it and click ok.
A progress bar will show up, and will take one min to create the Xcode Project.

![4 build ios](https://user-images.githubusercontent.com/288289/66131060-5f78b480-e5b8-11e9-9b46-bbf5e9abecef.png)

inside the build folder, you should have something similar to:

![5 build complete](https://user-images.githubusercontent.com/288289/66131061-5f78b480-e5b8-11e9-9392-43f56d6d5890.png)

Double click the **Unity iPhone project** to open it with Xcode, if Xcode is not install, please install it first.

## Configuring XCode and running on iPhone

Now we will configure Xcode to run the app on an iPhone. On Xcode, we select, from the left menu, we select **Unity iPhone**, then we select **Automatic manage signing**.

![6 auto sign in](https://user-images.githubusercontent.com/288289/66131062-60114b00-e5b8-11e9-8027-108c40f31ad3.png)

on the popup that appears, click **Enable Automatic**.

![7 autosign acept](https://user-images.githubusercontent.com/288289/66131064-60114b00-e5b8-11e9-9cdf-472b81be8b15.png)

Then click on **Provisioning Profile**, select **Add an Account...**.

![8 change team](https://user-images.githubusercontent.com/288289/66131065-60114b00-e5b8-11e9-88bb-941fc2e32073.png)

From the new windows that popups, sign in with your Apple ID:


![9 appleID](https://user-images.githubusercontent.com/288289/66131066-60114b00-e5b8-11e9-8ed6-248cd1f62513.png)
Close the window to go back to Xcode, go all the way to the bottom, and in the **Linked Frameworks and Libraries** click the plus sign to add a new library:

![10 add ble](https://user-images.githubusercontent.com/288289/66131067-60114b00-e5b8-11e9-971f-dd69f8b3f180.png)

From the popup window, type blu, and select **CoreBluetooth.framework**, and click add.

![11 BLE](https://user-images.githubusercontent.com/288289/66131069-60a9e180-e5b8-11e9-9527-8e532a469d40.png)

Now it's time to compile and run it on your iPhone, connect your iPhone via bluetooth to the computer.
Click on **Generic iOS Device**, and select the name of your the iPhone:

![12 iPhone Rod](https://user-images.githubusercontent.com/288289/66131070-60a9e180-e5b8-11e9-94cd-11fa337d9815.png)

Click on the play button, and it should compile and run on the phone:

![13 build iPhone Rod](https://user-images.githubusercontent.com/288289/66131071-60a9e180-e5b8-11e9-9ce8-695c38788cad.png)

On the phone it should show the UI:

Imageb1 Phone UI

## Connecting to PM5

Now we will do something more fun, which is to connect via Bluetooth Low Energy (**BLE**) to the PM5 to extract the real telemetry data information.
We need to first disable the event generation from our **Tutorial1GenerateEvents**, so it doesn't conflict with the events generated from reading the real **BLE** data from the erg.
Go back to Unity Editor, and from the **hierarchy tree**, select **Tutorial1GenerateEvents**, from the inspector set it as inactive, by unchecking the box next to the name. 

![13 5 disable generator](https://user-images.githubusercontent.com/288289/66131072-60a9e180-e5b8-11e9-8848-e7e091300566.png)

Now go into the **InteroAPI** folder, then **BLE**, and **Prefab**. Drag **BLEReciever** to the bottom of the **hierarchy tree**. Select **BLEReciever** prefab and set the **Erg Simulator (Script)** to off.

![14 BLEPrefab](https://user-images.githubusercontent.com/288289/66131073-60a9e180-e5b8-11e9-8042-b5dcecceb448.png)

Now do the same process we did to build on [Compiling project to XCode](#Compiling_project_to_XCode), and you are all set, when the app starts running, it should display everything in zeros, because its not connected to the PM5:

![15 running iphone](https://user-images.githubusercontent.com/288289/66134901-b2ee0100-e5be-11e9-839f-3d48926f2ec0.JPG)

To connect, make sure your Bluetooth is on:

![15 5 BLE On](https://user-images.githubusercontent.com/288289/66134903-b2ee0100-e5be-11e9-9195-28b56659a077.JPG)

and while the app os running, turn on the PM5 monitor, go to

![16 PM5 on](https://user-images.githubusercontent.com/288289/66134904-b2ee0100-e5be-11e9-9616-805bf9f058f6.JPG)

It should display connection successful

![16 5 PM5 success](https://user-images.githubusercontent.com/288289/66134905-b2ee0100-e5be-11e9-9438-08f53146e9bb.JPG)

And now start rowing to see how the screen gets updated with your progress!

![17 update phone](https://user-images.githubusercontent.com/288289/66134907-b2ee0100-e5be-11e9-9407-1d5a926c14a1.JPG)

Amazing! you are now connected the the PM5, and now you can start doing some fun stuff!!