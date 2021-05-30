JuliProg is a free programmer for NAND Flash chips.
Work is currently underway to prepare for the first release. All interested can join the project. GitHub has been selected as the main site for joint development.

[Welcome :-)](https://guides.github.com/introduction/flow/)

The JuliProg hardware is based on the Cypress CY7C68013A chip. The prototype uses the CY7C68013A EZ-USB FX2LP development board 

![](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/CY7C68013A%20EZ-USB%20FX2LP.png).
![](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/juliprog_assembly.png)

There is a Common NAND Flash Interface firmware developed for this board.

# Firmware Features:

1. Support 3-volt NAND Flash chips
(1.8 V chips will be supported in the future).

2. Support up to 4 CE (CE1, CE2, CE3, CE4)

3. Support x8 and x16 modes.

4. Download from the host of any sequence of commands defined by the user. <br>For example, you can not only execute the command Programe, but execute the command Programe & Read Status, which will reduce the execution time of this command by 2 times ( if you do a verify ).

5. Speed : <br>​​in x8 mode averages 32 Megabits per second <br> in x16 mode respectively 64 Megabits.<br> This allows in x8 mode 1Gigabit chip to read, write in 30 seconds, and in x16 mode - 15 seconds.


# Software Features:

JuliProg has a set of interfaces (connectors) with which you can connect a chip, Bad Block Mapping algorithm etc (ie plugin mechanism is used to extend the functionality of the programmer)

![JuliProg conception](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/JuliProg_Concept.png)

Interfaces description can be viewed [here](https://github.com/JuliProg/Software/wiki/%D0%A1onnectors).

The software allows you to work with individual blocks and pages. That is, for example, you can Read a separate page, or Erase a separate block, etc.
And also work with additional memory areas and registers (if added to the chip structure).

