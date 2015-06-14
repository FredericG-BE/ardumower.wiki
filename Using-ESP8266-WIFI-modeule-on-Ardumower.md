**Observe, that at the time of writing, using the ESP8266 WIFI module with Ardumower is EXPERIMENTAL**

# STEP 1: Required Hardware Changes

## Mandatory change: Ability to pull GPIO0 Low 
On order to update the ESP8266 firmware, the device needs to be kept in its bootloader. By holding GIO0 when the device is powered, the bootloader will not start any firmware from flash and wait for new firmware to be flashed.
On by board (I don't use the official PCB (yet)), adding a jumper to pull GPIO0 to ground was trivial. Perhaps somebody can describe how it can best be done of the PCB. Alternatively, perhaps a jumper could be soldered directly on the ESP8266 PCB as the Ardumower PCB does not connect the GPIO pins.

## Optional: A LED on GPIO1
By adding a LED, it is easy to see the state of the ESP8266 firmware: connecting to the WIFI Access Point, Connected, PFOD connected, ...  Also here perhaps a led and resistor could be added directly to the ESP8266 PCB. Observe that the GIO bins can only source 12mA. I used a 220 Ohm resistor, which will result in about 6 mA. 







