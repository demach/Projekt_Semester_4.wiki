The ESP32 handels the reading of analog sensors with and analog to digital converter with a 16 bit resolution.
The ADS1115 reads data from up to 4 analog sensors and sends them over mqtt to an mqtt-Broker (Raspberry Pi)
Only a resolution of 1bit = 1mv is used because the analog sensor doesn't provide a better resolution