NAND Flash Chip (in the context of the JuliProg programmer) is a modular design that consists of required and optional sections.   
To quickly create a new chip, just describe the Required section and add basic operations with the chip (Read, Block Erase, Page Program, Reset). This will be the basic version of the chip that can be fully tested and used. Anyone can supplement this chip with registers, additional memory areas, additional operations, and more.
Thus releasing a new version of the chip

# Required section
This section defines the main parameters of the chip, such as
<ol>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
<li></li>
</ol> 
These parameters are defined in the ChipAssembly class constructor. This is enough to mount the chip to the programmer. In this step, in the programmer window we get a fully formed structure of chips (CE, blocks, pages). However, we will not be able to perform any operations on these items.

# Optional section
This section forms a link to an external dll that performs basic chip operations (Read, Block Erase, Page Programe , Reset). It also joins other dll that implement chip registers (ID Register, Status Register, and others) and dll that implement their operations , interpretation etc .  
As well as additional memory areas (OTP and others) and operations on these areas.