## The problem

Some devices disconnect and do not reconnect by themselves (hung up). This can be very dangerous in a remote unattended system, especially in the case of routers or gateways.

A possible solution is to use a relay that momentarily interrupts the power supply to the device: on the restart, usually, the device should connect.

The relay command must be provided by a watchdog, which triggers it when the device has been disconnected for too long. Let's limit ourselves to devices with USB power supply (5 V), we still have various options.
 
![](https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/schema01.png?raw=true)


<table><tr><td>
<img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/UPS01.png?raw=true" style="width:80px;height:80px;"></img>
</td><td>

<b>5V Battery Boost Module</b>  Uninterruptible Power Supply (optional UPS) see <a href="https://www.aliexpress.com/item/1005005714617230.html">seller</a>
 <li> Charge and discharge at the same time.
 <li> output: 5V, 1000 mA max.
 <li> 18650 Battery 3.7 V, 2000 / 3000 mAh
 </td></tr></table>

A) use a Tuya relay, with the control logic implemented via share in tuyaDAEMON:

<table><tr><td>
<img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/switch-1CH.jpg?raw=true" style="width:100px;height:100px;" ></img>
</td><td>

Example, see <a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/switch-1CH/device_switch-1CH.pdf">info</a> - €10.43 <br>

PROS:

<li> Quick, the device is ready to use in tuyaDEAMON.
<li> Whatcdog logic implemented in tyaDEAMON using share: Different logic can be used in the various cases
</td></tr></table><br>

