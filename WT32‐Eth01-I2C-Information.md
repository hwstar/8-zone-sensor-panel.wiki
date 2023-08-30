Here is a list of all I2C addresses used on the Sensor Panel

| Address (7 bit) | Device                                                   |
|-----------------|----------------------------------------------------------|
| 0x38            | PCA9554A Zones 1-8.                                      |
| 0x39            | PCA9554A Zones 9-16. (Optional Internal Zone Expander)   |
| 0x48            | TMP102 Temperature sensor                                |

Addresses in range 0x3A to 0x3F are reserved for use by future external zone expanders.

Zone bits for PCA9554A at address 0x38

| Bit number | Zone Number |
|------------|-------------|
| 0          | 1           |
| 1          | 2           |
| 2          | 3           |
| 3          | 4           |
| 4          | 5           |
| 5          | 6           |
| 6          | 7           |
| 7          | 8           |


Zone bits for PCA9554A at address 0x39

| Bit number | Zone Number |
|------------|-------------|
| 0          | 9           |
| 1          | 10          |
| 2          | 11          |
| 3          | 12          |
| 4          | 13          |
| 5          | 14          |
| 6          | 15          |
| 7          | 16          |










