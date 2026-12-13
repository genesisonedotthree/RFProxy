# RFProxy
Building a 433MHz Transceiver on ESPHome for Radio frequency integration

Wiring (ESP32-C6 ↔ CC1101)

CC1101 Pin	ESP32-C6 Pin	Funktion
VCC	3V3	power supply (Careful: Never use 5V!)
GND	GND	Groun
SCK	GPIO6	SPI Clock
MOSI (SI)	GPIO7	SPI Data Out
MISO (SO)	GPIO2	SPI Data In
CSN (CS)	GPIO10	SPI Chip Select
GDO0	GPIO4	Sending data (TX)
GDO2	GPIO5	Receiving data (RX)
