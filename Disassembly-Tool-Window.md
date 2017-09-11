The __Disassembly__ tool window (__ZX Spectrum IDE|Z80 Disassembly__) is one of the most 
versatile windows in the development environment. You can use it for many purposes:
* Examine the ZX Spectrum ROM
* Analyze the memory map and the code of an app written in Z80 assembly
* Add your annotations to the ROM
* Add your annotations to the application code
* Follow the code as you debug an app

## The Layout of the Disassembly Tool Window

The Disassembly tool, as its name suggests, displays the disassembly of the ZX Spectrum memory.
Besides the list of Z80 instruction, it has a __command prompt__ and a __ROM annotation switch__.

![Disassembly Tool Window](./Figures/Disassembly/Layout.png)

As the screenshot indicates, the disassembly window displays annotations (prefix comments,
suffix comments, labels, and literals). A ZX Spectrum Code Discovery project adds a
ROM file with predefined custom annotations. Nonetheless, you can add your custom annotations
to the ROM, and those are automatically saved with the project.

## Annotation Files

Annotations can be saved either to the ROM annotation file (`ZxSpectrum48.disann` in the figure beneath)
or the custom annotation file (`Annotations.disann`). The __ROM annotations switch__ influences where
the annotations that belong to the ROM address space are saved. In ROM mode turned on 
(the blue background indicates this mode), the ROM annotation file stores them; otherwise, 
the custom annotations file keeps them.

![Annotation Files in the project](./Figures/Disassembly/AnnotationFiles.png)

You can click on the __ROM annotation switch__ to turn it on or off.

*__Note__: Any annotation that is out of the ROM address space (#0000-#3FFF) goes into the custom annotation file.
Though right now the project handles only a single custom annotation files, in the future you will be able
to use multiple annotation files.*

## The Disassembly Memory Map

Besides comments, labels, and literals, the annotations store the memory map. The Disassembly view utilizes
this map to decide how certain parts of the memory should be displayed to the user working on a
particular project. The great thing is that you can dynamically change the memory map, and the current settings
are stored with your project.

The memory map is a list of memory segments, each of them with a 16-bit start and end memory address, and one of the 
following display types:
* __Disassembly__: The segment is displayed as a series of Z80 assembly operations
* __Bytes__: A series of bytes as the arguments of the `.defb` pragma
* __Words__: A series of 16-bit words (`.defw` pragma)
* __"Skip" section__: A `.skip` pragma that marks a segment out of interest.

The following figures demonstrate these segment types. Here, the section starting at __0013__
is a Bytes (`.defb`) section, while the preceding one (__0000-0012__) is a disassembly section:

![A DEFB section](./Figures/Disassembly/DefbSection.png)

Take a look at the ROM's calculator tables that use word (`.defw`) and byte (`.defb`) sections:

![A DEFW section](./Figures/Disassembly/DefwSection.png)

This sample shows how the content of the Printer buffer area (__5B00-5BFF__)
is marked as a `.skip` section:

![A SKIP section](./Figures/Disassembly/SkipSection.png)

*__Note__: I plan to add other section types to the memory map in the future, 
for example, __BASIC__ section, __VARIABLES__ section, and __STACK__ section.*

## Using the Command Prompt

You can type simple commands in the command prompt, and execute them by pressing 
the __Enter__ key. The commands are case insensitive. Whenever you type something 
that the disassembly view does not understand, you will recognize it from the 
dark-red-shaded command prompt background:

![Command prompt error](./Figures/Disassembly/CommandPromptError.png)

## Navigation in the Disassembly View

You can jump to a particular address with the __`G`__ (*Go to*) command that accepts a 
hexadecimal address, like __`G 375B`__:

![GOTO command](./Figures/Disassembly/GotoCommand.png)

*__Note__: When you specify an address in the middle of a Z80 instruction, or in another
section, the view shows the subsequent line.*

Besides the *Go to* command, you can use these keys for the navigation, too: 
__Up__, __Down__, __Page Up__, __Page Down__, __Ctrl+Page Up__,
__Ctrl+Page Down__, __Home__, __End__. They behave as you expect them.

## Memory Section Commands

You can dynamically change the current memory map with the following commands:

* __`MD`__: Disassembly section
* __`MB`__: Byte section
* __`MW`__: Word section
* __`MS`__: Skip section

The commands accept two mandatory hexadecimal addresses; these are used as the
start and end address of the section. Both addresses are inclusive.

When you add a new section, the memory is mapped again; the IDE automatically
resolves collisions with the previously defined sections: the newly created
sections always overwrite the older ones.

The __3D00-3FFF__ section of the ROM holds the character set. Let's assume it is 
assigned to a disassembly section:

![Char set as disassembly](./Figures/Disassembly/CharSetAsDisassembly.png)

Let's represent them as a series of bytes with this command:

```MB 3D00 3FFF```

![Char set as bytes](./Figures/Disassembly/CharSetAsBytes.png)

Well, you could use this command to represent the character set as a `.skip`
section:

```MS 3D00 3FFF```

![Char set as skip](./Figures/Disassembly/CharSetAsSkip.png)

Sometimes, you need to display a series of bytes as a set of Z80 instructions.
For example, the Pac-Man game puts some loader code into the printer buffer
area (__5B00-5BFF__). Let's display the code hiding here!

```MD 5B00 5BFF```

![Printer buffer as disassembly](./Figures/Disassembly/PrinterBufferAsDisassembly.png)

*__Note__: The IDE automatically merges multiple adjacent disassembly sections
into a single one, but it does not do the same with other sections.*

## Label Commands

*TBD*

## Managing Comments

*TBD*

## Literals
 
*TBD*

## Setting Up Breakpoints

*TBD*


