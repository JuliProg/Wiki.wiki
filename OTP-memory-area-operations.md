### OTP_Mode_On_v1

For Micron chip (exemple [MT29F1G08ABADA](https://github.com/JuliProg/MT29F1G08ABADA))<br>
To set the device to OTP operation mode, issue the SET FEATURE
(EFh) command to feature address 90h and write 01h to P1, followed by three cycles of
00h to P2-P4

### OTP_Mode_Off_v1

For Micron chip (exemple [MT29F1G08ABADA](https://github.com/JuliProg/MT29F1G08ABADA))<br>
To exit OTP operation or protect mode, issue the SET FEATURE
(EFh) command to feature address 90h and write 00h to P1.