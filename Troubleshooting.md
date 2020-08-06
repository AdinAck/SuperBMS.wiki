# Measurement Error
The SuperBMS will attempt to detect measurement errors by comparing cell voltages between measurements.

A **measurement error** will be announced by a **long tone** by the buzzer.

If a **measurement error** occurs, the BMS will **disable** the [Charge/Balance/Discharge](https://github.com/AdinAck/SuperBMS/wiki/Using-the-BMS#chargebalancedischarge) mode in order to avoid possible **damage**. The BMS will also **update** the [status summary](https://github.com/AdinAck/SuperBMS/wiki/Interfacing-with-the-BMS#status-summary) at the corresponding index when requested.

## Finding the Problem
A **measurement error** could be a result of **4** possibilities:
- loose solder connections
- faulty op-amps
- faulty ADCs
- faulty battery

If an op-amp is **faulty** or **not** soldered properly, the op-amp could **saturate**, outputting around **8** volts. This exceeds the maximum voltage range of the inputs of the ADCs. When the ADCs read a voltage that is too high, the ADC will be **disconnected** from it's inputs, resulting in **floating** voltages to be recorded. The floating voltages are often close to **5** volts, or **0** volts, triggering a **measurement error**.

If the **battery** is damaged or faulty, it's voltages could **vary** greatly between measurements.

Rule out improper solder connections by **resoldering** the op-amps and ADCs, and using a **multimeter** or **oscilloscope** to confirm accurate voltages are being sent to the ADCs.

If the op-amps and ADCs are working, test the battery by putting it under **load**, and monitor the voltage **sag** of the battery.