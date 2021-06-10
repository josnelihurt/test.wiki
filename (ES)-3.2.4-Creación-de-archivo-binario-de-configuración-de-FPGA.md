# Hardware Synthesis


# Generating SRAM Object File (.sof)

1. 

***

# Generation of raw binary file (.rbf)

1. Open Quartus

> IMG

2. Open the project. (The .sof file must be generated, if not, follow the steps in the previous section "Generating SRAM Object File (.sof)").

> IMG

3. Go to _File_ > _Convert Programming Files..._

> IMG

In the _Convert Programming File_ window that pops up
4. Select _Raw Binary File (.rbf)_ in the _Programming file type:_ parameter from the _Output programming file_ section.

> IMG

5. Select _Passive Parallel x16_ in the _Mode:_ parameter from the _Output programming file_ section.

> IMG

6. Select <your-output-file-path> in the _File name:_ parameter from the _Output programming file_ section.

> IMG

6. Select SOF Data from the list in the _Input files to convert_ section.

> IMG

7. Press _Add File..._ button.

> IMG

8. Search and select the .sof file in the _Select Input File_ window that pops up.

> IMG

9. Click on _Generate_ button.

> IMG

10. Click _Ok_ button in the window that pops up.

> IMG

11. Click on _Close_ button.

> IMG

***

# Relevant Links
* [Compiling Hardware Design](https://rocketboards.org/foswiki/Documentation/GSRDCompileHardwareDesign)