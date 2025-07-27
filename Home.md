### Version 1

Week 01
##### Research about the different characteristics of BLE that can be used for distance estimation and its ability to implement in ESP32
  - RSSI (Received signal strength) ✅
  - AoA (Angle of Arrival) 
  - ToF (Time of flight)
  - Received Power level : The actual power received by Antenna.

| Characteristic               | Supported by ESP32 | Usable for Distance Estimation | Notes                                                                                   |
|------------------------------|--------------------|-------------------------------|-----------------------------------------------------------------------------------------|
| **RSSI (Received Signal Strength Indicator)** | ✅ Yes                 | ✅ **Yes**                        | Most common method. Accessible via BLE API. Requires filtering (Kalman, EMA) for better accuracy. |
| **AoA (Angle of Arrival)**                    | ❌ No                  | ❌ **Not on ESP32**              | Requires BLE 5.1+, antenna array, and IQ sampling — not supported by ESP32 hardware.     |
| **ToF (Time of Flight)**                      | ❌ No                  | ❌ **Not natively**              | Not supported in ESP32 BLE stack. Possible only with external UWB modules like DW1000.   |
| **Received Power Level** (raw antenna power) | ❌ Not accessible      | ❌ **No**                        | Not exposed in ESP32 BLE APIs; RSSI is the only available signal strength parameter.    |


- Find about the difference types of filters



