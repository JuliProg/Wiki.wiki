JuliProg is a free programmer for NAND Flash chips.
Work is currently underway to prepare for the first release. All interested can join the project. GitHub has been selected as the main site for joint development.

Welcome :-)

The JuliProg hardware is based on the Cypress CY7C68013A chip. The prototype uses the CY7C68013A EZ-USB FX2LP development board [img].
Today there is a Common NAND Flash Interface firmware developed for this board.

# Firmware Features:

1.Support 3-volt NAND Flash chips
(1.8 V chips will be supported in the future).

2.Support up to 4 CE (CE1, CE2, CE3, CE4)

3.Support x8 and x16 modes.

4.Download from the host of any sequence of commands defined by the user. For example, you can not only execute the command Programe, but execute the command Programe & Read Status, which will reduce the execution time of this command by 2 times ( if you do a verify ).

5 Speed ​​in x8 mode averages 32 Megabits per second, in x16 mode respectively 64 Megabits. This allows in x8 mode 1Gigabit chip to read, write in 30 seconds, and in x16 mode - 15 seconds.


# Software Features:

The software allows you to work with individual blocks and pages. That is, for example, you can read a separate page, or delete a separate block, etc.
And also work with additional memory areas and registers (if added to the chip structure)