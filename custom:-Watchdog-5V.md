## The problem

Some devices disconnect and do not reconnect by themselves (hung up). In some cases, this is dangerous in an unattended system, especially in the case of gateways.

A possible solution is to use a relay that momentarily interrupts the power supply to the device: when restarted, the device should connect.

The relay command must be provided by a watchdog, which triggers it when the device has been disconnected for too long. Let's limit ourselves to devices with USB power supply (5 V), we still have various options.

A) use a Tuya relay, with the control logic implemented via share in tuyaDAEMON each time:

Example: (see [info](https://github.com/msillano/tuyaDAEMON/blob/main/devices/switch-1CH/device_switch-1CH.pdf) - €10.43)

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/switch-1CH.jpg?raw=true)

PROS:

- Quick, the device is ready
- Flexible: different logic can be used in the various cases

B) use a custom ESP01 relay, programming it to use MQTT (or REST) via WIFI. In this case, the logic can be hardwired into the firmware, simplifying interventions in tuyaDEAMON.

Example; (see [seller](https://www.aliexpress.com/item/1005005089122916.html) - €3.56)

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/ESP01_relay.jpg?raw=true)


PROS:

 - Smaller and cheaper than solution A.
 - Simple to program via Arduino IDE and an 'ESP' program board.

_I chose the (B) solution above all because for some time I wanted to use these versatile relays and practice ESP01 programming._



## Firmware

### Step 0, preconditions



**Install Arduino IDE**

- In Arduino ( **'File > Preferences'**) add the link below to `Additional Boards Manager URLs`:
'http://arduino.esp8266.com/stable/package_esp8266com_index.json'
- Go to (**'Tools > Boards > Boards Manager'**) and install ESP8266

**Upload the code using Arduino IDE**

- Install the USB serial adapter [driver](https://github.com/asksensors/CH340G-USB-to-Serial-Adapter-v1.0).

- Connect the serial adapter and ESP01 to your computer USB port, on Arduino set ( **'Tools > Port'**).
  _In Windows see at **'Device manager > Ports (COM and LPT)'**_.
- Select `Generic ESP8266 Module` as your board (**Tools > Board > Generic ESP8266 Module** )
- Load the sketch "Examples > Blink" for a test.
- Hit the upload button. Wait until the upload is complete. After the LED on ESP01 will blink.

_For more details, you can see [here](https://www.instructables.com/IoT-MCU-Monitoring-Using-the-AskSensors-IoT-Platfo/)_
