**Observe that using the ESP8266 WIFI module with Ardumower is EXPERIMENTAL**

# Step 1: Required Hardware Changes

![HW Changes](https://github.com/FredericG-BE/ardumower/blob/esp8266/ESP8266/doc/HWChanges.jpg)

## Step 1a: Mandatory change: Ability to pull GPIO0 Low 
On order to update the ESP8266 firmware, the device needs to be kept in its bootloader. By holding GIO0 low when the device is powered, the bootloader will not start any firmware from flash and wait for new firmware to be flashed.
On my board (I don't use the official PCB (yet)), adding a jumper to pull GPIO0 to ground was trivial. Perhaps somebody can describe how it can best be done on the PCB. Alternatively, perhaps a jumper could be soldered directly on the ESP8266 PCB as the Ardumower PCB does not connect the GPIO pins.

## Step 1b: Optional Change: A LED on GPIO2
By adding a LED, it is easy to see the state of the ESP8266 firmware: connecting to the WIFI Access Point, Connected, PFOD connected, ...  Also here, perhaps a LED and resistor could be added directly to the ESP8266 PCB. Observe that the GIO bins can only source 12mA. I used a 220 Ohm resistor, which will result in about 6 mA. 


# Step 2: Get ESP8266 branch on FredericG/ardumower
[https://github.com/FredericG-BE/ardumower/tree/esp8266](https://github.com/FredericG-BE/ardumower/tree/esp8266)
The current code is based on the official Ardumower 1.0.4a release.

# Step 3: Optional: Build ESP8266 Firmware (ESP8266SerialWifiBridge)
For convenience, the latest compiled version of the firmware is available in ESP8266/ESP8266SerialWifiBridge/bin
However, if you like, you can modify/build the new ESP8266 Firmware by following the steps described here [ESP8266/Arduino Project](https://github.com/esp8266/Arduino) and compile the ESP8266/ESP8266SerialWifiBridge/ESP8266SerialWifiBridge.ino. 
**In addition, the size of the the UART RX buffer needs to be increased.** For this, the installed libraries need to be modified. Modify "#define SERIAL_RX_BUFFER_SIZE 256" to "#define SERIAL_RX_BUFFER_SIZE 1024" in the HardwareSerial.h file. On my system this file was installed C:\Users\fgoddeeris\AppData\Roaming\Arduino15\packages\esp8266\hardware\esp8266\1.6.4-673-g8cd3697\cores\esp8266


# Step 4: Flash ESP8266 Firmware

## Step 4a: Load the passthroughTool on the Arduino
With the regular Arduino IDE, flash the ESP8266/passthroughTool/passthroughTool.ino in the Arduino. This simple code will forward all data received on its Console to the ESP8266 and the other way around. In this way your PC is virtually connected to the ESP8266, through the Arduino. This simple approach however does not seem to work will all ESP8266 flash tools, I don't know why yet. (For example, flashing with the Adruino/ESP8266 environment as mentioned above does not work through the passthrough)

## Step 4b: Flash the EPS8266 firmware
There seems to be a bunch of different tools to flash the ESP8266. I had success with this old XTCON tool: [ESP Flasher tool](https://developer.mbed.org/media/uploads/sschocke/esp_flasher.zip). Not the most fancy, but it seems to work with the passthrough approach. In the future we might find something more fancy that also works also on other platforms.
Install the jumper to pull down GPIO0 and cycle the power. The EPS8266 bootloader should now be active. 
Start the XTCOM_UTIL.exe. Select Tools>ConfigDevice and select your COM port (below COM6 :( ) and select 115200 baud. Press "Open" and "Connect". 
![Connected](https://github.com/FredericG-BE/ardumower/blob/esp8266/ESP8266/doc/XTCOM_connected.jpg)

Now, select API TEST > Flash Image Download. As image path, select ESP8266SerialWifiBridge.cpp_00000.bin and press "Download".
![Connected](https://github.com/FredericG-BE/ardumower/blob/esp8266/ESP8266/doc/XTCOM_flash.jpg)

Close the flash tool, cycle the power again, start the tool again, connect again and this time flash ESP8266SerialWifiBridge.cpp_10000.bin and change the "Program Address Offset" to 0x10000.

After both files are flashed, the bootloader should now have started the new firmware and the LED on GPIO2 (if you installed one) should blink fast. This means that the new firmware is running and that it is waiting to be configured :)

## Step 4c: Optional: check the new Firmware works fine and connects to your WIFI Access Point.
With the passthrough-code still running on your Arduino, open the serial monitor @115200 baud.
The ESP8266SerialWifiBridge is waiting for its configuration-string (indicated by fast (5Hz) blinking LED). In the serial console we can now enter the configuration string. Later this string will be sent to the ESP8266SerialWifiBridge by the Ardumower code.
When we just send an empty message, the ESP8266SerialWifiBridge should complain that it expects something starting with "config:"

```[WSB] ERR: Expected "config:..."```

The format of the config string is explained [below](https://github.com/FredericG-BE/ardumower/wiki/Using-ESP8266-WIFI-module-on-Ardumower#the-esp8266serialwifibridge-config-string-explained)
In the example below I sent: "config:wifi3,wifi3password,,," 

```
[WSB] OK
[WSB] Configuration parameters:
[WSB]    SSID = "wifi3"
[WSB]    Password = "wifi3password"
[WSB]    IPAddress = ""
[WSB]    Gateway = ""
[WSB]    Subnet = ""
[WSB] Connecting ...0
[WSB] Connecting ...1
[WSB] Connecting ...2
[WSB] Connecting ...3
[WSB] Connecting ...4
[WSB] Connecting ...5
[WSB] Connecting ...6
[WSB] Connecting ...7
[WSB] CONNECTED!  IP address: 192.168.0.122
``` 

While connecting the LED blinks slowly; once connected to the AccessPoint, the LED will be solid.
Once connected, the ESP8266SerialWifiBridge will accept a TCP connection on port 8080 and forward that to the serial port. Let's try to connect with PFOD...

```
[WSB] Client Connected
{.}
[WSB] Client Disconnected
```
You can seen pfod connected, sent "{.}" and disconnected as it did not get any reply. If you are quick enough you can reply by typing something like "{.Hello}" PFOD will be happy, display "Hello" and stay connected :)

While a client is connected, the LED is solid with short interruptions.


# Step 5: Load Ardumower code that supports the ESP8266
Flash the ardumower/ardumower.ino in the Arduino (from my branch, see step 2)

Take care:
* The configured console baudrate is 115200 bps, not the usal 19200 bps
* I commented out ```imu.init(pinBuzzer)``` because I don't have an IMU and the init-function seems to freeze
* Bluetooth should still work but I did not test that


# Step 6: Configure Ardumower for your ESP8266
In the console, the 2 menu items that where consecrated to Bluetooth are now hidden under a "communications menu"

```
 MAIN MENU:
1=test motors
2=test odometry
3=communications menu   <=============
5=calibrate IMU acc next side
6=calibrate IMU com start/stop
7=delete IMU calib
8=ADC calib (perimeter sender, charger must be off)
9=save user settings
l=load factory settings
x=read settings
e=delete all errors
0=exit
```

This communications menu has 2 faces, depending is WIFI or Bluetooth is in use. Each time there is an option to change the communication method. By default Bluetooth is enabled and you will get the Bluetooth menu:

```
COMMUNICATIONS MENU Bluetooth:
 1=Select other communication method
 2=setup BT module config (quick baudscan/recommended)
 3=setup BT module config (extensive baudscan)
 0=Main Menu
```

Select '1':

```
Select communication method
 1=Bluetooth
 2=Wifi
```

Select '2'. When the communications menu is now selected one gets the WIFI communications menu:

```
COMMUNICATIONS MENU WIFI:
 Current Config: ""
 1=Select other communication method
 2=configure
 3=passthrough
 0=Main Menu
```

The configuration is currently empty. Select '2' and enter the configuration string; see [below](https://github.com/FredericG-BE/ardumower/wiki/Using-ESP8266-WIFI-module-on-Ardumower#the-esp8266serialwifibridge-config-string-explained) for details on the configuration string.

```
COMMUNICATIONS MENU WIFI:
 Current Config: "config:wifi3,wifi3password,192.168.0.10,192.168.0.1,255.255.255.0"
 1=Select other communication method
 2=configure
 3=passthrough
 0=Main Menu
```

Save the user settings and restart the board. At startup the Adrduino will send the configuration string to the WIFI module (fast LED flashes stop) and the WIFI module should connect (slow LED flashes) to the configured Access Point. Once connected, which typically only takes a few seconds, the LED should go solid.

Now you can connect via pfod. Once pfod has established a TCP connection the LED is solid with short interruptions. 


# The ESP8266SerialWifiBridge config string explained
The format is this:

```
config:SSID,password,localIP,gateway,mask
```

SSID: The name of the WIFI Access Point to connect to.

password: The password for connecting the the WIFI Access Point

The last 3 parameters can be empty, in which case the Adrumower will receive an IP address via DHCP. A DHCP address is annoying as it might vary over time. One option is to configure your router to recognize the Adrumower (via its MAC address) and configure a fixed IP address to it. Only more advances routers allow to do this. Another option is to provide the localIP, gateway and mask options. For example:

```
config:wifi3,wifi3password,192.168.0.10,192.168.0.1,255.255.255.0
```
