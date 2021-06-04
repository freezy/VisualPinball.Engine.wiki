Game logic for many Visual Pinball tables is done using VBScript. A table contains a main script that references other scripts that are included with a Visual Pinball installation. The scripts all work together and connect the playfield to a game controller such as Visual PinMAME.

Out of the box, Visual Pinball Engine can do a lot without any scripting at all! 

This guide will show how to port an existing VPX Terminator 2: Judgement Day table to Visual Pinball Engine.

## Setup 

For most of the setup, we can refer to this [page](https://github.com/freezy/VisualPinball.Engine/wiki/Development-Setup). 

Make sure you are using Unity 2020.3.11f or greater.

### If you __ARE NOT__ doing Visual Pinball PinMAME Development

Install the following packages:

- `VisualPinball.Engine` (0.0.1-preview.46 or greater)
- `VisualPinball.Engine.PinMAME` (0.0.1-preview.42 or greater)
- `VisualPinball.Unity.Hdrp` (0.0.1-preview.58 or greater)
 
### If you __ARE__ doing Visual Pinball PinMAME Development

Setup the VPE scoped registry:

![image](https://user-images.githubusercontent.com/1197137/120197437-ef885a80-c1ee-11eb-89d6-d15f6ad29f40.png)

Clone the repositories: 

```bash
git clone https://github.com/freezy/VisualPinball.Engine
git clone https://github.com/VisualPinball/VisualPinball.Unity.Hdrp
git clone https://github.com/VisualPinball/VisualPinball.Engine.PinMAME
```

Build the PinMAME Unity Plugins:

*The PinMAME libraries are large and change often, so they are not stored in the git repo. We only need to do this once.* 

```bash
cd VisualPinball.Engine.PinMAME
git checkout feature/audio
cd VisualPinball.Engine.PinMAME
dotnet build -c Release
```

Verify the plugins have been created by looking in the `Plugins/<RID>` folder:

![image](https://user-images.githubusercontent.com/1197137/120197435-ef885a80-c1ee-11eb-8f61-1ea67d0a11e0.png)

### Set up the table

You will need to find an existing VPX Terminator 2: Judgement Day table. *(Not sharing where to find one)*

Create a new `Basic Indoors (HDRP)` Scene and save it as `T2VPE`

![image](https://user-images.githubusercontent.com/1197137/120197430-eeefc400-c1ee-11eb-8fa1-265ecb68a643.png)

Select the `Main Camera`, and set `Post Anti-aliasing` to `SMAA`

![image](https://user-images.githubusercontent.com/1197137/120197433-ef885a80-c1ee-11eb-8ad8-d5fa1022e64a.png)

Select the `Plane`, and change the `Transform Y Position` to `-0.1`

![image](https://user-images.githubusercontent.com/1197137/120197464-f57e3b80-c1ee-11eb-961d-70f7f30b297e.png)

Import the  VPX Terminator 2: Judgement Day table:

![image](https://user-images.githubusercontent.com/1197137/120197460-f4e5a500-c1ee-11eb-833e-e6fb656b7415.png)

### Set up the ROM 

You will need to find an existing Terminator 2 `L8` ROM.  *(Not sharing where to find one)*

- If you are on Windows, make sure you have a working install of VPinMAME. Place the ROM in the VPinMAME's roms folder:

![image](https://user-images.githubusercontent.com/1197137/120197458-f44d0e80-c1ee-11eb-914f-37cbe48673eb.png)

- If you are on MacOS or Linux, make a `.pinmame/roms` folder in your home directory and place the ROM here:

![image](https://user-images.githubusercontent.com/1197137/120197457-f44d0e80-c1ee-11eb-96d4-7603edb446f5.png)

### Service Manual

The service manual is vital to find the connections between the table and PinMAME. Manuals are available at [IPDB](https://www.ipdb.org/machine.cgi?id=2524)

![image](https://user-images.githubusercontent.com/1197137/120198451-185d1f80-c1f0-11eb-9a6b-ea84b22036ad.jpg)

### Table Scripts

Reviewing the table script is vital to understanding how everything works.

- If you are on Windows and have Visual Pinball installed, you can view the script using the `View` -> `Script` menu command.

![image](https://user-images.githubusercontent.com/1197137/120197455-f3b47800-c1ee-11eb-8d0a-2e0c640a5e3d.png)
 
- If you are on MacOS or Linux, you can use the `vptscript` command line tool to extract the script. Once extracted, you can use `dos2unix` to remove the carriage returns `^M`:

```bash
brew install node libvips dos2unix
npm install --global vpx-js
vptscript "Terminator 2: Judgment Day (Williams 1991).vpx" --save
dos2unix "Terminator 2: Judgment Day (Williams 1991).vbs"
vim "Terminator 2: Judgment Day (Williams 1991).vbs" +"%s/\r/\r/g" +wq
```

Terminator 2: Judgement Day uses a few other scripts that are part of a Visual Pinball installation:

- [core.vbs](https://github.com/vpinball/vpinball/blob/master/scripts/core.vbs)  VPinMAME driver core
- [VPMKeys.vbs](https://github.com/vpinball/vpinball/blob/master/scripts/VPMKeys.vbs) Visual PinMAME Key Constants
- [WPC.vbs](https://github.com/vpinball/vpinball/blob/master/scripts/WPC.vbs) WPC Constants

## WIRE IT UP

Now that we have everything we need, we can finally get to work!

Whenever you import a table, it automatically adds a `Default Game Logic` Engine:

![image](https://user-images.githubusercontent.com/1197137/120559563-4056a980-c3cf-11eb-9148-5659e86146e6.png)

We need to remove this, by clicking `Remove Component` in the Table Inspector under `Default Game Logic`:

![image](https://user-images.githubusercontent.com/1197137/120559724-8875cc00-c3cf-11eb-88e1-36b4453d1bea.png)
 
Next Select `Add Component` to search for `PinMAME`

![image](https://user-images.githubusercontent.com/1197137/120560065-1e115b80-c3d0-11eb-9daf-e8714b9c4ff8.png)

In the `PinMAME` Inspector, select  `Terminator 2: Judgement Day` for `Game`, and select  `L-8` for ROM.

![image](https://user-images.githubusercontent.com/1197137/120560291-75afc700-c3d0-11eb-9845-9e3d6a29ac88.png)
 
The `PinMAME Game Logic Engine` can automatically populate the Switch, Coil, Wire, and Lamp managers per game. This feature is not complete, but it is a good start in getting a game configured.

Select `Populate Hardware` and then click `Yes` when prompted 

![image](https://user-images.githubusercontent.com/1197137/120560662-1bfbcc80-c3d1-11eb-8d61-3a6cc535b7c8.png)

Once the hardware is populated, confirm that the switch and coil managers are similar to below:

![image](https://user-images.githubusercontent.com/1197137/120561003-ca077680-c3d1-11eb-9988-f8b8aed46da9.png)

![image](https://user-images.githubusercontent.com/1197137/120561001-c96ee000-c3d1-11eb-8314-845f6245a457.png)

Next, we can add a DMD by selecting `Create Displays`. You will see a `Dot Matrix Display` game object added to the scene:

![image](https://user-images.githubusercontent.com/1197137/120561306-47cb8200-c3d2-11eb-986a-7706db19dced.png)

You can now save your scene.

Click the Play button to make sure the ROM and DMD are configured correctly. 

If this is the first time you've ever run the ROM, the DMD will cycle between `BOOKKEEPING TOTALS CLEARED` and `FACTORY SETTINGS RESTORED`. Press `7` to restart the ROM.

![image](https://user-images.githubusercontent.com/1197137/120569084-3474e280-c3e3-11eb-859a-ca5c47a8dc84.gif)

Now click the Stop button.

Next we need to properly configure the Trough and the Plunger. To do this, we need to again refer to the service manual to understand how it works:

![image](https://user-images.githubusercontent.com/1197137/120567297-684e0900-c3df-11eb-9c1d-7c1ba892abaa.jpeg)

When the ball enters the outhole, it actives Switch 18 (Outhole). The CPU activates Coil 3 (Outhole) which kicks the ball in the trough. If all three balls are in the trough, then 
Ball 3 activates Switch 15 (Trough Left), Ball 2 activates Switch 16 (Trough Center), and Ball 1 activates Switch 17 (Trough Right).

When the player hits the Start button (Switch 13), the CPU activates Coil 4 (Trough) which moves Ball 1 into the Shooter Lane. Ball 1 then activates Switch 78 (Shooter). When the player presses the Grip Trigger (Switch 34), the CPU activates Coil 9 (Plunger) which launches the Ball 1 around the playfield. 


In the Trough inspector, set the following:

```
Type: Two coils multiple switches
Ball Count: 3
Switch Count: 3
Has Jam Switch: [ ]
Roll Time: 300

Playfield Links
	Input Switch: Drain
	Exit Kicker: Ball Release 
```

![image](https://user-images.githubusercontent.com/1197137/120566422-3471e400-c3dd-11eb-9ae3-18c76e022095.png)

Next, in the Switch Manager, configure the Trough switches:

```
15, Trough Left, Device, Trough - Ball 3 (entry)
16, Trough Center, Device, Trough - Ball 2
17, Trough Right, Device, Trough - Ball 1 (eject)
18, Outhole, Device, Trough - Entry Switch
```

![image](https://user-images.githubusercontent.com/1197137/120566692-c2e66580-c3dd-11eb-864e-049d91aac2b1.png)

In the Coil Manager, configure the Trough coils:

```
3, Outhole, Device, Trough, Entry
4, Trough, Device, Trough, Exit
```

![image](https://user-images.githubusercontent.com/1197137/120568028-15755100-c3e1-11eb-8eae-f40bed3f86be.png)

Click the Play button. Once the game starts, add coins using the `5` key. Press `1` to start the game.

You will notice the ball never made it into the shooter lane. If we turn off `Primitive 68` (Apron), and `Primitive 45` (Shooter Cover), you can see the ball move, but it seems like it didn't have quite enough power to make it into the shooter lane:

![image](https://user-images.githubusercontent.com/1197137/120570037-2fb12e00-c3e5-11eb-9512-cbac47b4cc92.gif)

To understand why this is happening, we need to see how the trough is set up. 

Since we know the switches related to the trough, we can search the table's script. We can see that this table uses a `cpvmBallStack`:

 ![image](https://user-images.githubusercontent.com/1197137/120720975-fcc97180-c49a-11eb-8da4-f7a5fe7ea299.png)

If we look at `InitKick` function for a `cvpmBallStack` in the [Core.vbs](https://github.com/vpinball/vpinball/blob/master/scripts/core.vbs#L1062) script, we see it defined as:

```
       Public Sub InitKick(aKicker, aDir, aForce)
              Set mExitKicker = aKicker : mExitDir = aDir : mExitForce = aForce
              Set mSoundKicker = aKicker
       End Sub
```

The parameters `aDir`, and `aForce` provide a clue that they are related to direction and force.

So, now we know that activating the `BallRelease` kicker will kick the ball `90` degrees with a force of `8`.

If we search the table hierarchy for `BallRelease`, we see that the `Default Angle` is already `90` degrees, however the `Default Speed`  is `3`:

![image](https://user-images.githubusercontent.com/1197137/120797245-c5de7480-c509-11eb-9cff-8d8bde8cd01f.png)

Change the `Default Speed` value to `8`, save, and click the Play button:

![image](https://user-images.githubusercontent.com/1197137/120798591-96c90280-c50b-11eb-9f00-788a6a5df0b8.gif)

Now the ball, properly goes into the shooter lane!

You can now turn back on `Primitive 68` (Apron), and `Primitive 45` (Shooter Cover).

Let's wire up the Auto Shooter.

### MORE TO FOLLOW