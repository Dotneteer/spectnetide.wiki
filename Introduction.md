# Run the ZX Spectrum IDE

This project contains several Visual Studio 2017 packages. To be able to
compile and run the project, you need to install the *Visual Studio extension development*
workload:

1. Start the Visual Studio 2017 IDE
2. With the __Tools|Get Tools and Features__ command, launch the Visual Studio Installer.
3. Make sure to select the *Visual Studio extension development* workload:

![Visual Studio Installer](./figures/VsInstaller.png)

4. Click the Modify button. (*__Note__: You need to close the VS 2017 IDE while the intaller runs.*)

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
set the VS 2017 ```devenv.exe``` file to run with the ```/roosuffix Epx``` command line.
This setting takes care starting the *Visual Studio Experimental Instance* with 
the ZX Spectrum IDE loaded.
6. Use the __Debug|Start Without Debugging__ command (Ctrl+F5) to run the project.
(*__Note__: Do not use the __Start Debugging__ command unless you really need it. Without debugging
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
__Rom/ZxSpectrum48.rom__ | The binary ROM file for the Spectrum 48K modell
__Rom/ZxSpectrum48.disann__ | Disassembly annotations for the Spectrum 48K ROM
__SavedStates__ | *Used for future extension (stores virtual machine state files)*
__TapeFiles__ | Stores *.TZX* (and, in the future, other) tape files
__Annotations.disann__ | Your custom disassembly annotations are saved into this file

3. Select the __TapeFiles__ folder, and use the __Add|Existing item__ context menu command
to add a new .TZX file to the project. In the git repository of the __spectnetide__ project,
in the ```Spect.Net.VsPackage/TzxResources``` folder, you find a couple of .TZX files. 
For the sake of demonstration, choose ```Pac-Man.tzx```, and add it to the project:

![Visual Studio Installer](./figures/ProjectWithTzx.png)

