This Micron NAND Flash device offers a protected, one-time programmable NAND
Flash memory area. For example, the chip [MT29F1G08ABADA](https://github.com/JuliProg/MT29F1G08ABADA) from Micron provides thirty full pages (2112 bytes per page) of OTP data are available on
the device, and the entire range is guaranteed to be good.<br>
The OTP area is accessible only through the OTP commands. Customers can use the OTP area any way theychoose; typical uses include programming serial numbers or other data for permanent storage.<br>
The OTP area leaves the factory in an unwritten state (all bits are 1s). Programming or partial-page programming enables the user to program only 0 bits in the OTP area. The OTP area cannot be erased, whether it is protected or not. Protecting the OTP area prevents further programming of that area.
Micron provides a unique way to program and verify data before permanently protecting it and preventing future changes. The OTP area is only accessible while in OTP operation mode. To set the device to OTP operation mode, issue ["OTP_Mode_On_v1"](https://github.com/JuliProg/Wiki/wiki/OTP-memory-area-operations#otp_mode_on_v1) command.<br>
When the device is in OTP operation mode, all subsequent PAGE READ (00h-30h) and PROGRAM PAGE (80h-10h) commands are applied to the OTP area. The OTP area is assigned to page addresses 02h-1Fh.<br>
To exit OTP operation or protect mode, issue ["OTP_Mode_Off_v1"](https://github.com/JuliProg/Wiki/wiki/OTP-memory-area-operations#otp_mode_off_v1) command.

### **Usage:**  (For example [MT29F1G08ABADA](https://github.com/JuliProg/MT29F1G08ABADA))

         myChip.registers.Add(                     // Add a new register to the list of chip registers (Use OTP memory area as register)

                "OTP memory area").                // Give him a name (any)

                Size(63360).                       // Specify the size of the OTP memory area in bytes (how many bytes you need to programm or read from 
                                                   // it) . For MT29F1G08ABADA 30*2112 = 63360

                Operations("OTP_Mode_On_v1").      // Add operations to work with this area from 
                                                   // https://github.com/JuliProg/Wiki/wiki/OTP-memory-area-operations

                Operations("OTP_Mode_Off_v1");     // https://github.com/JuliProg/Wiki/wiki/OTP-memory-area-operations#otp_mode_off_v1