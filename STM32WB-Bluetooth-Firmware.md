Running bluetooth on the STM32WB requires that you load a pre-compiled binary onto the chip.  Loading this binary requires the firmware update service (FUS) binary to be loaded first. https://github.com/STMicroelectronics/STM32CubeWB/tree/master/Projects/STM32WB_Copro_Wireless_Binaries/STM32WB5x


 1) get firmware update start address
 
 fus address:  0x080EC000
 ble stack address: 0x080CE000
  
 2) flash updated FUS https://github.com/STMicroelectronics/STM32CubeWB/blob/master/Projects/STM32WB_Copro_Wireless_Binaries/STM32WB5x/stm32wb5x_FUS_fw.bin
 
 3) flash the full ble stack https://github.com/STMicroelectronics/STM32CubeWB/blob/master/Projects/STM32WB_Copro_Wireless_Binaries/STM32WB5x/stm32wb5x_BLE_Stack_full_fw.bin