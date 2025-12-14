# About the SCD4x
The SCD40 and SCD41 are nearly identical to each other and are actually two distinct sensors in one. Inside the metal cover is a NDIR (non-dispersive infrared) CO2 sensor paired with a SHT20 temperature plus humidity sensor. The temperature and humidity values are used by the CO2 sensor to adjust the CO2 reading for the current conditions. This sensor was one of the first compact, low power, yet accurate CO2 sensors available.

# Using the SCD4x in your projects
## Performance
The sensors come from the factory set to auto-calibrate. What this means is that the sensor is assumed to be exposed to ambient (outdoor) air on a regular basis. This allows it to establish a baseline value to compare against the current conditions. If the sensor is left 100% in indoor air, the value will slowly drift towards higher numbers since it is using a non-ambient reading to set the minimum level. For my personal use, I keep them 100% running indoor and so switch them to use a fixed calibration. Part of this library makes it easy to set this fixed calibration value and from then on, the readings will stay accurate for a long time.

## Power Usage
One of the great benefits of the SCD4x sensor is its low power usage, at least compared to older sensors. The average power used by the sensor is low, but there are significant current spikes when it uses a heating element in the humidity sensor and the IR laser in the CO2 sensor. For this reason, it is unwise to use this sensor in systems running from a CR2032 coin cell battery since it can't deliver the necessary current when the sensor is active.
