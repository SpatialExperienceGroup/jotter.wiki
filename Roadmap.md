July 2016
Jotter Stationary
Jotter Mobile

ESP8266 module - test audio processing
 1. receive audio and show on a serial monitor or websocket
 2. run DFT on the audio and get frequency bands
 3. determine what is meaningful
 4. create API to tell the ESP8266 what you want it to return and how many DFT samples, etc

RF24L01 BLE module with attiny85 - test listen and transmit beacon data to serial monitor
# transmit beacon on one chip
# receive a beacon on one chip
# transmit and receive a beacon on a single chip
# create API to set the beacon ID to transmit, and to filter signals by a specific header

IR module VS1838B transmitter - 
# transmit signal on one attiny85
# create API to tell it what the ID is and the transmit frequency/duration

IR module VS1838B receiver - 
# receive signal on one attiny85
# create API to pass data along to main processor

Main processor
main chip - for now using arduino uno r3
move to cortex-m0 or cortex-m4
# build API to send and receive data from modules; I2C/TWI? or Serial

Battery
# create circuit with battery charging circuit as arduino shield

SD Card
# create circuit to save data as arduino shield