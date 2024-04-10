One of the problems encountered in IOT applications is the limited number of possible WiFi connections: this number depends on the router-AP used.

_For example, a budget router with a single-core processor and two antennas may only be able to handle up to 10 devices at the same time. In comparison, a more expensive router with a dual-core processor and four antennas may be able to handle up to 25 devices._ The use of extenders does not increase the number of devices, it only extends the coverage.

As the network grows, you can change the router with a more performing one, or use a second router, splitting the WiFi network in two: In SmartLife it is necessary to define a new home, and probably 2 instances of tuyaDAEMON are needed (even on the same server).

Help can be provided by **gateways**: each gateway occupies only one WiFi slot and can manage many devices. Furthermore, the 'mesh' feature, since **ZigBee 3.0** (2015) and **Bluetooth 5.0** (2017), allows for more extension of the network.

Tuya can use the following protocols to connect devices:

0. Wi-Fi
1. Bluetooth low energy
2. Zigbee
3. Bluetooth mesh

| Feature |Zigbee 3.0 Gateway | Bluetooth Gateway| SIGMesh Gateway|
|---|---|---|---|
|Range	|Up to 100 meters|Up to 10 meters|Up to 100 meters|		
|Power consumption|Low|Low|Low|
|Max devices| 64000| 100 | 	32000|
|Data rate|250 kbps|2 Mbps|1 Mbps	|
|link reliability| high|medium|high|
|Security|AES-128 encryption|128-bit encryption|	128-bit encryption|		
|Cost	|Medium	|Low	|Medium	|	
|Ease of use|	Medium|	Low|	Medium|

