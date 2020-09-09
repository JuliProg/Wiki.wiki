To take full advantage of the status register, you need to define a module that will interpret the values ​​read from the status register.
The ***SR_Interpreted.dll*** module, which implements the following table, is currently available for use

![](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/SR_InterpretedTable.jpg)  

***

****Usage :****

       myChip.registers.Add(
   
               "Status Register").
  
                Size(1).  

                Operations("ReadStatus_70h").    

                Interpretation("SR_Interpreted").         //*specify the module name*

                UseAsStatusRegister();



 <font size="5" color="red">specify the module name</font>