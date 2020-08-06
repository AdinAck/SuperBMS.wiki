# Measurement Error
The SuperBMS will attempt to detect measurement errors by comparing cell voltages between measurements.

A **Measurement Error** will be announced by a **long tone** by the buzzer.

If a **Measurement Error** occurs, the BMS will **disable** the [Charge/Balance/Discharge](https://github.com/AdinAck/SuperBMS/wiki/Using-the-BMS#chargebalancedischarge) mode in order to avoid possible **damage**. The BMS will also **update** the [status summary](https://github.com/AdinAck/SuperBMS/wiki/Interfacing-with-the-BMS#status-summary) at the corresponding index when requested.