The use of gateways with tuyaDEMON has another beneficial effect: 
 - A WiFi low-power sensor, not accessible with [tuyapi](https://github.com/codetheweb/tuyapi#-notes) because it is not always connected to the WiFi network, can be handled by tuyaDEMON only via [TRIGGER](https://github.com/msillano/tuyaDAEMON/wiki/60.-tuyaTRIGGER-info#old-triggers-map) or via [OpenAPI](https://github.com/msillano/tuyaDAEMON/tree/main/Tuya_cloud_API). 
 - Replacing such a sensor with the ZigBee/BLE version, the sensor can behave as a standard subdevice (or _virtual device_), as the gateways are permanently connected to the WiFi, and we can use tuyapi.

There are also Tuya **IR gateways**, which can control IR devices, such as TVs, air conditioners, stereos, etc... This can be useful if you want to handle these devices with your voice or automation or tuyaDAEMON. They must be present in every room where there are devices to control.

_These are the premises and the positive aspects. But we are in the variegated Tuya universe, where exceptions and quirks are the norm. By now I've accumulated some experience with gateways and tuyaDEAMON. Therefore I can try to make the point, by gathering specific information here that I hope will be useful to other users._

## Gateway and tuyaDEAMON

In tuyaDEAMON, the gateways are added on `global.alldevices` as _real devices_. Example:
````
		{
			"id": "**masked**",
			"name": "Zigbee Gateway",
                        "device": "ZigBee_Gateway_G01",
                        "capability": ["NONE"]
 			"power": "USB"
		},
````
- In general, gateways don't have accessible DPs and produce very little data of their own, only about status (PUSH). They are limited to a bridging function. But there are exceptions.
- Like any _real device_ a gateway requires a dedicated `tuya-smart-device` node in the 'CORE_devices' flow.
- On `global.alldevices` the `"capability": ["NONE"]` precludes any `SET` or `GET` directed to the gateway, while the control over the admissible operations for each subdevice is in the definition of the single _virtual device_.
- In gateway devices, the word 'gateway' (or 'Gateway')[MUST be present](https://github.com/msillano/tuyaDAEMON/tree/main/tuyaDEAMON.things) in 'name' or 'TuyaName' (e.g. 'multi_gateway', 'Zbee Gateway'). 

## Sensor and tuyaDEAMON

In tuyaDEAMON, the Sensors are added on `global.alldevices` as _virtual devices_. Example:
````
        {
            "name": "Temperature 1",
            "device": "Temperature_Humidity_Sensor",
            "cid": "**MASKED**",
            "gateway": "**MASKED**",
            "capability": [
                "NONE"
            ],
            "dps": [
                {
                    "dp": 101,
                    "name": "humidity",
                    "capability": "PUSH"
                },
                {
                    "dp": 103,
                    "name": "temperature",
                    "capability": "PUSH"
                }
            ]
        },
````
- _This is a simple sensor, the only capability is to push data, a common behavior in sensors. But you can find subdevices with many capabilities and DPs, as an example see 'TRV_Thermostatic_Radiator_Valve' later_.
- _The `cid` identifies the `virtual device` (or subdevice) while the `gateway` identifies the Zigbee or Bluetooth hub associated. Both data can be found using [`tuyapi wizard` tool](https://github.com/msillano/tuyaDAEMON/wiki/50.-Howto:-add-a-new-device-to-tuyaDAEMON#1-preconditions)_.

In tuyaDAEMON all the user commands are directed to the virtual device, with the standard format:
````
      payload {
         "remote": undefined|`server-name`,                      
         "device": undefined|`dev-name`|`cid`|`id`,      
         "property": undefined|`dp-name`|`pseudoDP`|`dp`,
         "value": undefined|`any`|`accepted-value` 
          }   
````
_notes: For details see [tuyaDAEMON commands](https://github.com/msillano/tuyaDAEMON/wiki/30.-tuyaDAEMON-as-event-processor#standard-tuyadaemon-command). For _remote instances_ info see [here](https://github.com/msillano/tuyaDAEMON/wiki/20.-ver.-2.0--milestones#net-extensions).  For `pseudoDP` list see [here](https://github.com/msillano/tuyaDAEMON/wiki/20.-ver.-2.0--milestones#pseudodp)_.

At the low level, the subdevices can be accessed by sending messages like these to the 'tuya-smart-device' gateway node (see [TuyAPI doc](https://codetheweb.github.io/tuyapi/index.html#tuyadevice)):
````
SET example:
                   {
                  "payload": {
                     "cid": "**MASKED**",        
                     "dps": "used-DP",
                     "set": num-Value|"str-Value"                                  
                   } }

GET example:
                   {
                  "payload": {
                     "cid": "**MASKED**",        
                     "operation": "GET",
                     "dps": "used-DP"
                   } }

SCHEMA example:
                   {
                  "payload": {
                     "cid": "**MASKED**",        
                     "operation": "GET",
                     "schema": true
                   } }


````
See also node-red, 'CORE' flow, node input 'low_level_IN'-Description.

## ZigBee
- [ZigBee](https://it.wikipedia.org/wiki/ZigBee) is a wireless personal area network (WPAN) technology that operates in the 2.4 GHz frequency band.
- ZigBee mesh networks are self-healing and self-organizing. This means that if a node in the network fails, the network can automatically reroute messages around the failed node.

![ZigBee net](https://github.com/msillano/tuyaDAEMON/blob/main/pics/trasferimento.jpg?raw=true)

|Device Type | Feature|
|-- | --|
|Zigbee Gateway | * Sets up the network * Assigns addresses to devices * Routes messages between devices * Only one per network|
|Zigbee Router | * Forwards messages between devices * Can also act as an end device * Not required to route messages|
|Zigbee End Device | * Receives and sends messages to the Zigbee coordinator or router * Does not route messages between devices|

- ZigBee devices are designed to operate on a very low power budget. This makes them ideal for battery-powered applications.

_References_:
- ZigBee tools: [Zigbee2MQTT](https://www.zigbee2mqtt.io/), ZigbeeView, Zigbee Light Link Tool, Zigbee Visualizer.
- [Improve network range and stability](https://www.zigbee2mqtt.io/advanced/zigbee/02_improve_network_range_and_stability.html)

---
### Some known Zigbee Gateways

<table>
<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_ZigBee_Gateway_1.png?raw=true')
</td><td> <b>ZigBee gateway</b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/ZigBee_Gateway_G01/device_ZigBee_Gateway_G01.pdf">info here.</a><br>
<I>note: Very robust device, 2 years of trouble-free operation, covers a whole 3-room apartment by itself (90 sqm, 10+ devices)</I>
</td></tr>

<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_multi_gateway02.png?raw=true')
</td><td> <b>Multifunction (ZigBee, BLE) gateway</b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/Multifunction_Gateway02/device_multi_gateway02.pdf">info here.</a><br>
<I>note: Good</I>
</td></tr>

<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_Multifunction_Gateway.png?raw=true')
</td><td> <b>Multifunction (ZigBee, BLE, IR) gateway</b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/Multifunction_Gateway/device_Multifunction_Gateway.pdf">info here.</a><br>
<I>This gateway sends a special message at startup (I did not find how to force it) see <a  href="https://github.com/vinodsr/node-red-contrib-tuya-smart-device/issues/117">ISSUE#117</a> and the node 'format DPS' in 'CORE_devices' flow.</I><br>
<I>note: Untrusted device: hangup often (3-10 times/day)</I>
</td></tr>
</table>

- To overcome this _gateway hangup_, I use a _watchdog_, which cuts off the gateway's power for a short time, causing the restart of the gateway (see [here](https://github.com/msillano/tuyaDEAMON-applications/wiki/note-5:-Watchdog-for-IOT)).

<hr>

### Some known Zigbee Sensors

<table >
<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_ZigBee_3_Gang.jpg?raw=true'>
</td><td> <b>ZigBee 3 Gang</b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/ZigBee_3_Gang/device_ZigBee_3_Gang.pdf">info here</a>. (Use example <a href="">here:Step 3</a>),<br>
<li><I>Used as remote to start Tuya automation, any button gives 3 distinct commands (single, double, long press)</I>
<li><I>In tuyaDAEMON, user actions are PUSHED, and also SET works, but it does not fire the automation (useless: TRIGGER required)</I>
</td></tr>

<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_Temperature_Humidity_Sensor.jpg?raw=true'>
</td><td> <b>Temperature Humidity Sensor</b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/Temperature_Humidity_Sensor/device_Temperature_Humidity_Sensor.pdf">info here.</a><br>
<li><I>Not Tuya logo, but works very well. Sensitivity +/-1. Lacks battery (CR2032) status data: life more than one year.</I>
<li><I>In tuyaDAEMON, data is PUSHED at any change. </I>
</td></tr>

<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_Temperature_Humidity_Sensor_2.jpg?raw=true')
</td><td> <b>Temperature Humidity Sensor 2</b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/Temperature_Humidity_Sensor_2/device_Temperature_Humidity_Sensor_2.pdf">info here.</a><br>
<li><I>Sensitivity +/-0.1, battery SOC (2xAAA)</I>
<li><I>In tuyaDAEMON good, complete RO access: GET, SCHEMA</I>
</td></tr>

<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_TRV_Thermostatic_Radiator_Valve.jpg?raw=true'>
</td><td> <b>TRV Thermostatic Radiator Valve</b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/TRV_Thermostatic_Radiator_Valve/device_TRV_Thermostatic_Radiator_Valve.pdf">info here.</a><br>
<li><I>Very good device, battery Alarm (2xAA), life one year.</I>
<li><I>In tuyaDAEMON, rich access: 10+ Write parameter, 20+ PUSH data</I>
<img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/termo01.png?raw=true">
</td></tr>
</table>

note: many non-Tuya ZigBee devices can be associated with a ZigBee-Tuya Hub. I use the following:

<table>
<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_Temperature_Humidity_Sensor.jpg?raw=true'>
</td><td> <b>Aqara intelligent air pressure temperature sensor humidity </b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/Temperature_Humidity_Sensor/device_Temperature_Humidity_Sensor.pdf">info here.</a><br>
<li><I>Very small device, battery life two years.</I>
<li><I>For <b> Xiaomi Mijia Homekit</b> app. With <b>smartLife</b> pushes temperature, humidity
20'-3h interval (no pressure)</I>
</td></tr>
</table>


## Bluetooth and BLE

- [Bluetooth Low Energy (BLE)](https://it.wikipedia.org/wiki/Bluetooth_Low_Energy) was first introduced by the [Special Interest Group (Bluetooth SIG)](https://en.wikipedia.org/wiki/Bluetooth_Special_Interest_Group) in 2009. It was fully integrated into Bluetooth 4.0 in early 2010. BLE was designed for smart connectivity systems with low power requirements.

- However, BLE networks were initially limited in their capabilities. BLE only allowed for one-to-one communication, and simple devices (such as beacons) within a network could only communicate through the central hub.

- The release of the Bluetooth mesh networking standard in 2017 was a game-changer. The Mesh Profile specification, added to Bluetooth 5.0, allows for many-to-many communication.

_SIGMesh uses a routing protocol to ensure that messages reach their destination, even if there are obstacles or interference. BLE mesh, on the other hand, uses a flooding protocol, meaning messages are broadcast to all nodes in the network. This can be less efficient, but it is also simpler to implement._

- BLE is a separate protocol from Bluetooth Classic. The two protocols are not compatible. BLE is designed for applications that require ultra-low power but do not require the transmission of large amounts of data.

<img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/blenet.png?raw=true"  width="400px">

|Device Type | Feature|
|-- | --|
|Provisioner | Sets up the mesh network and adds new nodes to it.|
|Root node | Central node in the mesh network. Routes messages between all the other nodes. |
|Relay node | Extends the range of the mesh network by relaying messages between nodes.|
|LPN | Designed to minimize power consumption. Only wakes up to receive messages and then goes back to sleep.|
|Friend node | Extends the range of LPNs. Acts as a bridge between LPNs and other nodes in the network.|

_Personally I have always had many difficulties with Tuya and BLE (and Bluetooth): unreliable connections and disappointing results, very little data captured by tuyaDAEMON._

_References_:
- SIGMesh tools: [Zigbee2MQTT](https://www.zigbee2mqtt.io/)(supports SIGMesh), ZigbeeView, Zigbee2Home Assistant.
- [Getting Started with Bluetooth Mesh](https://www.infineon.com/dgdl/Infineon-AN227069_Getting_Started_with_Bluetooth_Mesh-ApplicationNotes-v02_00-EN.pdf?fileId=8ac78c8c7cdc391c017d0d36a46266b3).

<hr>

### Some known BLE and Bluetooth Gateways

<table>
<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_BLE_Gateway.jpg?raw=true')
</td><td> <b>BLE gateway</b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/BLE_Gateway/device_BLE_Gateway.pdf">info here.</a><br>
<I>This gateway sends a special message at startup (I did not find how to force it) see <a  href="https://github.com/vinodsr/node-red-contrib-tuya-smart-device/issues/129">ISSUE#129</a> and the node 'format DPS' in 'CORE_devices' flow.</I><br>
<I>note: Often disconnects from devices, sometimes from Tuya</I>
</td></tr>

<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_multi_gateway02.png?raw=true')
</td><td> <b>Multifunction (ZigBee, BLE) gateway</b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/Multifunction_Gateway02/device_multi_gateway02.pdf">info here.</a><br>
<br>
<I>note: On tuyaDAEMON exposes two status DPs.</I>
</td></tr>

<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_Multifunction_Gateway.png?raw=true'>
</td><td>
 <b>Multifunction (ZigBee, BLE, IR) gateway</b>
<a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/Multifunction_Gateway/device_Multifunction_Gateway.pdf">info here.</a><br>
<I>This gateway sends a special message at startup (I did not find how to force it) see <a  href="https://github.com/vinodsr/node-red-contrib-tuya-smart-device/issues/117">ISSUE#117</a> and the node 'format DPS' in 'CORE_devices' flow.</I><br>
<I>note: Untrusted device: hangup often (some times/day)</I>
</td></tr>
</table>

<hr>


## The strange case of the soil probes


I have designed both [watering systems](https://github.com/msillano/tuyaDAEMON/wiki/derived-device-'watering_sys':-case-study) and [timers for hydroponics](https://github.com/msillano/Sonoff-ebb-and-flow). In both cases, soil moisture and nutrient level measurements are very useful. Thus began my hallucinatory journey into soil probes.

<table>
<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_mi_flora.jpg?raw=true'>
</td><td>
 <b>Xiaomi <a href="https://www.aliexpress.com/item/1005004631626483.html">Mi Flora plant sensor</a></b> Bluetooth 4.1 BLE, battery CR2032 <br>
Nutrient, soil moisture, temperature, and light detection,<br>
In apps  "Flower Care" or "Mi Home" (Xiaomi) functioning is perfect. <br>
</td></tr>
</table>

- For the tuyaDEAMON integration I tested a [Python solution](https://community.openhab.org/t/xiaomi-miflora-sensor-integration/17453): it worked very well. _But this solution requires at least a dedicated hub (Raspberry? WiFi + MQTT + Bluetooth + Python): it seemed excessive to me so I looked for other solutions  (perhaps wrongly)._
 
**references**

- [miflora - Library](https://github.com/basnijholt/miflora)
- [InDomus, recensione mi-flora](https://indomus.it/componenti/xiaomi-mi-flora-smart-multisensore-per-piante/)
- [Smart me, Mi Flower Care - Review](https://smartme.pl/en/mi-flower-care-plant-monitor-review-compatible-with-xiaomi/)

<hr>

**Some alternatives**

<table>
<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_mi_flora.jpg?raw=true'>
</td><td>
 <b>Xiaomi <a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/soil_flora/device_soil_flora.pdf"> Tuya version </a></b> (pink) Bluetooth 4.1 BLE, battery CR2032 <br>
In SmartLife measures are not updated !<br>
In tuyaDEAMON ok commands, fail on RT data. <br>
</td></tr>
</table>

_A notable disappointment, from the specifications it seemed like the solution, but in practice (I tested two specimens) it is unusable with SmartLife (and tuyaDAEMON)_
  - _the first device always incorrectly reads the battery at '0' (even with a new battery and some commands working!)_
  - _the other device provides data (not rt, but fixes values) and not time series_: _Sometimes the local Bluetooth connection with the phone seems to work, while when the gateway is connected, SET/GET controls are okay, but no RT data exchange takes place, both on SmartLife and tuyaDAEMON_
<table>
<tr><td>
<img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/203101.png?raw=true" width="200"> <img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/203123.png?raw=true" width="200" >  <img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/203141.png?raw=true" width="200" > 
</td></tr>
</table>

<hr>
<table>
<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_soil_meterBT.png?raw=true'>
</td><td>
 <b> <a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/soil_meterBT/device_soil_meterBT.pdf"> Soil meter </a></b> Bluetooth 4.1 BLE, battery 2xAAA <br>
In tuyaDEAMON PUSHes (fake) data and GET behave like SCHEMA. <br>
Temperature resolution: 0.1°C.
</td></tr>
</table>

_Less performing than the Xiaomi device, it only measures humidity and temperature. This is in 'SmartLife' app: historical 24 h_

<table>
<tr><td>
<img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/terr_02.png?raw=true" width="200"> <img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/terr_01.png?raw=true" width="200" >  
</td></tr>
</table>

In tuyaDAEMON, GETs do not return the current value, but a fixed or random value.<br>_This is very strange, it is the first device that presents this behavior._ Here is the result with a poll every 30 minutes:

![](https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/terr_03.png?raw=true)
 
<hr>
<table>
<tr><td>
<img src='https://github.com/msillano/tuyaDAEMON/blob/main/pics/ico_Soil_probeZB.png?raw=true'>
</td><td>
 <b> <a href="https://github.com/msillano/tuyaDAEMON/blob/main/devices/Soil_probeZB/device_Soil_probeZB.pdf"> Soil meter </a></b> ZigBeee, battery 2xAA <br>
In tuyaDEAMON PUSHes data and GET behave like SCHEMA. <br>
Temperature resolution: 1°C.
</td></tr>
</table>

_This ZigBee solution has a similar performance to the previous one, and this is usable in tuyaDAEMON  (24h, about 70 values):_

<table>
<tr><td>
<img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/soil_02.png?raw=true" width="200"> <img src="https://github.com/msillano/tuyaDEAMON-applications/blob/main/pics/soil_03.png?raw=true"  > 
</td></tr>
</table>

<hr>

**Conclusion**

_Unlike indoor temperature and humidity Zigbee sensors, which work like a charm, soil sensors present numerous problems: careful tests are needed before choosing a model._


