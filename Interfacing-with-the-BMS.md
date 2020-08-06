# Connections
The SuperBMS uses a bidirectional UART interface for programming or reading values while in use.

On the bottom right of the board next to the microcontroller are the UART optocouplers and some indicator LEDs.
The pins have the following labels:
- GND - Digital low
- Rx - Receive (data into BMS)
- Tx - Transmit (data out of BMS)
- VDD - Digital high (3.3v)

# Usage
There are 9 configurable values, and 6 readable values through the UART.

## Configurable Values
- Mode
- Maximum temperature
- Fan trigger temperature
- Minimum cell voltage
- Maximum cell voltage
- Target cell voltage
- Maximum cell voltage difference
- Time for charge/balance cycle
- Verbosity

## Readable Values
- Total battery voltage
- Battery capacity (percentage)
- Mean cell voltage
- All cell voltages
- Board temperatures
- Status summary

### Mode
Set the BMS mode to either
- 0 - Idle
- 1 - Charge/Balance/Discharge
- 2 - Extreme low power mode