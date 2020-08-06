# Operation
The SuperBMS has 3 modes: Idle, Charge/Balance/Discharge, and Emergency Low Power.

### Idle
When the BMS is in Idle mode, it will constantly monitor the cell voltages and board temperatures. If anything goes wrong, an alarm will be triggered, and a reason for the alarm will be printed to the serial console whether or not verbosity is turned on.

The BMS will **not** be able to charge/balance/discharge the battery at any time while in idle mode. The mode **must** be externally changed in order for the BMS to be able to charge/balance/discharge.

### Charge/Balance/Discharge
In this mode, the BMS will either charge, balance, or discharge the battery depending on what the target voltage is.

In order for charging to work, an external battery charger must be connected. (see [Connections](https://github.com/AdinAck/SuperBMS/wiki/Using-the-BMS#connections))

If the battery is **balanced** and at the **target voltage**, the BMS mode will automatically switch back to **idle**, and 2 chirps will be played by the buzzer.

### Emergency Low Power
In the event that a severe **measurement/battery error** occurs or the battery is at a **critically low charge**, the BMS will switch to this mode.

In this mode, the UART **will** still function, but many of the board's ICs will be put to **sleep** or **deactivated**. Many important operations will **not** function as well, like temperature regulation.

If the BMS is in this mode due to a **measurement/battery error** and you want the BMS to go back to **normal operation**, setting the mode to idle or charge/balance/discharge may work, but the event that caused the BMS to switch to this mode is **likely to occur again**. Attempting to use a battery that often causes the BMS to switch to this mode is **not** advised and could be very **dangerous**, although faulty components on the board could also cause this issue. (see [Troubleshooting](https://github.com/AdinAck/SuperBMS/wiki/Troubleshooting))

If the BMS is in this mode due to a **critically low battery**, and you want to **charge** the battery, setting the mode to charge/balance/discharge will **not** work since the battery's low charge will trigger switching to emergency low power mode again. To **force** the charger relay closed, the **"Force Charge"** command must be used.

### Error State
In the event that an **unrecoverable** error occurred, resulting in an exception being raised in **CircuitPython**, the buzzer will play a long tone to indicate an error and the BMS will put all ADCs to sleep, **disconnect** all discharging resistors, **disconnect** the charger, turn the fan **on** until the board is cool, and then **exit**.

At this point, the BMS will need a **power cycle** or the **reset button** to be pressed.

# Connections
The SuperBMS has **8** connections.
- Main Battery Port
- B+ C+ P+
- B- C- P-
- UART


### Main Battery Port
The Main Battery Port is where the individual **cells** are connected to the BMS.

This port also supplies **power** to the BMS.

### B+ C+ P+
The battery, charger, and load **positives**. All connected together.

Current flow between these pads is **unregulated**.

### B- C- P-
The battery, charger, and load **negatives**.

A **relay** is between **B-** and **C-** for controlling whether the **charger** is connected or not.

A **MOSFET** is between **B-** and **P-** for controlling whether the **load** is connected or not.

### UART
The serial communications port. (see [Interfacing with the BMS](https://github.com/AdinAck/SuperBMS/wiki/Interfacing-with-the-BMS))

# Code
**Only** modify the code if you **know** what you are doing.

In the [main](https://github.com/AdinAck/SuperBMS/blob/master/code/main.py) script, modules are imported, pins defined, objects are initialized, and the main loop is run.

The [BMS](https://github.com/AdinAck/SuperBMS/blob/master/code/BMS.py) object is where most of the stuff gets done, it also contains all of the important **variables**.

### Here are the variables that can be changed:
- mode
- cellCount
- maxTemp
- fanTrigger
- minVoltage
- warningVoltage
- maxVoltage
- targetVoltage
- dV
- balTime
- forceCharge
- verbose