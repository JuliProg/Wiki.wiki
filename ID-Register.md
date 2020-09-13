NAND-Flash contains a product identification register . The correct way to use a programmer is when you need to read the ID-register after changing the chip and make sure that the value of this register corresponds to the documentation for this chip.
To implement this approach, you need to add an ID-register to the chip.

### **Usage:**

         myChip.registers.Add(                     // Add a new register to the list of chip registers

                "Id Register").                    // Give him a name (any)

                Size(5).                           // Specify the size of the register in bytes (how many bytes you need to read from it)

                Operations("ReadId_90h").          // Add operations to work with this register (You can add multiple operations) from 
                                                   // https://github.com/JuliProg/Wiki/wiki/ID-Register-operations

                Interpretation(ID_interpreting).   // From here 
                                                   // !!!Notice how the interpreter of this register is added (specify the delegate who implements this 
                                                   // interpretation) without " ".
                                                   // https://github.com/JuliProg/Wiki/wiki/ID-Register-Interpretation


------------------------------------------------
![](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/ID_Register.png)
