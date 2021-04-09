The ESP32 reads data from an analog sensor and sends the data over mqtt to an raspberry pi
The ESP has to connect to a WiFi network for mqtt to work

The analog-digital converter has a max resolution of 16 bit, but because of a lower resolution sensor we will just use an input where 1bit = 1mv as this is more than enough