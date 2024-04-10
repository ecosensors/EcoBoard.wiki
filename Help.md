# Board
What | Description
--- | ---
href | the analog reference pin. Normally the reference voltage is the same as the chip logic voltage (3.3V) but if you need an alternative analog reference, connect it to this pin and select the external AREF in your firmware. Can't go higher than 3.3V!
SWCLK & SWDIO | These pads on the bottom are used to program the chip. They can also be connected to an SWD debugger.

# SD
What | Description
--- | ---
carddetect | #7 Used as the MicroSD card CD (card detect) pin. If you want to detect when a card is inserted/removed, configure this pin as an input with a pullup. When the pin reads low (0V) then there is no card inserted. When the pin reads high, then a card is in place. It will not tell you if the card is valid, its just a mechanical switch
chipselect | #4 Used as the MicroSD card CS (chip select) pin
# BME280
 What | Description 
---| ---
seaLevelPressure| However, you can only really do a good accurate job of calculating altitude if you know the hPa pressure at sea level for your location and day! The sensor is quite precise but if you do not have the data updated for the current day then it can be difficult to get more accurate than 10 meters. Pass in the current sea level pressure in hPa - so the value will be somewhere around ~1000. You can also test with the generic 1013.25 value.