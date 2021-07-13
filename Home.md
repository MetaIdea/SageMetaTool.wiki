Welcome to the SageMetaTool wiki!

# **FAQ:**

## Usage and Installation:

You have 3 options with the new smt launcher:
1. Open SageMetaTool.exe from anywhere to open the launcher gui that displays all sage games supported and found in the windows registry. Choosing a button will start and hook the game automatically.
2. Place SageMetaTool.exe into the game folder and start it. It auto detects the game and starts it directly without showing the launche gui.
3. Start SageMetaTool with a command line parameter specifiyng the game's exe path. Optional parameters can be added.

## Does the Launcher support start parameters ?

Yes each of the 3 start variants support command ine parameter pass on. SMT deals as a relay to feed the gamne with the respective options.

## Where does SMT store the gamemode scripts ?
Currently SMT uses the following path C:\Users\YourUsername\Documents\Meta
Gamemodes as well as configs and mods can be found in Meta\Scripts.
In Meta\Scripts\SDK you can find usefull files to create and debug new SMT gamemodes/configs/mods.

## Do the gamemode script and configs work on any map ?

Yes this is a major design decision to have universal scripts that work on any map either official or custom and in most cases even among different sage era games. This way we don't have interesting new gamemodes and logics locked in into a single custom map.

## What languages are useable for the SMT gamemodes/configs/mods ?
Lua 4.0.1 is used for compatibility reasons with vanilla sage lua engine.
For ini based sage games you can also use mapini code within these scripts even in companion with lua code (hybrid script).

## How does SMT hook/inject into the game ?
SMT launcher -> Open game launcher in suspened state -> Remote thread Dll injection -> Game launcher hook -> Open game in suspened state -> Game hook/signature scans/function detours -> D3D EndScene Hook via dummy device -> ImGui

So in essence it works via remote thread dll injection with LoadLibrary into a suspended state of the next hook process. After injection the process will be set to a resume state. This way we can ensure no code has been executed in the hooked process before we inject and run our hooks.

## How does the 60 fps engine proper gamespeed fix work exactly ?

Implementation strongly depends on the sage game era. To achieve proper gamespeed it uses if possible engine scalar float and double values and scales them accordingly. Depending on the game smt scales multiple values for animation speed, movement speed, visual shader speed, build speed and so on.
For ini based sage era games we also use dynamic single value scale up/down logic replacing thousands of values automatically with proeprly scaled ones when the engine parses the inis. 

## How do you prevent multiplayer abuse ? 

SMT disables all advantagous features when in multiplayer.

  