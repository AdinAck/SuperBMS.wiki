# Operation
The SuperBMS has 3 modes: Idle, Charge/Balance/Discharge, and Emergency Low Power.

### Idle
When the BMS is in Idle mode, it will constantly monitor the cell voltages and board temperatures. If anything goes wrong, an alarm will be triggered, and a reason for the alarm will be printed to the serial console whether or not verbosity is turned on.

The BMS will **not** be able to charge/balance/discharge the battery at any time while in Idle mode. The mode **must** be externally changed in order for the BMS to be able to charge/balance/discharge.

### Charge/Balance/Discharge
In this mode, the BMS will either charge, balance, or discharge the battery depending on what the target voltage is.

In order for charging to work, an external battery charger must be connected (see [Connections](https://github.com/AdinAck/SuperBMS/wiki/Using-the-BMS#connections)).

If the battery is balanced and at the target voltage, the BMS mode will automatically switch back to Idle, and 2 chirps will be played by the buzzer.

### Emergency Low Power
In the event that a severe measurement/battery error occurs or the battery is at a critically low charge, the BMS will switch to this mode.

In this mode, the UART will still function, but many of the board's ICs will be put to sleep or deactivated. Charging will **not** be possible while in this mode, the BMS **must** be set back to Charge/Balance/Discharge mode in order to charge, although this is not recommended until the error has been resolved.

If the BMS is in this mode due to a critically low battery charge, the **"Force Charge"** command **must** be sent in order for the battery to be charged.

### Error State
If an error occurs in the _code_ of the BMS rather than in real life, the buzzer will play a long tone to indicate an error and the BMS will put all ADCs to sleep, **disconnect** all discharging resistors, **disconnect** the charger, turn the fan **on** until the board is cool, and then **exit**.

At this point, the BMS will need a **power cycle** or the **reset button** to be pressed.

# Connections

# Code