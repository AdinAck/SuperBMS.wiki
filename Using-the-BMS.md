# Operation
The SuperBMS has 3 modes: Idle, Charge/Balance/Discharge, and Emergency Low Power.

### Idle
When the BMS is in Idle mode, it will constantly monitor the cell voltages and board temperatures. If anything goes wrong, an alarm will be triggered, and a reason for the alarm will be printed to the serial console whether or not verbosity is turned on.

The BMS will **not** be able to charge/balance/discharge the battery at any time while in Idle mode. The mode **must** be externally changed in order for the BMS to be able to charge/balance/discharge.

### Charge/Balance/Discharge
In this mode, the BMS will either charge, balance, or discharge the battery depending on what the target voltage is.

In order for charging to work, an external battery charger must be connected (see [Connections]()).

If the battery is balanced and at the target voltage, the BMS mode will automatically switch back to idle, and 2 chirps will be played by the buzzer.

### Emergency Low Power
In the event that a severe measurement/battery error occurs, the BMS will switch to this mode.

In this mode, the UART will still function, but many of the board's ICs will be put to sleep or deactivated. Charging will **not** be possible while in this mode, the BMS **must** be set back to Charge/Balance/Discharge mode in order to charge, although this is not recommended until the reason for the error has been resolved..

# Connections

# Code