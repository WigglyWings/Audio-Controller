# Audio Controller

Bluetooth-based audio controller

## Features

- OLED display
- includes volume control
- next/previous track selection
- option to pause and play
- USB rechargeable
- wireless

## Design

The main component is an **ESP32-WROOM-32E-N4** MCU, which implements Bluetooth Classic directly. The **AVRCP** bluetooth profile is used to communicate with the media-playing device. An **X087-2832TSWIG02-H14** OLED display module is used to show the currently playing track and other information. Be aware that this display can be scratched easily and should therefore be handled with care. This display also requires a specific shutdown sequence to occur before power is disconnected.

To solve this problem, the MCU holds the power input ON using a P-channel MOSFET, with an N-channel MOSFET acting as its gate driver. This system introduces a small leakage current even when the device is turned off. The MCU also monitors the unregulated supply voltage via its ADC ensuring the whole system works as intended. A small current-sense resistor is present after the P-channel MOSFET, where its voltage is amplified by an INA181 current-sense amplifier to monitor whether current is flowing through the power-holding circuit and the device is to be shut down. A **XC6222** voltage regulator regulates the input voltage to 3.3V, which is used by the majority of the system.

A **3.7V LiPo** battery is used as the power source. It can be recharged using a **USB** port located on the PCB. During normal operation, this battery would not fully discharge due to the minimum of 3.5V the OLED display module VBAT-IN connection requires for its internal charge pump. The battery is protected by a **RY2201** protection IC with **TP4057** IC in use to ensure safe charging. Two LEDs are present to inform about the charging status. They convey whether the battery is currently charging or has reached full charge and the USB cable is to be disconnected.

For user input, **three buttons** are included. Each represents one function mentioned in the "Features" section. A **rotary encoder** is used for volume control and a basic **SPST switch** for power toggling.[^1] An additional BOOT selection and RESET button can be found on the PCB, however they should not be exposed for the user to interact with them and are implemented only for easing development.

Due to the size of the design, the received PCB will be split into **one main board and two sub-boards**. The main board contains the power ciruitry, the MCU and the rotary encoder. On the second could be found the buttons and the last board houses the OLED module with its circuitry. These sub-boards are connected to the main board using FFC cables. This approach was selected in order to lower manufacturing costs and to waive the need for a bigger enclosure.

On the bottom of the PCB are located four test pads connected to the ESP32 UART interface for programing its flash memory. Additional three test pads are connected to MCU **GPIO 33 to 35**. On GPIO 32can be found a **custom LED**, which can be programmed in firmware for debugging needs. Documentation for the used integrated circuits can be found in the section *Documentation* below.

[^1]: As mentioned earlier, the circuit can retain power even after this switch has been set to the OFF position

![Device architecture](./diagram.png)

## Documentation

[ESP32 datasheet](https://documentation.espressif.com/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf), [OLED Display Module datasheet](https://www.lcsc.com/datasheet/C18723015.pdf), [TP4057 datasheet](http://toppwr.com/uploadfile/file/20230304/640302a47b738.pdf), [RY2201 datasheet](https://wmsc.lcsc.com/wmsc/upload/file/pdf/v2/lcsc/2108251630_RYCHIP-Semiconductor-Inc--RY2201_C370889.pdf), [INA181A3 datasheet](http://www.ti.com/lit/ds/symlink/ina181.pdf), [XC6222 datasheet](https://www.torexsemi.com/file/xc6222/XC6222.pdf)

## Electrical characteristics

*There was not a functional prototype yet, therefore all of the mentioned values are raw estimations.*
| Quantity              | Value | Unit |
|-----------------------|-------|------|
| I<sub>operating</sub> | 40    | mA   |
| I<sub>peak</sub>      | 500   | mA   |
| V<sub>cutoff</sub>    | 3.55  | V    |
| C<sub>battery</sub>   | 400   | mAh  |
| t<sub>lifespan</sub>  | 6     | h    |

Voltage output by the INA181 can be found with the formula\
$$U_{OUT} = I_{LOAD} * R_{SENSE} * 100$$

For detection of the battery voltage the following voltage divider formula can be used.\
$$U_{BATT} = U_{DIVIDER}(\frac{R_{10} + R_{11}}{R_{11}})$$
