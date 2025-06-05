# Hardware Configuration
Running bluetooth on the STM32WB requires that you load a pre-compiled binary onto the chip.  Loading this binary requires the firmware update service (FUS) binary to be loaded first. https://github.com/STMicroelectronics/STM32CubeWB/tree/master/Projects/STM32WB_Copro_Wireless_Binaries/STM32WB5x


 1) get firmware update start address
 
 fus address:  0x080EC000
 ble stack address: 0x080CE000 (hm, the tool autoset 0x080D0000)
  
 2) flash updated FUS https://github.com/STMicroelectronics/STM32CubeWB/blob/master/Projects/STM32WB_Copro_Wireless_Binaries/STM32WB5x/stm32wb5x_FUS_fw.bin
 
 3) flash the full ble stack https://github.com/STMicroelectronics/STM32CubeWB/blob/master/Projects/STM32WB_Copro_Wireless_Binaries/STM32WB5x/stm32wb5x_BLE_Stack_full_fw.bin

# FUOTA (Fast Firmware Update Over the Air)
An application called BLE_Ota is loaded into the devices memory at address 0x0800_0000.  This utility was ported from the official STM repo and now lives [here](https://github.com/jamesoncollins/STM32CubeWB/tree/master/Projects/P-NUCLEO-WB55.Nucleo/Applications/BLE/BLE_Ota).

The primary user application (gauge_driver.bin/hex/elf) is loaded at 0x0800_7000.  The gauge driver application has been configured to match the requirements for the [STM BlueST Protocol](https://community.st.com/t5/stm32-mcus-wireless/ble-ota-software-options/td-p/723034) and has been configured with a "Reboot" characteristic.  This allows it to be detected by the 'ST BLE Sensor' android app as a FUOTA-capable device.  This process can load any firmware that has been configured to load at address 0x0800_7000.  If the firmware you load continues to expose a "reboot" characteristic then you can repeatedly load new firmware over the air.

![image](https://github.com/user-attachments/assets/101d36b0-c72a-4744-8718-570fb839a831)
![image](https://github.com/user-attachments/assets/196f63f7-ca12-4910-b475-71c18776a5af)
![image](https://github.com/user-attachments/assets/97397c0b-b9fa-4aee-9218-fb7d08df8d84)


# Live Monitoring

As of... right now... the board will export some data over bluetooth (like ECU data).  I have made a proof-of-concept android app to display some of this data available [here](https://github.com/jamesoncollins/ble-starter-android)

![image](https://github.com/user-attachments/assets/ab3510f2-4148-4313-8b78-685919e22bdc)

A proof-of-concept android 