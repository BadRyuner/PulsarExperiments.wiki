WIP

To begin with, we will need:
1. New Project in Unity [2020.3.25f1](https://unity.com/releases/editor/whats-new/2020.3.25)
2. Installed plugin in your unity project - [ThunderKit](https://github.com/PassivePicasso/ThunderKit)
4. New project in Visual Studio 2022
5. [Optional] Сopy these folders to your project: [a couple of ships from the game, with attached scripts (as an example of script configuration)](https://github.com/BadRyuner/PulsarExperiments/tree/master/Pulsar/Assets/ForRef) and [some objects from the game](https://github.com/BadRyuner/PulsarExperiments/tree/master/Pulsar/Assets/Pulsar/ufoWithInterior/FromOrigGame)

Important: every time you start a project, you need to:
- Delete the "PulsarLostColony" folder in your project (in the Plugins folder)
- Open ThunderKit window and import PulsarLostColony again

Possible problems:
There may be errors when importing the game, then you need to remove Pulsar ModLoader and import a clean version of the game.

Let's get started!
1. In the new project in VS2022:
 - Add the necessary DLLs to the project! (Pml dll, game libs)
 - Create base mod class [(example)](https://github.com/BadRyuner/PulsarExperiments/blob/master/PulsarExperiments/Mod.cs)
 - Create class for loading your assetbunlde [(example)](https://github.com/BadRyuner/PulsarExperiments/blob/master/PulsarExperiments/Prefabs.cs)
 - Create your ship class [(example)](https://github.com/BadRyuner/PulsarExperiments/blob/master/PulsarExperiments/Features/Ships/UfoWithInteriorShip.cs)
 - With the help of such patches, you can tell the game the ID of your new ship. [(Patches)](https://github.com/BadRyuner/PulsarExperiments/blob/master/PulsarExperiments/Features/Ships/Patches.cs)
 - Build your project and copy dll to Assets folder in your unity project.
2. In your unity project:
 - Copy Pipe.asset and Mod.asset from my [project](https://github.com/BadRyuner/PulsarExperiments/tree/master/Pulsar/Assets) and customize them for yourself.
 - Create new prefab and open him
 - Create such a structure in it from empty objects:
 > MyCoolShip

 >> Exterior

 >>> What will be visible in space.

 >> StaticInterior

 >>> All static interior objects will be here

 >> DynamicInterior

 >>> All UI, Screens, Doors ant etc. will be here

 >> ShipSystems

Next: if there is a MyShipInfo field in the component, it must be filled in. Double-Click -> Select First object

3. Building parent object (first in hierarchy):
 - Add next components: PhotonView, Your Class For Ship From Your Dll (next: ShipInfo class), PLSensorObjectShip, PLScreenHubBase, PLPilotingHud (and disable him), PLTeleportationLocationInstance. 
 - Add in PhotonView "Observed Components" your ShipInfo class from previous step, and change Synchronization from Off to Unreliable

4. Building ShipSystems:
 - Add PLEngineeringSystem, PLWeaponSystem, PLComputerSystem, PLPilotingSystem and (optional) PLLifeSystem
 - Add all them in ShipInfo->*SystemName*System fields and in ShipInfo->

5. Building the exterior.
 - The exterior must have: Rigidbody, Mesh Collider, Mesh Renderer, Mesh Filter, PLShipControl, PLFlightAI
 - Add lights and mark positions for turrets and thruster by creating an empty objects in these places


How to build my project? 
Open Pipe.asset and click Execute. He will assemble the project and copy it .bundle to the specified folder. Don't forget to copy the dll to the Mods folder.
