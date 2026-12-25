# ESPHome air quality monitor

<p align="center">
  <img src="images/device-preview.png" alt="The finished monitor showing CO2, temperature, humidity and VOC readings" width="400">
</p>

<p align="center">
  <a href="https://esphome.io/"><img src="https://img.shields.io/badge/ESPHome-2026.12+-blue?style=for-the-badge&logo=esphome" alt="ESPHome 2026.12 or newer"></a>
  <a href="https://www.home-assistant.io/"><img src="https://img.shields.io/badge/Home%20Assistant-Integrated-41BDF5?style=for-the-badge&logo=home-assistant" alt="Works with Home Assistant"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="MIT license"></a>
</p>

This [ESPHome](https://esphome.io/) firmware turns a small touchscreen board into an air
quality monitor. It shows CO2, temperature, humidity and a volatile organic compound (VOC)
index, and sends the readings to Home Assistant. It runs on the ESP32-2432S028, known as the
Cheap Yellow Display (CYD).

## Parts

| Part | What to choose | Link |
|------|----------------|------|
| Display board | ESP32-2432S028 with its four-wire cable. | [Board notes](https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display) |
| CO2 sensor | SCD41. Choose the purple board with two cable sockets. SCD40 also works. | [AliExpress](https://www.aliexpress.com/item/1005004251804879.html) |
| VOC sensor | SGP40. Choose the purple board with two cable sockets. SGP41 also works. SGP30 does not. | [AliExpress](https://www.aliexpress.com/item/1005010374454394.html) |
| I2C breakout | This splits the display's connection between both sensors. | [The Pi Hut](https://thepihut.com/products/qwiic-breakout) or [AliExpress](https://www.aliexpress.com/item/1005006532309806.html) |
| Two Qwiic cables | Each needs a small white plug at both ends. | [The Pi Hut](https://thepihut.com/products/stemma-qt-qwiic-jst-sh-4-pin-cable) or [AliExpress](https://www.aliexpress.com/item/1005007059945345.html) |
| Four header pins | You solder them onto the breakout. | Any supplier |
| Case | 3D printed. | [Printables](https://www.printables.com/model/1586920-cyd-cheap-yellow-display-modular-mod-rear) |

The product photos on the sensor listings may show a different version, so check the option
you select. Qwiic is a name for a small four-wire I2C plug. I2C is a two-wire data connection
that both sensors share.

## Wiring

<p align="center">
  <a href="images/wiring.jpg"><img src="images/wiring.jpg" alt="The two sensors connected to the black breakout inside the rear of the case" width="600"></a>
</p>

The SGP40 is on the left, the SCD41 is at the top and the black breakout is below it. The
loose white plug goes into the display. Select the photo to enlarge it.

1. Solder the four header pins onto the breakout.
2. Plug the display's four-wire cable into the display socket marked CN1.
3. Push the other ends of that cable onto the breakout pins, following this table:

   | Display CN1 pin | Breakout pin |
   |-----------------|--------------|
   | 3V3 | 3.3V |
   | GND | GND |
   | IO27 | SDA |
   | IO22 | SCL |

4. Run one Qwiic cable from each breakout socket to each sensor.

Wire colours differ between cables, so follow the labels on the boards.

## Install

1. Clone the repository and copy the secrets template:

   ```bash
   git clone https://github.com/el-bakkali/esphome-air-quality-monitor.git
   cd esphome-air-quality-monitor
   cp secrets.yaml.example secrets.yaml
   ```

2. Fill in `secrets.yaml`:

   ```yaml
   wifi_ssid: "YourWiFiNetwork"
   wifi_password: "YourWiFiPassword"
   api_encryption_key: "your-32-byte-base64-key"
   ota_password: "your-ota-password"
   ap_password: "fallback-ap-password"
   ```

   Generate the encryption key on the [ESPHome API page](https://esphome.io/components/api/).

3. In `air-quality-monitor.yaml`, set your `timezone` and `altitude_compensation`.
4. Connect the display by USB and flash it:

   ```bash
   esphome run air-quality-monitor.yaml
   ```

   You can also use the ESPHome Device Builder app in Home Assistant.

## Screen model

CYD boards ship with different screen controllers. This configuration uses the ILI9342
version.

| Screen controller | `model` value |
|-------------------|---------------|
| ILI9342 | `esp32-2432S028-9342` |
| ILI9341, on boards with Micro USB only | `esp32-2432S028` |
| ST7789V | `esp32-2432S028-7789` |

If the screen is blank or the colours look wrong, change `model` under `display:`. The other
two models may also need a different `rotation` under `lvgl:`.

## Using the monitor

<p align="center">
  <img src="images/main-display.png" alt="The main screen" width="400">
  <img src="images/home-assistant.png" alt="The monitor's entities in Home Assistant" width="400">
</p>

| CO2 in parts per million | Screen shows |
|--------------------------|--------------|
| Below 800 | GOOD in green |
| 800 to 1199 | FAIR in amber |
| 1200 or more | POOR in red. Open a window. |

| VOC index | Number colour |
|-----------|---------------|
| 150 or below | Green |
| Above 150, up to 250 | Amber |
| Above 250 | Red |

The VOC index compares the air with its recent average. A value of 100 is typical.

- The screen dims to 50% after 60 seconds and turns off after 120 seconds. Touch it to wake it.
  Change both times in Home Assistant with **Short Idle** and **Long Idle**.
- Every day at 02:00 the screen shows moving random pixels for 15 minutes to reduce image
  retention. The **Anti Burn-in** switch starts this by hand.
- The monitor restarts every Sunday at 04:00.

## Home Assistant entities

| Group | Entities |
|-------|----------|
| Readings | CO2, Temperature, Humidity, VOC Index |
| Controls | Display Backlight, Display Brightness, Short Idle, Long Idle, Anti Burn-in |
| Maintenance | Restart, Restart (Safe Mode), System Status |
| Diagnostics | Memory, loop time, uptime, Wi-Fi and device details |

## Adjust the readings

The SCD4x heats itself and reads warm inside a case. Compare it with a thermometer and change
`temperature_offset`. The default is 6.0 °C.

If touches land in the wrong place, adjust these values:

```yaml
calibration:
  x_min: 280
  x_max: 3860
  y_min: 340
  y_max: 3860
```

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Readings stay at `---` | Check that the cable is in CN1 and matches the wiring table. |
| The screen is blank or the colours are wrong | See [Screen model](#screen-model). |
| Touch does not respond | Lower `threshold` under `touchscreen:`, then adjust the calibration values. |
| The status shows `MEM!` | Free memory fell below 30,000 bytes. Restart the monitor and check the logs. |
| The screen flickers or updates slowly | Lower `buffer_size` to 15%. |
| The monitor restarts every 15 minutes | Connect it to Home Assistant, or set `reboot_timeout: 0s` under `api:`. |
| The log reports an unsupported chip revision | Delete the `minimum_chip_revision` line. |
| The monitor cannot join Wi-Fi | Connect to its `Air-Sensor` hotspot with your `ap_password` and enter new Wi-Fi details. |

## License and credits

This project uses the [MIT license](LICENSE). It is built with [ESPHome](https://esphome.io/)
and [LVGL](https://lvgl.io/). The display notes come from the
[Cheap Yellow Display community](https://github.com/witnessmenow/ESP32-Cheap-Yellow-Display).
