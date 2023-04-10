Welcome to the Water-level-and-flow-sensors wiki!

## Required Hardware for this project
* Water Flow Sensor [Link](https://www.digikey.com/en/products/detail/seeed-technology-co.,-ltd/314150001/5488169?utm_adgroup=Seeed%20Technology%20Co.%2C%20LTD.&utm_source=google&utm_medium=cpc&utm_campaign=Shopping_DK%2BSupplier_Tier%201%20-%20Block%202&utm_term=&utm_content=Seeed%20Technology%20Co.%2C%20LTD.&gclid=CjwKCAiA_vKeBhAdEiwAFb_nrcscrt5Yn-gmOApdfXJRi9NRgYNUbjJ19yrBryGfQR-29vXJTKn68hoCc7EQAvD_BwE)
* LCD Screen 
* ATmega328P 
* Water Level Sensor [Link](https://www.amazon.com/Sensor-Module-Detection-Surface-Arduino/dp/B01N058HS6/ref=asc_df_B01N058HS6/?tag=hyprod-20&linkCode=df0&hvadid=198091640568&hvpos=&hvnetw=g&hvrand=7032538520477478165&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9015640&hvtargid=pla-350450658191&psc=1)
* Water Pump [Link](https://www.amazon.com/Gikfun-Submersible-Fountain-Aquarium-EK1893/dp/B07BHD6KXS/ref=asc_df_B07BHD6KXS/?tag=hyprod-20&linkCode=df0&hvadid=366337991413&hvpos=&hvnetw=g&hvrand=2863414697521157016&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9015640&hvtargid=pla-787003122719&psc=1&tag=&ref=&adgrpid=74513640845&hvpone=&hvptwo=&hvadid=366337991413&hvpos=&hvnetw=g&hvrand=2863414697521157016&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9015640&hvtargid=pla-787003122719)


## Interfacing with Sensors

* For this project I had to spend a lot of time investigating how to use external interrupts for the water flow sensor and Analogue to Digital conversion to read water level sensor. In order to read the water level sensor, I had to configure the ATmega328P interrupt to be triggered by rising edges of output signal. In order to convert the output signal into a useable metric we have to count how many rising edges there are within a time period. To accomplish this, I simply turn on interrupts for a single second and recording how many rising edges there were in that second. After that I would multiple the count by 60 and then divide by tube diameter constant to get a liter per hour metric. For the water level sensor, I convert the outputted analogue value to a 10 bit ADC value. I then use this ADC value to calculate a rough estimate of the water level percentage. The reason why I estimated the percentages is that the sensor values were very sensitive and would sometimes jump around due to water sticking to he sensor. 

# Import Pin Layouts 
- LCD_D4		B2 Arduino 10
- LCD_D5		B3 Arduino 9 
- LCD_D6		B4 Arduino 8  
- LCD_D7		B5 Arduino 7 
- LCD_RS		D7 Arduino 13 
- LCD_RW		B0 Arduino 11 
- LCD_EN		B1 Arduino 12

- Water Flow      C3 Arduino 3
  
- Water Level     C0 Arduino Analog 0

## Demo Video
- https://youtube.com/shorts/zsxJSWe1EZs

# Important Files
- compile_script.py -> Run this to compile all lib and main files. Can also be used to flash the 328 with latest software
- flowAndLevel.c -> File that demonstrates using all of hardware. LCD screen will print off current water flow rate(L/Hr) and the water level percentage of sensor. File has no control over water pump since I needed supply it with more than 5V to sufficiently move a measurable amount of water
- lib/HD44780_Settings.h -> File used to set LCD Pins
- lib/HD44780.c -> File used to change display of LCD.
