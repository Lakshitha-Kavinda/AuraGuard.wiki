## Version 1

Week 01
##### Research about the different characteristics of BLE that can be used for distance estimation and its ability to implement in ESP32
  - RSSI (Received signal strength) ✅
  - AoA (Angle of Arrival) ❌
  - ToF (Time of flight) ❌
  - Received Power level : The actual power received by Antenna. ❌

| Characteristic               | Supported by ESP32 | Usable for Distance Estimation | Notes                                                                                   |
|------------------------------|--------------------|-------------------------------|-----------------------------------------------------------------------------------------|
| **RSSI (Received Signal Strength Indicator)** | ✅ Yes                 | ✅ **Yes**                        | Most common method. Accessible via BLE API. Requires filtering (Kalman, EMA) for better accuracy. |
| **AoA (Angle of Arrival)**                    | ❌ No                  | ❌ **Not on ESP32**              | Requires BLE 5.1+, antenna array, and IQ sampling — not supported by ESP32 hardware.     |
| **ToF (Time of Flight)**                      | ❌ No                  | ❌ **Not natively**              | Not supported in ESP32 BLE stack. Possible only with external UWB modules like DW1000.   |
| **Received Power Level** (raw antenna power) | ❌ Not accessible      | ❌ **No**                        | Not exposed in ESP32 BLE APIs; RSSI is the only available signal strength parameter.    |

##### ***Only solution : RSSI***

- Find about the difference types of filters

## Types of Filters to Improve RSSI Reliability

| Filter Type               | Description                                                                                  | Pros                               | Cons                                  |
|---------------------------|----------------------------------------------------------------------------------------------|-----------------------------------|--------------------------------------|
| **Moving Average Filter**  | Calculates the average of the last N RSSI samples.                                          | Simple, smooths short-term noise  | Introduces lag, equal weight to all samples |
| **Exponential Moving Average (EMA)** | Applies a weighted average giving more importance to recent samples.                      | Easy to implement, responsive     | Smoothing depends on alpha parameter |
| **Kalman Filter**          | A recursive Bayesian filter estimating the true RSSI by modeling noise and measurement errors. | Very accurate, adapts dynamically | More complex, requires tuning        |
| **Median Filter**          | Takes the median value of the last N samples to reduce spikes and outliers.                  | Removes spikes effectively        | Less smoothing of gradual changes    |
| **Low-pass Filter**        | Allows low-frequency components (stable signal) and blocks high-frequency noise.             | Good for continuous signals       | May delay signal response             |
| **Gaussian Filter**        | Weights samples based on Gaussian distribution to smooth the RSSI values.                     | Smooth and effective              | Computationally more expensive        |

## System Architecture

### Software Architecture
<img width="1135" height="432" alt="image" src="https://github.com/user-attachments/assets/b3d34904-8890-41da-8600-e5e1cb619c27" />

### Hardware Architecture

<img width="1109" height="362" alt="image" src="https://github.com/user-attachments/assets/f276d2f5-4073-4354-a8c4-ec72863fa441" />



## BOM 

| Component | Number of items | Unit price  | Reference |
|---------------------------------|---------------------------|--------------|-----------------|
| 0.96 inch 128X64 OLED Display Module Blue I2C IIC (DM0037)  | 2 | Rs. 560 | https://tronic.lk/product/0-96-inch-128x64-oled-display-module-blue-i2c-iic|
|Vibration motor module  | 1 | Rs. 700 | https://s.daraz.lk/s.L4nY  |
|Push buttons | 4 | Rs. 20 | ----------  |
