## Enclosure

The sensor panel must be mounted in a ventilated metal enclosure. This is important due to the use of a lead acid battery. If you are replacing an existing alarm control board, utilize the enclosure it came with. If you need a metal enclosure, then look for alarm panel cans on Ebay, or purchase a metallic structured wiring cabinet to house the sensor panel and allow connections to the sensors, sirens and batteries.

## Internal Power Supply

The sensor panel contains a current limited switching power supply capable of supplying 1.6A at 13.8 volts. This power supply provides power to the sensor panel and also charges the battery. Since it is limited to 1.6A you must consider the total system current draw in two instances. 1. When the system is not in the alarm state, and 2. When the system is in the alarm state. 

When the system isn't in the alarm state, the primary current draw will be the sensor board (<200mA) and all of the active sensors and zone expanders in your system. Active sensors are things like PIR's and glass break detectors. In this state, the total available current in amps to charge the battery will be:

1). 1.6 -(0.2 + d). 

Where:

d is the current draw of all the active sensors and zone expanders in your system.

When the system is in the alarm state, the total current draw may likely exceed what the on board power supply can supply. If the sirens draw the full 2A allowed current, then the battery must supply the necessary current to make up the difference. This is why running a system without a backup battery isn't advised.

When the system is in the alarm state, Equation 1 changes as follows:

2). 1.6-(0.2 + d + s)

Where:

d is the current draw of all the active sensors and zone expanders in your system.

s is the current draw of all the sirens connected to the sensor panel.

In some applications, the current could be negative which is why a battery
is required to make up the difference.

The Battery, Aux and Siren outputs are protected by PTC fuses. Here is a table of
the max currents for each of the outputs:

| Output     | Maximum Current (A) |
|:----------  | ------------------- |
| Battery    | 4                   |
| Auxilliary | 0.9                 |
| Siren      | 2                   |

## Transformer

The sensor panel requires a 16.5VAC 40VA transformer. If you are replacing your existing alarm panel with a sensor panel. Check to see if the transformer used on the existing panel is rated for 16.5VAC and 40VA. If it is, you can use it with the sensor panel. If you need a transformer, one which meets the requirements for installations in the USA and Canada can be found [here](https://www.amazon.com/Transformer-transformer-Compatible-Including-Honeywell/dp/B088PN111N/ref=sr_1_5?crid=2R314VMJ1ZZK3&keywords=16.5+VAC+40VA+transformer&qid=1690573936&sprefix=16.5+vac+40va+transformer%2Caps%2C142&sr=8-5). For installations in 220-240V countries, the recommended transformer is DSC part number DSC 220-16.5V.

> Warning: The panel will be damaged if a 24VAC transformer is used.

## Backup Battery

To ensure operation during a power failure, and to provide extra current for the sirens (up to 2A) a 12V 7AH lead acid battery must be connected to the sensor panel. Do not use Lithium batteries as a substitute. 

>  Caution: Be careful during installation and observe the polarity of the sensor panel terminals and the polarity of the battery. Reverse polarity will result in a short circuit condition (Due to the TVS diode on the sensor panel) which will cause sparking. It may also damage the sensor panel.

The battery float charge voltage may be adjusted. We set the float voltage to 13.8V with no battery connected prior to shipment. Potentiometer R504 is used to set the float voltage. Follow the float voltage guidance for your particular battery. This is usually printed on the case of the battery.

> The battery must be physically checked every 6 months to make sure it is not damaged and is still capable of providing power during AC power failure. The sensor panel does not contain circuitry to place additional load the battery, although it can forcefully disconnect the AC supply using a GPIO. A test could conceivably be coded in the YAML to disconnect the battery and turn on the sirens briefly to load the system, then monitor the system DC voltage to see if it falls below a certain value. This exercise is left to the user.

## Auxillary Power Outputs

There are 3 pairs of terminals for auxillary power.  All 3 sets of terminals share common connections and are protected by a PTC fuse against short circuits. The maximum current draw is 0.9A total for all AUX power terminals. When determining the maximum current draw all of the external zone expanders (may be offered in the future) and the active devices connected to the AUX power terminals must be considered.
