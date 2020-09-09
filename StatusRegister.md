The NAND-Flash contains a Status Register which may be read to find out whether program or erase operation is completed, and whether the program or erase
operation is completed successfully . In order to test Erase and Programm operations, you do not need to read memory contents, which allows you to perform these operations in two high-speed modes from the classic version.

### **Usage:**

         myChip.registers.Add(                     // Add a new register to the list of chip registers

                "Status Register").                // Give him a name (any)

                Size(1).                           // Specify the size of the register in bytes (how many bytes you need to read from it)

                Operations("ReadStatus_70h").      // Add operations to work with this register (You can add multiple operations) from 
                                                   // https://github.com/JuliProg/Wiki/wiki/Status-Register-operations

                Interpretation("SR_Interpreted").  // Select an interpretation module from
                                                   // https://github.com/JuliProg/Wiki/wiki/Status-Register-Interpretation

                UseAsStatusRegister();             // If this status register will be used to check Program and Erase operations, specify this
                                                   // !!! Attention !!! to the chip you can add several status registers, but ONLY one of them can be 
                                                   // marked as UseAsStatusRegister
                                                   