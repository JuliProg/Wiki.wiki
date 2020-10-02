### OTP_Mode_On_v1.dll
Implements the following procedure for transferring the chip to OTP mode

To set the device to OTP operation mode, issue the SET FEATURE
(EFh) command to feature address 90h and write 01h to P1, followed by three cycles of
00h to P2-P4.<br>
(For example for Micron chip [MT29F1G08ABADA](https://github.com/JuliProg/MT29F1G08ABADA))<br>


### OTP_Mode_Off_v1.dll
Implements the following procedure to exit the OTP mode

To exit OTP operation or protect mode, issue the SET FEATURE
(EFh) command to feature address 90h and write 00h to P1.<br>
(For example for Micron chip [MT29F1G08ABADA](https://github.com/JuliProg/MT29F1G08ABADA))<br>