### Version 1

Week 01
- Research about the different characteristics of BLE that can be used for distance estimation.
   -RSSI (Received signal strength) ✅
   -AoA (Angle of Arrival) 
   -ToF (Time of flight)
   -Received Power level : The actual power received by Antenna.

| Characteristic           | Usable for Distance? | Reason                                                                 |
|--------------------------|----------------------|------------------------------------------------------------------------|
| **Unit (dBm)**           | ✅ (Indirectly)       | RSSI is measured in dBm, which is used in distance formulas            |
| **Value range**          | ✅                   | The value itself (e.g., -50 dBm) is used to infer proximity            |
| **Measured by receiver** | ✅                   | ESP32 can access RSSI when scanning or maintaining a BLE connection    |
| **Link quality**         | ❌                   | ESP32 doesn’t provide a formal LQI (Link Quality Indicator)            |
| **Environment effects**  | ❌                   | These are variables you try to *filter out*, not use                   |
| **CTE / AoA / IQ Data**  | ❌                   | ESP32 doesn’t support Bluetooth 5.1+ direction finding features         |

- Find about the difference types of filters



