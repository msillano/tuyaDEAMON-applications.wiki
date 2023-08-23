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

_I chose solution (B) above all because for some time I wanted to use these versatile relays and practice ESP01 programming._

## Firmware


