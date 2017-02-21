# Hardware

Budu vycházet z modulu [Nodemcu-devkit](https://github.com/nodemcu/nodemcu-devkit-v1.0). 

![Nodemcu-devkit pinout](https://github.com/vagovszky/iot/blob/master/images/hardware/nodemcu_pins.png)

## ESP12-F

Nodemcu vychází z tohoto modulu [ESP12-F](http://www.esp8266.com/wiki/doku.php?id=esp8266-module-family)

![ESP12-F pinout](https://github.com/vagovszky/iot/blob/master/images/hardware/esp12_pindef.png)

### Interní schema ESP12-E (reverseengineering)

![ESP12-E interni schema](https://github.com/vagovszky/iot/blob/master/images/hardware/esp12e_int_schema.png)

## Piny, které se dají použít - budou vyvedeny

* ADC0 - **ANO**
* GPIO10 - **NE** (spi flash)
* GPIO9 - **NE** (spi flash)
* MOSI - **NE** (spi flash)
* CS - **NE** (spi flash)
* MISO - **NE** (spi flash)
* SCLK - **NE** (spi flash)
* EN - **NE** (není třeba)
* RST - **ANO** (reset v LOG 0)
* GPIO16 (WAKE) - PRO SLEEP MODE PROPOJENO S RST **ANO**
* GPIO5 - **ANO**
* GPIO4 - **ANO** 
* GPIO0 (MÓD) - **NE** - URČUJE ZDA BĚŽÍ V MÓDU PROGRAMOVÁNÍ / BĚH
* GPIO2 - **NE** STATUS LED
* GPIO14 - **ANO**
* GPIO12 - **ANO**
* GPIO13 - **ANO**
* GPIO15 - **NE** (VŽDY V LOG 0)
* GPIO3 (RX) - **ANO** 
* GPIO1 (TX) - **ANO**

## Schema - rev. 1

![Schema](https://github.com/vagovszky/iot/blob/master/images/hardware/schema.png)

## Deska plošných spojů - rev. 1

![Deska](https://github.com/vagovszky/iot/blob/master/images/hardware/board.png)

## Osazovací plánek, rozměry

![Osazovák](https://github.com/vagovszky/iot/blob/master/images/board/osaz.png)

## Seznam součástek

* [Seznam použitých součástek](https://github.com/vagovszky/iot/blob/master/documents/BOM.txt)
