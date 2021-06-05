Game logic for many Visual Pinball tables is done using VBScript. A table contains a script that references other scripts that are included with a Visual Pinball installation. The scripts all work together and connect the playfield to a game controller such as Visual PinMAME.

Out of the box, Visual Pinball Engine can do a lot without any scripting at all! 

This guide will show how to port an existing "Terminator 2: Judgement Day" VPX table to Visual Pinball Engine.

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

### Game ROM 

You will need to find an existing Terminator 2 `L8` ROM.  *(Not sharing where to find one)*

- If you are on Windows, make sure you have a working install of VPinMAME. Place the ROM in the VPinMAME's `roms` folder:

![image](https://user-images.githubusercontent.com/1197137/120197458-f44d0e80-c1ee-11eb-914f-37cbe48673eb.png)

- If you are on MacOS or Linux, make a `.pinmame/roms` folder in your home directory and place the ROM here:

![image](https://user-images.githubusercontent.com/1197137/120197457-f44d0e80-c1ee-11eb-96d4-7603edb446f5.png)

### Service Manual

The service manual contains switch and solenoid location information. This information is important when configuring switches in the Switch Manager, and coils in the Coil Manager. Service manuals are available at [IPDB](https://www.ipdb.org/machine.cgi?id=2524)

![image](https://user-images.githubusercontent.com/1197137/120198451-185d1f80-c1f0-11eb-9a6b-ea84b22036ad.jpg)

### Create a scene

Create a new `Basic Indoors (HDRP)` Scene and save it as `T2VPE`

![image](https://user-images.githubusercontent.com/1197137/120197430-eeefc400-c1ee-11eb-8fa1-265ecb68a643.png)

Select the `Main Camera`, and set `Post Anti-aliasing` to `SMAA`

![image](https://user-images.githubusercontent.com/1197137/120197433-ef885a80-c1ee-11eb-8ad8-d5fa1022e64a.png)

Select the `Plane`, and change the `Transform Y Position` to `-0.1`

![image](https://user-images.githubusercontent.com/1197137/120197464-f57e3b80-c1ee-11eb-961d-70f7f30b297e.png)

### Import the table

You will need to find an existing "Terminator 2: Judgement Day" VPX table. *(Not sharing where to find one)*

In the `Visual Pinball` menu, select `Import VPX`, and open the "Terminator 2: Judgement Day" vpx file.

![image](https://user-images.githubusercontent.com/1197137/120197460-f4e5a500-c1ee-11eb-833e-e6fb656b7415.png)

### Extract the table script

We will need to refer to the table script when configuring the table.

- If you are on Windows and have Visual Pinball installed, view the script using the `Script` command in the `View` menu.

![image](https://user-images.githubusercontent.com/1197137/120197455-f3b47800-c1ee-11eb-8d0a-2e0c640a5e3d.png)
 
- If you are on MacOS or Linux, use the `VisualPinball.TableScript` command line tool which is part of the [VisualPinball.Tools](https://github.com/VisualPinball/VisualPinball.Tools) project. You can download it [here](https://github.com/VisualPinball/VisualPinball.Tools/releases).

Extract the table script:

```bash
VisualPinball.TableScript "Terminator 2: Judgment Day (Williams 1991).vpx" .
```

*Note:* If you are on MacOS and have issues running the utility, run the following:

```bash
chmod +x VisualPinball.TableScript
xattr -d com.apple.quarantine VisualPinball.TableScript
```

### Other scripts

The table also uses other scripts that are part of a Visual Pinball installation:

- [core.vbs](https://github.com/vpinball/vpinball/blob/master/scripts/core.vbs) VPinMAME driver core
- [WPC.vbs](https://github.com/vpinball/vpinball/blob/master/scripts/WPC.vbs) WPC Constants

## LET'S START PORTING!

Now that we have everything we need, let's start porting!

### Game Logic Engine

Whenever a table is imported, a `Default Game Logic` component is automatically added:

![image](https://user-images.githubusercontent.com/1197137/120559563-4056a980-c3cf-11eb-9148-5659e86146e6.png)

Remove it by selecting `Remove Component` in the Table Inspector under `Default Game Logic`:

![image](https://user-images.githubusercontent.com/1197137/120559724-8875cc00-c3cf-11eb-88e1-36b4453d1bea.png)
 
Add a `PinMAME Game Logic` component by selected `Add Component` and searching for `PinMAME`:

![image](https://user-images.githubusercontent.com/1197137/120560065-1e115b80-c3d0-11eb-9daf-e8714b9c4ff8.png)

In the `PinMAME` Inspector, set the following values:

```
Game:  Terminator 2: Judgement Day
ROM: L-8
```

![image](https://user-images.githubusercontent.com/1197137/120560291-75afc700-c3d0-11eb-9845-9e3d6a29ac88.png)
 
The `PinMAME Game Logic` component can automatically configure switches, coils, and lamps per game. While this feature is not complete, it provides a good start in setting up the table.

Select `Populate Hardware` and then click `Yes` when prompted:

![image](https://user-images.githubusercontent.com/1197137/120560662-1bfbcc80-c3d1-11eb-8d61-3a6cc535b7c8.png)

Confirm that the Switch and Coil Managers have been updated:

![image](https://user-images.githubusercontent.com/1197137/120561003-ca077680-c3d1-11eb-9988-f8b8aed46da9.png)

![image](https://user-images.githubusercontent.com/1197137/120561001-c96ee000-c3d1-11eb-8314-845f6245a457.png)

### DMD

To add a DMD (Dot Matrix Display), select `Create Displays`: 

![image](https://user-images.githubusercontent.com/1197137/120561306-47cb8200-c3d2-11eb-986a-7706db19dced.png)

### Verify Game ROM

Save the scene.

Click the Play button.

If this is the first time running the ROM, the DMD will cycle between 

```
 BOOKKEEPING 
TOTALS CLEARED
```

and 

```
FACTORY SETTINGS 
    RESTORED
```

Press `7` to continue initializing the ROM.

![image](https://user-images.githubusercontent.com/1197137/120569084-3474e280-c3e3-11eb-859a-ca5c47a8dc84.gif)

Click the Stop button.

### Trough

Next, we need to configure the Trough. 

Refer to the Service Manual to find the Switch and Solenoid locations:

![image](https://user-images.githubusercontent.com/1197137/120567297-684e0900-c3df-11eb-9c1d-7c1ba892abaa.jpeg)

When the ball enters the outhole, it actives Switch 18 (Outhole). The CPU activates Coil 3 (Outhole) which kicks the ball in the trough. If all three balls are in the trough, then Ball 3 activates Switch 15 (Trough Left), Ball 2 activates Switch 16 (Trough Center), and Ball 1 activates Switch 17 (Trough Right).

When the player hits the Start button (Switch 13), the CPU activates Coil 4 (Trough) which moves Ball 1 into the Shooter Lane. Ball 1 then activates Switch 78 (Shooter). When the player presses the Grip Trigger (Switch 34), the CPU activates Coil 9 (Plunger) which launches the Ball 1 around the playfield. 

In the Table Hierarchy, search for `Trough`.

In the Trough Inspector, set the following values:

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

In the Switch Manager, configure the Trough switches:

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

Save the scene.

Click the Play button. 

Once the ROM finishes initializing, press `5` to add coins. Press `1` to start the game.

The ball never makes it into the shooter lane. 

Click the Stop button.

To see what is happening, turn off the apron `Primitive 68` and shooter cover  `Primitive 45`.

Click the Play button. 

Once the ROM finishes initializing, press `5` to add coins. Press `1` to start the game.

Now we can see the ball move, but it doesn't have  enough power to make it into the shooter lane:

![image](https://user-images.githubusercontent.com/1197137/120570037-2fb12e00-c3e5-11eb-9512-cbac47b4cc92.gif)

Click the Stop button.

We need to review the table script to see how the trough was set up. Search the table script for `Trough`.

`bsTrough` is defined as a `cpvmBallStack` object:

 ![image](https://user-images.githubusercontent.com/1197137/120720975-fcc97180-c49a-11eb-8da4-f7a5fe7ea299.png)

In [Core.vbs](https://github.com/vpinball/vpinball/blob/master/scripts/core.vbs#L1062), find the `cvpmBallStack.InitKick` function:

```
       Public Sub InitKick(aKicker, aDir, aForce)
              Set mExitKicker = aKicker : mExitDir = aDir : mExitForce = aForce
              Set mSoundKicker = aKicker
       End Sub
```

The parameter names `aDir`, and `aForce` hint they are related to direction and force.

Activating `BallRelease` will kick a ball `90` degrees with a force of `8`.

If we search the Table Hierarchy for `BallRelease`, we see the following values:

```
Default Angle: 90
Default Speed: 3
```

![image](https://user-images.githubusercontent.com/1197137/120797245-c5de7480-c509-11eb-9cff-8d8bde8cd01f.png)

Update the values to:

```
Default Angle: 90
Default Speed: 8
```

Save the scene.

Click the Play button. 

Once the ROM finishes initializing, press `5` to add coins. Press `1` to start the game.

![image](https://user-images.githubusercontent.com/1197137/120798591-96c90280-c50b-11eb-9f00-788a6a5df0b8.gif)

The ball now enters the shooter lane!

### Plunger

Next, we need to configure the Plunger. 

From the Service Manual, we know that the table uses a solenoid, Coil 9 (Plunger), for launching the ball into the playfield. 

If we search the Table Hierarchy for `Plunger`, select `Plunger1`.

Notice that `Plunger1` is located on the left side of the playfield:

![image](https://user-images.githubusercontent.com/1197137/120876591-98cca900-c57f-11eb-9a9b-a74b6c185ada.png)

`Plunger1` must be Coil 8 (Kickback), and was __NOT__ what we were looking for. 

Review the table script and search for `SolCallBack(9)`. 

![image](https://user-images.githubusercontent.com/1197137/120876797-eac1fe80-c580-11eb-9f9a-ed8debee2e23.png)

`SolCallBack(9)` references `bsShooter`. `bsShooter` is defined as a `cpvmBallStack` object:

![image](https://user-images.githubusercontent.com/1197137/120876994-11346980-c582-11eb-97a8-ad459fc299b8.png)

In [Core.vbs](https://github.com/vpinball/vpinball/blob/master/scripts/core.vbs#L1039), find the `cvpmBallStack.InitSaucer` function:

```
	Public Sub InitSaucer(aKicker, aSw, aDir, aPower)
		InitKick aKicker, aDir, aPower : mSaucer = True
		If aSw Then mSw(1) = aSw Else mSw(1) = aKicker.TimerInterval
	End Sub
```

The parameter names ``aSw`, `aDir`, and `aPower` hint they are related to switch, direction, and power.

 `Shooter` is connected to switch `78`. Activating `Shooter` will kick a ball `0` degrees with a power of `50`.

In the Switch Manager, set switch `78` to `Shooter`:

```
78, Shooter, Playfield, Shooter
```

In the Coil Manager, set coil `09` to `Shooter`.

```
09, Plunger, Playfield, Shooter
```

Save the scene.

Click the Play button. 

Once the ROM finishes initializing, press `5` to add coins. Press `1` to start the game.

When the ball enters the shooter lane, press `Enter` to launch the ball.

![image](https://user-images.githubusercontent.com/1197137/120877495-c9631180-c584-11eb-9cb3-2c1e3464f5f1.gif)

We see the ball move slightly and it appears the CPU activates Coil 9 several times.
 
Click the Stop button. 

If we search the Table Hierarchy for `Shooter`, we see the following values:

```
Default Angle: 90
Default Speed: 3
```
 
 ![image](https://user-images.githubusercontent.com/1197137/120879064-c53bf180-c58e-11eb-81bc-8599b1b6e6aa.png)

Update the values to:

```
Default Angle: 0
Default Speed: 50
```

Click the Play button.

Once the ROM finishes initializing, press `5` to add coins. Press `1` to start the game.

When the ball enters the shooter lane, press `Enter` to launch the ball.

![image](https://user-images.githubusercontent.com/1197137/120879255-1f898200-c590-11eb-99e8-15bc6f10eb85.gif)

The ball now exits the shooter lane and onto the playfield!
