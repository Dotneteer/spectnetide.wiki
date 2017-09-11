# Get the ZX Spectrum IDE

This project contains several Visual Studio 2017 packages. To be able to
compile and run the project, you need to install the *Visual Studio extension development*
workload:

1. Start the Visual Studio 2017 IDE
2. With the __Tools|Get Tools and Features__ command, launch the Visual Studio Installer.
3. Make sure to select the *Visual Studio extension development* workload:

![Visual Studio Installer](./figures/VsInstaller.png)

4. Click the Modify button. (*__Note__: You need to close the VS 2017 IDE while the installer runs.*)

## Obtain and Run the Source Code

1. Get the source code from this Github repository:
```
git clone https://github.com/Dotneteer/spectnetide.git
```
2. Open the ```Spect.Net.sln``` solution file in Visual Studio 2017.
3. Create the artifacts with the __Build|Rebuild Solution__ command. (*__Note__: 
The first time it might take time while VS loads the required NuGet packages.*)
4. In Solution Explorer, use the context menu to set the __Spect.Net.VsPackage__ project
in the __VsIntegration__ folder as the startup project.
5. Go to the Properties page of the __Spect.Net.VsPackage__ project, and in the Debug tab
set the VS 2017 ```devenv.exe``` file to run with the ```/rootsuffix Epx``` command line.
This setting takes care starting the *Visual Studio Experimental Instance* with 
the ZX Spectrum IDE loaded.
6. Use the __Debug|Start Without Debugging__ command (Ctrl+F5) to run the project.
(*__Note__: Do not use the __Start Debugging__ command unless you need it. Without debugging
VS 2017 will start much faster.*)

## Create Your First ZX Spectrum Project

After the VS IDE (Experimental Instance) starts, you cannot see any new menu telling you that
the ZX Spectrum IDE is loaded. However, in the __Help|About__ dialog, you can see that the package
is now active:

![Visual Studio Installer](./figures/VsHelpAbout.png)

To display the ZX Spectrum related menus, first create a ZX Spectrum project:

1. Run the __File|New|Project__ command (Ctrl+Shift+N), select the __ZX Spectrum__ tab and choose
the __ZX Spectrum Code Discovery__ project type. Specify a project name (use __PacManDiscovery__).

![Visual Studio Installer](./figures/NewDiscoveryProject.png)

2. The IDE creates a new project with a few files and folders:

![Visual Studio Installer](./figures/DiscoveryProjectStructure.png)

File/Folder | Description
----------- | -----------
__Rom__ | The folder that holds Spectrum ROMs
__Rom/ZxSpectrum48.rom__ | The binary ROM file for the Spectrum 48K model
__Rom/ZxSpectrum48.disann__ | Disassembly annotations for the Spectrum 48K ROM
__SavedStates__ | *Used for future extension (stores virtual machine state files)*
__TapeFiles__ | Stores *.TZX* (and, in the future, other) tape files
__Annotations.disann__ | Your custom disassembly annotations are saved into this file

3. As soon as the IDE created the project, you can discover a new top level menu, 
__ZX Spectrum IDE__:

![Visual Studio Installer](./figures/ZxSpectrumIdeMenu.png)

4. In Solution Explorer, select the __TapeFiles__ folder, and use the __Add|Existing item__ context menu command
to add a new .TZX file to the project. In the git repository of the __spectnetide__ project,
in the ```Spect.Net.VsPackage/TzxResources``` folder, you find a couple of .TZX files. 
For the sake of demonstration, choose ```Pac-Man.tzx```, and add it to the project:

![Visual Studio Installer](./figures/ProjectWithTzx.png)

## Run the ZX Spectrum Virtual Machine

1
. Run the __ZX Spectrum IDE|ZX Spectrum Emulator__ command. The shows up the emulator tool window.
As the title of the tool window indicates, the virtual machine is momentarily stopped. 

![Visual Studio Installer](./figures/EmulatorNotStarted.png)

2. Click the little *Play* icon in the toolbar of the emulator to start the virtual machine.
The ZX Spectrum comes to life. As you resize the tool window, the emulator changes its screen size, 
accordingly.

![Visual Studio Installer](./figures/EmulatorAfterStart.png)

3. Type the __```LOAD ""```__ command into the emulator. Take care that the emulator window is the active one, receiving the
keyboard focus, and press the __J__, and then twice the __Shift+P__ keys again. With pressing __Enter__, you can execute __```LOAD ""```__.
Th virtual machine starts loading the ```Pac-Man.tzx``` file.

![Visual Studio Installer](./figures/EmulatorWhenLoading.png)

4. When the game has been loaded, it starts, just like it would on a physical ZX Spectrum.

![Visual Studio Installer](./figures/PacManInAction.png)

## Going On

You have just scratched the surface! There are many other features you can use in the
IDE to discover the structure and internals of ZX Spectrum applications.



