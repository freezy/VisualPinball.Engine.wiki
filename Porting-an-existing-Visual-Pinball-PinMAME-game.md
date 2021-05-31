Game logic for many Visual Pinball tables is done using VBScript. A table contains a main script that references other scripts that are included with a Visual Pinball installation. The scripts all work together and connect the playfield to a game controller such as Visual PinMAME.

Out of the box, Visual Pinball Engine can do a lot without any scripting at all! 

This guide will show how to port an existing VPX Terminator 2: Judgement Day table to Visual Pinball Engine.

## Setup 

For most of the setup, we can refer to this [page](https://github.com/freezy/VisualPinball.Engine/wiki/Development-Setup). 

Make sure you are using Unity 2020.3.10f or greater.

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

Create a new `Basic Indoors (HDRP)` Scene and save the scene as `T2VPE`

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

## Wire It Up

### Service Manual

The service manual is vital to find the connections between the table and PinMAME. Manuals are available at [IPDB](https://www.ipdb.org/machine.cgi?id=2524)

![image](https://user-images.githubusercontent.com/1197137/120198451-185d1f80-c1f0-11eb-9a6b-ea84b22036ad.jpg)

### Table Script

Reviewing the table script is also important to understand how the table is set up.

- If you are on Windows and have Visual Pinball installed, you can view the script using the `View` -> `Script` menu command.

![image](https://user-images.githubusercontent.com/1197137/120197455-f3b47800-c1ee-11eb-8d0a-2e0c640a5e3d.png)
 
- If you are on MacOS or Linux, you can use the `vptscript` command line tool to extract the script. Once extracted, you can use `dos2unix` to remove the carriage returns `^M`:

```bash
brew install node libvips dos2unix
npm install --global vpx-js
vptscript "Terminator 2 - Judgment Day(Williams 1991).vpx" --save
dos2unix "Terminator 2 - Judgment Day(Williams 1991).vbs"
```

## More To Come