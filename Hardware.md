# Model M1 and M2

Model [M1] is a mouse trap, and [M2] is a rat trap. 

![image-m1](https://user-images.githubusercontent.com/12134766/154821513-3cd6d205-c66e-4b72-b2b5-b707622dfccb.png)
![image-m2](https://user-images.githubusercontent.com/12134766/154821487-3482652a-6988-41a4-b38a-582fcd992408.png)


Controller board of M1 (mouse) and M2 (rat) seems to be the same or very similar. These boards exists in different versions using different micro controllers. The first versions uses a STMicroelectronics microcontroller with a separate Atmel network micro controller. The second version uses the common low cost Espressif [esp8266ex] microcontroller with embedded Wifi. Both boards is identified as WEMT by the VictorPest Cloud API, but it seems like the first version has firmware 1 and the second has firmware 2. The second version does not report temperature.

## First version

- Micro controller: STMicroelectronics [STM32L071CZ] Arm Cortex-M0+ 32-bit RISC core - price about $ 4.5
- Network micro controller: Atmel (now Microchip) [ATWINC1510]-MR210PB SPI to Wi-Fi module with 8Mb Flash. Price about $8
- References FCC [2ADHKATWINC1510] for the network microcontroller
- Reports temperature
- Reported by API with board_type WEMT and firmware_version 1.*
- Cloud API reporting: Every catch, when the unit is switched on, and at least about every 24 h. 

Micro controllers of this version costs about $12.5. About 8 times the price of the micro controller in the second version.


## Second version
- Micro controller with Wifi: Espressif [esp8266ex] - price about $1.6
- FCC [SNA-M1] and [SNA-M2]
- Does **not** report temperature
- Reported by API with board_type WEMT and firmware_version 2.*
- Cloud API reporting: Every catch. Does not report every time switched on. Scheduled report is xxx?

The second versions uses the very common Espressif [esp8266ex] micro controller with embedded wifi. This microcontroller has a very low unit price of about $1.6. 


# List of known traps versions

Please update the list if you have an unlisted trap or different firmware or serial prefix. You can find some of the details (trap_type, trap_type_verbose, board_type and firmware_version) by going to device info and downloading diagnostics. Branded model is the name printed on your trap. You can find the serial number in the app. You do not have to provide the full serial number. Just fill inn ??? if you don't know.


| branded model | trap type | board type | firmware | serial | temperature |
|---|---|---|---|---|---|
| [M1] | 2 (Mouse Trap) | WEMT | 1.3.2 | WM18XXXXXXXXXXX | yes |
| [M1] | 2 (Mouse Trap) | WEMT | 2.0.17 | WM21XXXXXXXXXXX | no |


[M1]: https://www.victorpest.com/smart-kill-electronic-mouse-trap-m1
[M2]: https://www.victorpest.com/smart-kill-electronic-rat-trap-m2

[SNA-M1]: https://fcc.report/FCC-ID/SNA-M1
[SNA-M2]: https://fcc.report/FCC-ID/SNA-M2
[FCC-Woodstream]: https://fcc.report/company/Woodstream-Corp
[2ADHKATWINC1510]: https://fcc.report/FCC-ID/2ADHKATWINC1510

[esp8266ex]: https://www.espressif.com/en/products/socs/esp8266
[STM32L071CZ]: https://www.st.com/en/microcontrollers-microprocessors/stm32l071cz.html
[ATWINC1510]: https://www.microchip.com/en-us/product/ATWINC1510

