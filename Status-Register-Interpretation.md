SR_Interpreted.dll define 

![](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/Chip.png)  

***

****Usage :****

       myChip.registers.Add(
   
               "Status Register").
  
                Size(1).  

                Operations("ReadStatus_70h").    

##             ****Interpretation("SR_Interpreted")****.  

                UseAsStatusRegister();

