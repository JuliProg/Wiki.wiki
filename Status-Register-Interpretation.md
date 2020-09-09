SR_Interpreted.dll implements this table

![](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/SR_InterpretedTable.jpg)  

***

****Usage :****

       myChip.registers.Add(
   
               "Status Register").
  
                Size(1).  

                Operations("ReadStatus_70h").    

##             ****Interpretation("SR_Interpreted")****.  

                UseAsStatusRegister();

