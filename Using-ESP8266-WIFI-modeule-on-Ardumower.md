**Observe, that at the time of writing, using the ESP8266 WIFI module with Ardumower is EXPERIMENTAL**

# STEP 1: Required Hardware Changes

![HW Changes](https://github.com/FredericG-BE/ardumower/blob/esp8266_2/ESP8266/doc/HWChanges.jpg)

## Mandatory change: Ability to pull GPIO0 Low 
On order to update the ESP8266 firmware, the device needs to be kept in its bootloader. By holding GIO0 when the device is powered, the bootloader will not start any firmware from flash and wait for new firmware to be flashed.
On by board (I don't use the official PCB (yet)), adding a jumper to pull GPIO0 to ground was trivial. Perhaps somebody can describe how it can best be done of the PCB. Alternatively, perhaps a jumper could be soldered directly on the ESP8266 PCB as the Ardumower PCB does not connect the GPIO pins.

## Optional Change: A LED on GPIO1
By adding a LED, it is easy to see the state of the ESP8266 firmware: connecting to the WIFI Access Point, Connected, PFOD connected, ...  Also here perhaps a led and resistor could be added directly to the ESP8266 PCB. Observe that the GIO bins can only source 12mA. I used a 220 Ohm resistor, which will result in about 6 mA. 


# STEP 2: Optional: Build ESP8266 Firmware (ESP8266SerialWifiBridge)
You can modify/build the new ESP8266 Firmware by following the steps described here [ESP8266/Arduino Project](https://github.com/esp8266/Arduino). However, for convenience, the latest compiled version of the firmware is available in ESP8266/ESP8266SerialWifiBridge/bin


# STEP 3: Flash ESP8266 Firmware

## STEP 3a: Load the passthroughTool on the Arduino
With the regular Arduino IDE, flash the ESP8266/passthroughTool/passthroughTool.ino in the Arduino. This simple code will forward all data received on its Console to the ESP8266 and the other way around. In this way your PC is virtually connected to the ESP8266 through the Arduino. This simple approach however does not seem to work will all ESP8266 flash tools, I don't know why yet. (For example, flashing with the Adruino/ESP8266 environment as mentioned above does not work through the passthrough)

## STEP 3b: Flash the EPS8266 firmware
There seems to be a bunch of different tools to flash the ESP8266. I had success with this old XTCON tool: [ESP Flasher tool](https://developer.mbed.org/media/uploads/sschocke/esp_flasher.zip). Not the most fancy, but it seems to work with the passthrough approach. In the future we might find something more fancy that also works also on other platforms.
Install the jumper to pull down GPIO0 and cycle the power. The EPS8266 bootloader should now be active. 
Start the XTCOM_UTIL.exe. Tools>ConfigDevice allows to select your COM port (below COM6 :( ) and select 115200 baud. Press "Open" and "Connect". 
![Connected](https://github.com/FredericG-BE/ardumower/blob/esp8266_2/ESP8266/doc/XTCOM_connected.jpg)

Now, select API TEST > Flash Image Download. As image path, select ESP8266SerialWifiBridge.cpp_00000.bin and press "Download".
![Connected](https://github.com/FredericG-BE/ardumower/blob/esp8266_2/ESP8266/doc/XTCOM_flash.jpg)

Close the flash tool, cycle the power again, start the tool again, connect again and this time flash ESP8266SerialWifiBridge.cpp_10000.bin and change the "Program Address Offset" to 0x10000.

After both files are flashed, the bootloader should have started the new firmware and the LED on GIO2 (if you installed one) should blink fast. This means that the new firmware is running and that it is waiting to be configured :)









