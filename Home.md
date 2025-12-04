Welcome to the Universal-Microscope-LED-Driver-Boards wiki!

Hello There! This is a general GitHub project for creating a new "EMS", similar to the RMS but for electronics. We try to create the complicated and costly to prototype PCB designs for various discontinued microscopes with vintage electronics. We currently focus on illumination, but in the far future I wish to expand to CNC stages and a sub $100 c c mount camera module with wider compatibility.

Many of you may have seen my previous posts on the Microscopy Reddit community about working on a new 5amp LED driver for the BH2 BHTU series. To recap, these were some of the original "hardware objectives" of the project:

1) External USB-C Power Source with USBC-PD3.1
2) High CRI Single Emitter LED with min 400 lumens
3) Digital control port via PWM for future modifications
4) Fanless design
5) Use standard components in order to promote long lasting life
6) footprint no larger than 50mm x 50mm
7) Make diverboard on one 4L PCB, control circuitry like analog dimming, on/off handled on a seperate 2L board for adaptability

As of 12/3/2025 I have been able to accomplish 1,2,3,5,6. The driver currently is in a buck mode operating between 9-12V with fSW of 1.1mHz, however, I plan to decrease fSW to 600kHz at the cost of increasing LED ripple from 2.5% to around 5%. The current switching losses do not permit a fanless design, and I believe that at 600kHz and 5% ripple, even high speed video cameras will not be able to capture visible "flicker". The 1 channel driver design is centered around the TPS92642 which you can see [here](https://www.digikey.com/en/products/detail/texas-instruments/TPS92642QPWPRQ1/22147231?s=N4IgTCBcDaICoAUDKBOMA2ALBAugXyA).

The LED that is currently being used is the 4000K high CRI bin variant of the Nichia 519A V-1. The B35AM is an alternative option for a slightly different color profile more optimized for animal cells (or anything that favors red in general), albeit with a lower peak brightness of around 10-20% (do note that even at 20% brightness the 519A is already bright enough for 40x magnification at 0.65NA with a Olympus Abbe condenser)

The rough hierarchy is as follows:
4L Driver board, contains the 9V/12V power input and LED connector, does the voltage stepdown and current regulation
2L off-the-shelf USB-C trigger board, provides the 9V power to the driver board and negotiates with the external USB-C power brick for proper voltage
2L control board, this contains the On/Off switch, potentiometer for emulated analog dimming, and unpopulated connector for a PWM input

The current BOM cost that doesn't including any housing parts, heatsinks, or fans is around $30USD landed in the US. I am currently prioritizing the housing for the BHTU after completing the final stage of electrical testing. I am also planning on releasing the KiCad (v9) files on github as soon as I complete testing and encourage further community suggestions and modifications as I have received extensive requests for adapting the kit to work on scopes form Leica and Zeiss.

For future visions, I plan on creating a "daisy chain" of 3 of the driver boards connected to one controller board and a LED PCB with 3 distinct LEDs for epi-illumination and fluorescence. This will allow the user to select between 3 different LEDs.