_I already use this relay as tuyaTRIGGER (see [here](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaTRIGGER#implementation)) so the relay is free and still available for this application._

B) use a custom ESP01 relay, programming it to use MQTT (or REST) via WIFI. In this case, the logic can be hardwired into the firmware, simplifying interventions in tuyaDEAMON.

<table><tr><td>
<img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/ESP01_relay.jpg?raw=true" style="width:100px;height:100px;"></img>
</td><td>

Example, see <a href="https://www.aliexpress.com/item/1005002827818788.html">seller</a> - €1,73

PROS:
 <li> Smaller and cheaper than solution A.
 <li> Easy firmware programmation via Arduino IDE and an 'ESP' program board.
 <li> In tuyaDEAMON requires a MQTT adapter, like <a href="https://github.com/msillano/tuyaDAEMON/wiki/custom-device--MQTT-'Ozone_PDMtimer'-case-study">this</a>. 
 <li> Whatcdog logic implemented in firmware: in tyaDEAMON required only the `_connected` echo.

</td></tr></table>

_I also made this version, because I wanted to use these versatile relays for some time and practice ESP01 programming._
<hr>

## A solution

<hr>

## B solution

### Step 0, preconditions

<table><tr><td>
<img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/WD_fig03.jpg?raw=true" style="width:100px;height:100px;"></img>
</td><td>

<b>ESP-01 ESP-01S Programmer Adapter </b> see <a href="https://www.aliexpress.com/item/1005003396937959.html">seller</a> - €1,06
 <li> Required to program ESP-01 (3.3 V) using USB and Arduino IDE or esptools.
 </td></tr></table>

There are many options to use the ESP-01 (or ESP-01S):
1. Use the native ESP01 firmware (ESP-AT by
[Expressif](https://docs.espressif.com/projects/esp-at/en/release-v2.2.0.0_esp8266/)) and provide an MCU (e.g. Arduino) that sends the required AT commands. In this way, the ESP01 module without modifications is a communication-only device. 
2. Change the firmware of the ESP-01 module to a more flexible solution, for example using the [nodeMCU FW](https://randomnerdtutorials.com/flashing-nodemcu-firmware-on-the-esp8266-using-windows/). Once installed, you can add scripts in 'Lua' (see the [ESPlorer](https://esp8266.ru/esplorer/#download) IDE, also usable with AT) to get the required behavior. 
3. Instead of NodeMCU you can use [ESP_MQTT by Martin-ger](https://github.com/martin-ger/esp_mqtt)
with its script language. Very good solution and I have used it in many projects with Sonoff switches (e.g. see the 'PDM Ozone timer' [alone](https://github.com/msillano/Ozone-coronavirus-sonoff/tree/master/PROJECTS-DIY/timerPDM), 
and the [tuyaDEAMON integration](https://github.com/msillano/tuyaDAEMON/wiki/custom-device--MQTT-'Ozone_PDMtimer'-case-study)). 
The ESP_MQTT binaries are provided by Martin-ger, so you only need to flash it with [esptools](https://github.com/martin-ger/esp_mqtt#building-and-flashing).
4. A fairly quick solution consists in selecting and assembling modules ready to obtain the required behavior. This is how the _Tuya development_ environment works, but [Tasmota](https://tasmota.github.io/docs/) and [ESPeasy](https://espeasy.readthedocs.io/en/latest/) also use this philosophy. Caveat: It takes some initial effort to get used to these solutions.
5. The most powerful and flexible solution is certainly the 'classic' one: create your own firmware in 'c' with [Arduino IDE](https://www.arduino.cc/) (or [PlataformIO](https://platformio.org/)). It guarantees that if something can be done with ESP01, you can achieve it. It also allows you to better exploit memory limits (500K or 1M) by inserting only the required functions and optimizing the code. While some programming background is required, the many examples and libraries available can help.

 Tool/Firmware | Pros | Cons
-- | -- | --
Arduino IDE | Easy to use, beginner-friendly |The more open and customizable:  You build firmware in 'c'.
ESPTool | Flash tool, can be used with other ESP8266 boards | You must provide the firmware in binary form.
NodeMCU | Wide range of features and functionality | Not as open-source as other options, Lua meta language.
Tasmota | Open-source, highly customizable | Can be more difficult to learn than other options
ESP_MQTT | Simple to use, specifically designed for MQTT communication | Custom meta-language event-driven.
easyESP | Easy to use for beginners, provides graphical user interface | Not as customizable as other options
MicroPython | Easy to learn and use, based on the Python programming language | Not as many features as other options
ESP-NOW | Simple to use, designed for low-power communication between ESP8266 devices | Not as versatile as other options
ESP-IDF | Provides full control over the ESP8266, designed for advanced users | Can be difficult to learn and use

</div><div _ngcontent-ng-c3719947156="" hide-from-message-actions="" class="table-footer hide-from-message-actions ng-star-inserted" style="display: flex; -webkit-box-pack: end; justify-content: flex-end; -webkit-box-align: center; align-items: center; background-color: var(--bard-color-inverse-on-surface); padding-right: 8px; border-top: 1px solid var(--bard-color-outline-variant);"><button _ngcontent-ng-c3719947156="" mat-button="" class="export-sheets-button-wrapper mdc-button mat-mdc-button gmat-mdc-button-with-prefix mat-unthemed mat-mdc-button-base gmat-mdc-button" mat-ripple-loader-uninitialized="" mat-ripple-loader-class-name="mat-mdc-button-ripple" jslog="184701;track:generic_click,impression;BardVeMetadataKey:[[&quot;r_c4824e39f465e93e&quot;,&quot;c_a0c87da73f1d692&quot;,null,null,null,null,null,null,0]]" style="--mat-mdc-button-persistent-ripple-color: #5f6368; --mat-mdc-button-ripple-color: rgba(95,99,104,0.1); -webkit-font-smoothing: antialiased; font-family: &quot;Google Sans&quot;, Roboto, Arial, sans-serif; font-size: 0.875rem; line-height: inherit; font-weight: 500; letter-spacing: 0.0107143em; text-decoration: var(--mdc-typography-button-text-decoration,none); text-transform: none; position: relative; display: inline-flex; align-items: center; justify-content: center; box-sizing: border-box; min-width: 64px; border: none; outline: none; user-select: none; appearance: none; overflow: visible; vertical-align: middle; background: rgba(0, 0, 0, 0); padding: 0px 8px; height: 40px; border-radius: var(--mdc-text-button-container-shape, var(--mdc-shape-small, 4px)); -webkit-tap-highlight-color: rgba(0, 0, 0, 0); --mdc-text-button-label-text-color: #5f6368; color: var(--mdc-text-button-label-text-color, inherit);"><span class="mat-mdc-button-persistent-ripple mdc-button__ripple" style="border-radius: inherit; inset: 0px; position: absolute; pointer-events: none; height: 40px; overflow: hidden; width: 158px; z-index: 0;"></span><span class="mdc-button__label" style="position: relative; z-index: 1;"><span _ngcontent-ng-c3719947156="" class="export-sheets-button" style="display: flex; -webkit-box-pack: center; justify-content: center; -webkit-box-align: center; align-items: center;"><span _ngcontent-ng-c3719947156="" class="export-sheets-icon" style="padding-top: 5.5px; margin-right: 8px;"><mat-icon _ngcontent-ng-c3719947156="" role="img" class="mat-icon notranslate google-symbols mat-icon-no-color" aria-hidden="true" data-mat-icon-type="font" style="color: var(--mat-icon-color); font-family: &quot;Google Symbols&quot;; font-weight: normal; font-style: normal; font-size: 24px; line-height: 1; letter-spacing: normal; text-transform: none; display: inline-block; white-space: nowrap; overflow-wrap: normal; direction: ltr; font-feature-settings: &quot;liga&quot;; -webkit-font-smoothing: antialiased; user-select: none; background-repeat: no-repeat; fill: currentcolor; height: 24px; width: 24px; overflow: hidden;">drive_spreadsheet</mat-icon></span><span _ngcontent-ng-c3719947156="">Export to Sheets</span></span></span><span class="mat-mdc-focus-indicator" style="position: absolute; inset: 0px;"></span><span class="mat-mdc-button-touch-target" style="position: absolute; top: 20px; height: 48px; left: 0px; right: 0px; transform: translateY(-50%);"></span></button></div></div></table-block></div></div><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

**Install Arduino IDE**
- Download and basic instructions [here](https://support.arduino.cc/hc/en-us/articles/360019833020-Download-and-install-Arduino-IDE).
- In Arduino IDE ( **'File > Preferences'**) add the link below to `Additional Boards Manager URLs`:
'http://arduino.esp8266.com/stable/package_esp8266com_index.json'
- Go to (**'Tools > Boards > Boards Manager'**) and install ESP8266

**Upload the code using Arduino IDE**
<table><tr><td>
<li> Install in Windows, if required, the USB serial <a href="https://github.com/asksensors/CH340G-USB-to-Serial-Adapter-v1.0">CH340 driver</a>.
<li> Connect the serial adapter and ESP01 to your computer USB port, on the Arduino IDE set ( <b>'Tools > Port'</b>).
  <i>In Windows see at <b>'Device manager > Ports (COM and LPT)'</b></i>.
<li> Select `Generic ESP8266 Module` as your board (<b>Tools > Board > Generic ESP8266 Module</b>)
<li> Load the sketch <b>Examples > ESP8266 > Blink</b> for a test.
<li> Hit the upload button. After the LED on ESP01 will blink.
</td><td>
<img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/WD_foto2.jpg?raw=true" width=180></img>
</td></tr></table>

_For more details, you can see [here](https://www.instructables.com/IoT-MCU-Monitoring-Using-the-AskSensors-IoT-Platfo/)_
