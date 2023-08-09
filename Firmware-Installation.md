## Firmware


### Customization

Clone this repository to get the source code for the sensor panel.

The firmware consists of ESPHome platform compiled with a user-customizable YAML file and an external component.

> Once compiled the firmware is installed via a 3.3V serial cable. J701 on the board is a male header which is compatible with FTDI serial cables such as FTDI part number TTL-232R-3V3. 


### ESPHOME yaml file

Two example YAML files are provided to aid in the implementation of the sensor. It contains some examples on how to do things with the hardware. Please refer to the files 8-zone-sensor.yaml and 16-zone-sensor.yaml.

These files can be used as the basis for your customized yaml file. 

### External Component

There is one external component located in the /external_components directory. This external component controls the PCA9554 I2C expanders. No modification of this external component should be necessary, but it must be present when the firmware is compiled, or there will be compile errors. In the future, when this version of the PCA9554 is merged into ESPHome, this external component requirement will be removed.


## Firmware Installation ##

### Required Hardware ###

1. Sensor Panel PCB 
2. 16.5VAC wall transformer
3. FTDI Cable
4. Wire to connect the transformer to the Sensor Panel.

### Installation of ESPHome ###

#### Prerequisites ####

If you haven't already done so, solder the 2 pushbutton switches to the board. These must be installed prior to loading your customized firmware on the board. The 2 pushbutton switches are supplied in the kit.

If ESPHome isn't already installed on your PC, you'll need to install it before proceeding with the next section.
The sensor panel firmware requires ESPHome 2023.6.1 or later. Since this is relatively new, a manual installation of
ESPHome on a personal computer is recommended.

https://esphome.io/guides/installing_esphome.html contains detailed instructions on how to install
ESPHome on your PC.

Below is the pinout of the serial connector J701.

| PIN | Signal                  |
| --- | ----------------------- |
| 1   | Ground                  |
| 2   | No connection           |
| 3   | No Connection           |
| 4   | RXD referenced to ESP32 |
| 5   | TXD referenced to ESP32 |
| 6   | No Connection           |

Connect your 3.3V serial adapter to pins 1,4, and 5.Connecting RXD of the adapter to pin 5, TXD of the adapter to pin 4, and ground to pin 1.

#### Strapping Pins ####
Due to the limited number of GPIO pins on the WT32-ESP01 module, several strapping pins were utilized in order to provide a full feature set.
Due to the use of these strapping pins, ESPhome will generate warnings during the compile process. The sensor panel hardware has been designed to ensure these strapping pins are in the correct state at reset and power on. The following ESPhome compile warnings can be safely ignored:

```
WARNING GPIO0 is a Strapping PIN and should be avoided.
Attaching external pullup/down resistors to strapping pins can cause unexpected failures.
See https://esphome.io/guides/faq.html#why-am-i-getting-a-warning-about-strapping-pins
WARNING GPIO2 is a Strapping PIN and should be avoided.
Attaching external pullup/down resistors to strapping pins can cause unexpected failures.
See https://esphome.io/guides/faq.html#why-am-i-getting-a-warning-about-strapping-pins
WARNING GPIO15 is a Strapping PIN and should be avoided.
Attaching external pullup/down resistors to strapping pins can cause unexpected failures.
See https://esphome.io/guides/faq.html#why-am-i-getting-a-warning-about-strapping-pins
WARNING GPIO12 is a Strapping PIN and should be avoided.
Attaching external pullup/down resistors to strapping pins can cause unexpected failures.
See https://esphome.io/guides/faq.html#why-am-i-getting-a-warning-about-strapping-pins
WARNING GPIO4 is a Strapping PIN and should be avoided.
Attaching external pullup/down resistors to strapping pins can cause unexpected failures.
See https://esphome.io/guides/faq.html#why-am-i-getting-a-warning-about-strapping-pins

```


#### Compiling and Uploading the Firmware ####

You will need to create a secrets file. Save a copy of secrets-sample.yaml as secrets.yaml, then modify that file with the passwords you want to use.

Select the .yaml file which you want to use. There are 2 of them: 8-zone-sensor.yaml, and 16-zone-sensor.yaml. 16-zone-sensor.yaml is used when you have purchased and installed the internal 8 zone expander on the main sensor panel. If you don't have an expander board, use 8-zone-sensor.yaml.

There are 2 tact switches on the board which are only accessible with the front cover removed. One is labeled BOOT, and the other is labeled EN. To place the firmware in boot mode, connect the 16.5VAC transformer
to the 8 pin power connector (leftmost 2 terminals) , and the serial cable to J701 (FTDI black wire is pin 1), power up the board, and then press the EN switch and BOOT switch. While keeping the BOOT switch depressed, release the EN switch. One second after
the heartbeat LED lights, release the EN switch.The heartbeat LED should be solidly lit (not flashing) if this is done correctly.

The board is now ready to accept firmware upload via the serial cable.


```
esphome run 8-zone-sensor.yaml
-or-

esphome run 16-zone-sensor.yaml
```

You should then see something like:

```
.
.
.
========================= [SUCCESS] Took 18.63 seconds =========================
INFO Successfully compiled program.
Found multiple options, please choose one:
  [1] /dev/ttyUSB0 (FT232R USB UART - FT232R USB UART)
  [2] Over The Air (8-zone-sensor.local)

```

When prompted for upload options, choose option 1.

Once the firmware completes loading, press the EN button to reboot.


Once your firmware is loaded and running correctly, you can also do Over-The-Air Firmware updates from this point forward.

At this point, check Home Assistant to see if the Sensor Panel shows up as a new device.

