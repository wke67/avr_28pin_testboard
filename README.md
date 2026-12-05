# AVR 28-Pin Test Board

The board can use a 300/400 mil ZIF socket for Mega AVR devices in dual inline package, eg. avr64dd28. All dx, ex 28-pin DIL devices have identical pin-out. The board provides:
- USB-C 12 Mbit interface
- dual UART interface for simultaneous serial and UPDI access.
- 3.3v, 500mA power supply from USB
- reset circuitry compatible with Arduino IDE and HV UPDI
- status LED on port PA6
- user switch on port PA7
- 32768 Hz crystal connected to PF0/PF1

## Version 2.0

Add UPDI HV reset circuit for AVRx / Attiny devices. Works with avrdude > 8.1. Jumpers:
- ``HV enable`` -> close to enable step-up converter
- ``12/8V`` -> close for 8V
- ``HV UPDI`` -> close for RESET/UPDI sharing one pin, e.g. Attiny
