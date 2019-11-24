# ScriptHookRDR2NetAPI

* This page is specifically for developers to demonstrate how to get started working with the API.


### Getting Started

Before creating a new project, make sure you have the latest:
* [**Visual Studio**](https://visualstudio.microsoft.com/)
* [**.NET Framework v4.8**](https://dotnet.microsoft.com/download/dotnet-framework/net48) or later


### Create a new project

Open Visual Studio and select Create new project/solution.
* Select All Languages and Change to C# (You can use any .NET Language, this page is just demonstrating C#)

![](https://i.imgur.com/irDFxfn.png)

* Find "Class Library (.NET Framework)" **NOT** .NET Core OR .NET Standard, the API is built with the .NET framework!

![](https://i.imgur.com/aIda39j.png)

* Fill out Project info, location, and framework version.

![](https://i.imgur.com/5u8wNh8.png)

Now you should have an empty .cs source file

![](https://i.imgur.com/VPW3HsF.png)

### Setup the API
* Now that we have an empty class file, we need to make it read-able by the hook.
* First, add a reference to ScriptHookRDRNetApi.dll

![](https://i.imgur.com/wfr7pId.png)

Select Browse on the left, then press "Browse" on the bottom right, double click your ScriptHookRDRNetApi.dll

![](https://i.imgur.com/il9mDQS.png)

* We also need to reference "System.Windows.Forms"

![](https://i.imgur.com/o4qDQAU.png)

* Press OK, now go back to "Class1.cs" and add this to the top:

![](https://i.imgur.com/E9wUjhH.png)

* The project is now referenced, but we need to make the class inherit "Script" so the hook can read it.

![](https://i.imgur.com/WGSIfTF.png)

* We need a class method, this is where we will tell the hook what events point to what method.

![](https://i.imgur.com/9ZZQ3kH.png)

We have 2 main events to setup: Tick, and KeyDown

Start by typing "Tick +=", this will bring up an auto fill recommendation by Visual Studio, press TAB to insert.

![](https://i.imgur.com/6yCdZ6D.png)

This will implement a new method, but before moving on, lets do the same for "KeyDown"

Type "KeyDown +=" under "Tick += Class1_Tick" and TAB to insert the new method

We have one less thing to do for setup, we need to tell the hook how often we want to refresh the tick. This is done by assigning the variable "Interval"

Interval is measured in ms, for a constant tick, assign 1.

Now you should have a new setup script file, to check, make sure it looks something like this:

![](https://i.imgur.com/O8DQOdE.png)

### Calling Natives
* In order to call native functions, you need to make sure "using RDR2.Native;" is in your source.
* To call a native, use Function.Call(), if your native returns a value, use `Function.Call<return type>()`
* Named natives can be called using the Hash enum. i.e Hash.PLAYER_PED_ID
* In the case of a native without a name, we can call the native directly, and casting it to the Hash enum
`(Hash)0xAE99FB955581844A`
* Some things are implemented into the API, to make your code easier. You can find out what all is implemented using Intellisense.
* For an example, lets set our player to ragdoll in the KeyDown event.

We will be using WinForms KeyCodes.

For now, we can use Keys.J

![](https://i.imgur.com/8kTiR3t.png)

Now, everytime you press J in game, whatever is inside the {  } brackets will be executed 1 time.

Lets make the player ragdoll. For this we need to get the players ped.

You can do this with the API:

![](https://i.imgur.com/xBXg4WU.png)

And finally, we only have 1 native to call.

Using the [nativeDB](https://unknownmodder.github.io/rdr3-native-db/), I found the ragdoll native we need to call.

`SET_PED_TO_RAGDOLL(Ped ped, int time1, int time2, int ragdollType, BOOL p4, BOOL p5, BOOL p6)`

time1 represents how long to ragdoll the ped, and time2 represents how long until the ped can get up.

We will use 0 for ragdollType, and the last 3 params will be false.

![](https://i.imgur.com/ZRDUYjR.png)

This will cause the player to ragdoll for 1 second.

### Compiling
* Once your code is complete, you can compile it in Visual Studio by pressing CTRL + SHIFT + B or by pressing Build -> Build Solution

* This will export a .dll file to project/bin/Debug
* Place the .dll in root/scripts/ folder and start Red Dead Redemption 2.
