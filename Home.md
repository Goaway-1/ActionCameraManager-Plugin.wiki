<img src="https://raw.githubusercontent.com/Goaway-1/ActionCameraManager-Plugin/master/Image/Cover.png" height="350" title="Cover">

※ This plugin is being built on Unreal Engine 5.0 ~ 5.1

### About
__"Action Camera Manager Plugin"__ is a camera plugin that can be used for various fighting games. There are a total of three modes: __"3D mode"__ used in the same format as the Naruto Ultimate Storm, __"2D mode"__ used in the same format as the Tekken, and __"2D_Fix"__ mode used in the same format as the (old) Tekken. [The video](https://youtu.be/iWDMIVvR27I) will help you understand!

Since I am a student preparing to get a job, it is difficult to update frequently, but if you give me a lot of feedback, I will try to apply it as much as possible. Thank you :)

### Features
- Various camera types are available
- Replicated
- Plugin
- Increased scalability

# How to set

## __1. Activate the plugin__
 <img src="https://raw.githubusercontent.com/Goaway-1/ActionCameraManager-Plugin/master/Image/AblePlugin.png" height="220" title="AblePlugin">
 
 - Activate ActionCameraManager in Edit/Plugin and proceed with reboot.

## __2. Create CameraManager__
 <img src="https://raw.githubusercontent.com/Goaway-1/ActionCameraManager-Plugin/master/Image/CreateCameraManager.png" height="450" title="CreateCameraManager">

 - Create the ACMMainCamera class as a Blueprint, and select the option in Details/Setting. Here, you can adjust the height/type/distance of the camera, and each description is as follows.

 |Value|Content|
 |:--:|--|
 |Camera Type|Set the camera operation method (ex : 3D,2D,2D_Fix)|
 |Height|Set the camera height.|
 |Spring Arm Distance|Set the minimum and maximum length of Spring Arm.|
 |Spring Arm Rotation|Set the minimum and maximum rotation rate of the spring arm.|

 - There are three modes you can choose from here. "3D" mode used in the same format as the Naruto Ultimate Storm, "2D" mode used in the same format as the Tekken, and "2D_Fix" mode used in the same format as the (old) Tekken. 
 - Place the blueprint you created in the world.

## __3. Character settings__
 <img src="https://raw.githubusercontent.com/Goaway-1/ActionCameraManager-Plugin/master/Image/SetPlayerCameraManager.png" height="150" title="SetPlayerCameraManager">
 
 - Just add the ACMComponent(ActorComponent) to your existing character!

## __4. Run screen__
 <img src="https://raw.githubusercontent.com/Goaway-1/ActionCameraManager-Plugin/master/Image/Working.gif" height="400" title="Working">

 __Condition__ : 
  - Multiplayer Option/Number of Players : 2
  - Net Mode : Play as Liten Server, Dedicated Server (Standalone is possable too)

# Switching Camera
 <img src="https://raw.githubusercontent.com/Goaway-1/ActionCameraManager-Plugin/master/Image/SwitchFunction.png" height="300" title="SwitchFunction">

The plug-in now provides the ability to switch cameras. (ACMCamera and Camera attached to the character) You can call and use 'Switch View Target', a function provided by ACMComponent. 'Blend Time' allows you to specify the transition time.

## __Run screen__
 <img src="https://raw.githubusercontent.com/Goaway-1/ActionCameraManager-Plugin/master/Image/SwitchAction.gif" height="450" title="SwitchAction">

Successfully switched cameras!! :)