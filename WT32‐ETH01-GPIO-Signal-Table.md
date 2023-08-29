Table of all of the GPIO's connected to the WT32-ETH01

| GPIO  | Type | Strapping Pin | Description                                                            |
|-------|------|---------------|------------------------------------------------------------------------|
| 0     | IN   | Yes           | Used to place the WT32-ETH01 in boot mode for serial flashing.         |
| 1     | OUT  | No            | UART upload and debug port transmit data (TXD)                         |
| 2     | OUT  | Yes           | Siren enable. High True.                                               |
| 3     | IN   | No            | UART upload and debug port transmit data (RXD)                         |
| 4     | OUT  | Yes           | AC power supply disconnect. High True.                                 |
| 5     | IN   | Yes           | Received data from keypad interface (RXD2)                             |
| 12    | OUT  | Yes           | RXD2 tri-state driver enable (High True). Enables RXD2 after boot      |
| 14    | OUT  | Yes           | I2C SCL                                                                |
| 15    | OUT  | Yes           | Heartbeat LED. High true.                                              |
| 17    | OUT  | No            | TXD2 Transmitted data to keypad interface.                             |
| 32    | IN   | No            | AC failure. High true.                                                 |
| 33    | BI   | No            | I2C SDA                                                                |
| 35    | ANA  | No            | Bell voltage monitor analog input. (ADC input)                         |
| 36    | ANA  | No            | P13V5 Aux voltage monitor.  (ADC input)                                |
| 39    | ANA  | No            | Battery voltage monitor. (ADC input)                                   |
                        
