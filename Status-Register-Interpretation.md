SR_Interpreted.dll define 

[Table 4] Status Register Definition

***

****Usage :****

       myChip.registers.Add(
   
               "Status Register").
  
                Size(1).  

                Operations("ReadStatus_70h").    

##             ****Interpretation("SR_Interpreted")****.  

                UseAsStatusRegister();

