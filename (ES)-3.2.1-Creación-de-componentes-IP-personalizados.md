Platform Designer comes with an IP catalog which is also able of generating new IP components through a tool named the _Component Editor_. If you don't know what an IP component is you can refer to [1.6 Componentes de  Propiedad Intelectual (IP en inglés)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-1.6-Componentes-de-Propiedad-Intelectual-(IP-en-inglés)).

## How to add a new Verilog IP component

1. Open Quartus.
> IMG
2. Open your project.
> IMG
3. Open Platform Designer from _Tools_ > _Platform Designer_.
> IMG
4. When the file chooser windows prompt open your project's .qsys file.
> IMG
5. On the _IP Catalog_ tab click on the _New..._ button.
> IMG
6. In the new window fill the _Name:_, _Display name:_ and any other field you consider for your component's creation.

![Component Editor](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/06%20-%20Component%20Editor.png)

7. Click _Finish..._ to save your design.

![New component](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/07%20-%20New%20component.png)

8. Then in the new _Save Changes_ windows click on _Yes, Save_. A new tcl file should be created with the components name that you've chosen.

![Save changes](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/08%20-%20Save%20changes.png)

9. Search for the new IP component in the Project or Library Section at the _IP Catalog_ tab. If you filled the _Group_ field when creating a section with this name must have the newly created component.
> IMG
10. Chose your IP component and click on _Edit..._.
> IMG

From this step on there are several ways of configuring your IP components:
  * Manual Creation of signals
  * Using a template
  * With a Verilog, VHDL or System Verilog existing file

# Manual Creation of signals
11. In the new opened window go to the _Signals & Interfaces_ tab.
> IMG
12. In the container below _Name_ click on <<add interface>> and select _Clock Input_.
> IMG
13. Name your clock interface as you desire (clock is a good choice).
> IMG
14. Then click on <<add signal>> below the _Clock Input_ interface.
> IMG
15. Name your clock signal as you desire (clk is a good choice).
> IMG
16. Now click on <<add interface>> and select _Reset Input_.
> IMG
17. Name your reset interface as you desire (reset is a good choice).
> IMG
18. Then click on <<add signal>> below the _Reset Input_ interface.
> IMG
17. Name your reset signal as you desire (reset is a good choice).
> IMG
18. Now click on <<add interface>> and select _Reset Input_.
> IMG
19. Name your reset interface as you desire (reset is a good choice).
> IMG
20. Then click on <<add signal>> below the _Reset Input_ interface.
> IMG
21. Name your reset signal as you desire (reset is a good choice).
> IMG

# Using a template
11. From the _Templates_ menu choose _Add Typical AXI4 Slave_.

![Typical AXI4 Slave template](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2011%20-%20Typical%20AXI4%20Slave%20template.png)

12. Go to the _Signals & Interfaces_ tab.

![Signals and Interfaces](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2012%20-%20Signals%20and%20Interfaces.png)

13. See the newly created interfaces and signals, add more if you need.
> IMG
14. You can create a Conduit if you need to expose an input or output to the FPGA portion.
> IMG

# With a Verilog, VHDL or System Verilog existing file
This method requires you to have a Verilog, VHDL or System Verilog file that mets the IP component signals standard.
11. Go to the _Files_ tab.
> IMG
12. Choose the _Add File..._ button
> IMG

***

# Relevant Links
* [Making Qsys Component](https://people.ece.cornell.edu/land/courses/ece5760/DE1_SOC/Making_Qsys_Components_15_0.pdf)


Return to [3.2 Configuración de hardware y sintetización](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2-Configuración-de-hardware-y-sintetización)