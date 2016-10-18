July 2016
Jotter Stationary
Jotter Mobile
Office Mobile
# Electronics:

## ESP8266 module - test audio processing

 1. receive audio and show on a serial monitor or websocket
 2. run DFT on the audio and get frequency bands
 3. determine what is meaningful
 4. create API to tell the ESP8266 what you want it to return and how many DFT samples, etc

## RF24L01 BLE module with attiny85 - test listen and transmit beacon data to serial monitor

 1. transmit beacon on one chip
 2. receive a beacon on one chip
 3. transmit and receive a beacon on a single chip
 4. create API to set the beacon ID to transmit, and to filter signals by a specific header

## IR module VS1838B transmitter - 

 1. transmit signal on one attiny85
 2. create API to tell it what the ID is and the transmit frequency/duration

## IR module VS1838B receiver - 

 1. receive signal on one attiny85
 2. create API to pass data along to main processor

## Main processor

### main chip - for now using arduino uno r3

move to cortex-m0 or cortex-m4
 1. build API to send and receive data from modules; I2C/TWI? or Serial

### Battery

 1. create circuit with battery charging circuit as arduino shield

### SD Card

 1. create circuit to save data as arduino shield

# Form:

## Feature-based Parametric Solid Modelers

- SolidWorks
- Fusion360
- FreeCAD

## Case for the Jotter Mobile

## Case for the Stationary Beacon

- bluetooth, RF24L01 + battery, battery charger, main processor with usb (32u4)

## Case for the Stationary Recorder

- bluetooth, RF24L01 + attiny85
- main processor (32u4) with usb
- SD card
- battery + battery charger)
- does not have IR or wifi or microphones

## Case for the Office Mobile