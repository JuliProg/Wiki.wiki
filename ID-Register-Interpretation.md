Since each chip has a unique ID, each chip must implement its own unique method to decrypt the values ​​of this register.
The method must have the following signature **public string ID_interpreting (Register register)**.<br>
The method must return a formatted string with the decryption byte [] content (***Access to register value:
byte [] content = register.GetContent ();***).<br>
For an example, look at the implementation for K9F1G08U0C (https://github.com/JuliProg/K9F1G08U0D/blob/master/K9F1G08U0D/ChipAssembly.cs , row 85)<br>
If we do this we will get a transcript in a clear form (although this is not required)



![](https://raw.githubusercontent.com/JuliProg/Wiki/master/img/ID_interpreted.jpg)
