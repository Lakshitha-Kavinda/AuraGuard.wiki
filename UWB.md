- Indoor positioning: UWB (Accuracy about 10cm).
- UWB is a **==short-range,==** ==wireless communication technology==** 
- Very low-energy pulses over a wide frequency spectrum.
- Uses frequency bandwidth above 1 GHz
- Ultra wide band stands for large frequency spectrum.
- Does not use a sinusoidal carrier but uses nanosecond level non-sinusoidal narrow pulses to transmit data


### Roles in UWB

- **Anchor** → fixed reference point (stationary, known position).
  - It doesn't actively measure the distance.
  - Only responds to tags ranging requests.

- **Tag** → mobile device whose position or distance relative to anchors is measured.
  - Initiates the ranging and measures the distance to the anchors.



# Role of Parent (Tag)

Initiates ranging requests.
Continuously calculates distance to the Child.
Can handle multiple Anchors if needed (other children)


# Role of Child / children (Anchor)

Responds to ranging requests.
Very low power, just sits quietly until polled.
Doesn’t actively calculate distance → preserves battery.


### Reason for this approach
- Battery efficiency of child device.
- It is necessary for the mothers device to measure the distance.
- Multiple children possible.


### Design Guidelines
- Make use of built in AT commands(Attention commands)
 -Up to 4 Anchor IDs are supported, For this scenario, this devices only connects to a maximum of 2 anchors only.

#### Parent
- The parent device when turned on, it will list three options to select from.

 Connect to:
 1. Child device 01
 2. Child device 02
 3. Both devices

- When selected the device it will connect to it and starts ranging and displays the distance and other logics are similar to BLE powered watch.
- If there are two child devices with the same ID handle that too.

#### Child device
- Once it is turned on let it chose whether it is the child device 1 or 2.

##  NodeMCU-BU01 development board


- The development board is integrated with a built in firmware.
- The built in firmware supports a maximum of 4 devices.





