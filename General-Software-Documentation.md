1. MATLAB version and dependencies
MATLAB 9.12 (2022a)
Dependencies:
-	Instrument Control toolbox for serial communication

To run the software without having to install MATLAB, first install the MATLAB Runtime library for version (R2022a (9.12)) freely available here: https://www.mathworks.com/products/compiler/matlab-runtime.html. We also included an installer for the Runtime library in our package (Executables/Runtime_installer), launching this application will install the necessary libraries in the Program Files of the computer. After installing Runtime, the executable file corresponding to the desired experimental framework can be run to launch the GUI (Executables/exe_files). Launching the GUIs in this manner will take somewhat longer but the result is identical to using MATLAB.

2. Arduino MEGA libraries
-	MsTimer2.h
-	TimerThree.h
-	Wire.h
-	Adafruit_BusIO
-	Adafruit_GFX.h
-	Adafruit_IS31FL3731.h
-	Adafruit_MCP4728.h
-	Adafruit_MCP4725.h
-	Servo.h
-	Servo Hardware PWM

3. Arduino DUE libraries
-	Wire.h
-	Tone.h 

4. Example MATLAB to Arduino MEGA communication
To instruct the Arduino Mega to open Valve C use the following command:

`write(arduino,['k' 1 1] “uint8”);`

This writes 3 bytes to the Arduino serial port:
‘k’   	to indicate that this is a valve operation
1	to indicate that it is the Center valve
1	to indicate that the valve is to be opened

The Arduino first receives the ‘k’ and decodes it and reads two more bytes (temp_byte and temp_byte1). temp_byte determines which of the three valves is to be operated on, then temp_byte1  determines whether the valve is to be opened or closed.

When Arduino Mega receives serial data from Matlab it decodes the first byte of the data as follows. Depending on the byte it proceeds with further reads and processing.

```
// valve control
            if (inChar == 'k')
            {
              while (!Serial.available()) {}
              temp_byte = Serial.read();
              while (!Serial.available()) {}
              temp_byte1 = Serial.read();
              
              if (temp_byte == 0)   // 0 is left valve
              {
                if (temp_byte1 == 1)
                  digitalWrite(RewardL, HIGH);
                  else
                  digitalWrite(RewardL, LOW);
              }
              else if (temp_byte == 1)   // 1 is center valve
              {
                if (temp_byte1 == 1)
                  digitalWrite(RewardC, HIGH);
                  else
                  digitalWrite(RewardC, LOW);
              }
              else     // 2 is right valve
              {
                if (temp_byte1 == 1)
                  digitalWrite(RewardR, HIGH);
                  else
                  digitalWrite(RewardR, LOW);
              }
              return;
            }
```

5. Arduino LED panel operation
The system uses three Adafruit_IS31FL3731 LED light panels. These panels contain 16 rows and 9 columns of LED’s. Each LED can be turned on or off individually. The panels contain 8 pages of memory, i.e. 8 grids of patterns can be saved and controlled as pages of patterns.

Here is one example of how to initialize the left LED panel for use.
```
////left panel
  write_panel_pageL(6,9,ystart,ystop,0,light_pattern_brightness); 
  write_panel_pageL(12,15,ystart,ystop,1,light_pattern_brightness); 
  write_panel_pageL(0,15,0,ystop,2,0); 
  write_panel_pageL(5,9,3,6,pg_small,0); // small panel
  write_panel_pageL(0,15,0,ystop,pg_full,light_pattern_brightness);
  write_panel_pageL(0,3,ystart,ystop,5,light_pattern_brightness);     
  write_panel_pageL(0,15,0,ystop,6,0); // small panel
  write_panel_pageL(0,15,0,ystop,pg_dark,0); //dark
```
Where:
light_pattern_brightness contains the brightness value
pg_small = 3, the page number for a small pattern
pg_full     = 4, the page number for a full pattern (all turned on)
pg_dark   = 7, the page number for the dark page (all turned off)
ystart       = 0, the start y column for filling the patterns
ystop       = 8, the stop y column for filling the patterns

this code creates the following 8 pages for the panel: 
page0 pixels inside columns 6-9 and rows from 0-8 to brightness value
page1 pixels inside columns 12-15 and rows from 0-8 to brightness value
page2 pixels inside columns 0-15 and rows from 0-8    to 0 (all pixels off)
page3 pixels inside columns 5-9 and rows from 3-6 to brightness value
page4 pixels inside columns 0-15 and rows from 0-8 to brightness value (all pixels on)
page5 pixels inside columns 0-3 and rows from 0-8 to brightness value
page7 pixels inside columns 12-15 and rows from 0-8 to 0 (all pixels off)
page8 pixels inside columns 12-15 and rows from 0-8 to 0 (all pixels off)

Once the panels have been initialized, they can easily be controlled with simple commands
For example:
ledmatrixL.displayFrame(pg_dark);         	turn off all pixels in the left panel
ledmatrixR.displayFrame(pg_full);	turn on all pixels in the right panel
ledmatrixL.displayFrame(pg_small);	turn on pixels (5-9,3-6) in the left panel

6. Auditory signal generation with Arduino DUE
The sine generation uses a 32-point lookup table created by the following code Arduino code:
```
SAMPLES = 32;
CEILING = 4096

void CreateSineWaveTable0() {
 for(int i = 0; i < SAMPLES; i++) 
  {
       tfl =  CEILING/2 + (CEILING/2)*sin(float(2*3.1416)*float(i+1)/SAMPLES);
       temp = round(tfl);
       if (temp>(CEILING-1))
          temp = CEILING-1;
      wav0[i] = temp;
  }
}
```
Two tables are generated, one for DAC0 and one for DAC1.
To produce a sinewave all the samples are sent to DAC0 or DAC1 at a certain rate (at about 64 kHz to produce 2 kHz tone and about 1 MHz to produce 32 kHz tone). that determines the final output frequency of the signal.

The table in graph form:
![image](https://user-images.githubusercontent.com/59070425/234400408-b736237d-b489-404a-ac03-f1a157770bc4.png)

The samples are not explicitly written to the DAC but are transferred via DMA (Direct Memory Access). The DMA cycle (32 samples in this case) repeats and continues until it is stopped by a command.
Noise is produced in a similar fashion. The signal table is now larger, 8192 samples of random values and the sampling rate is set to 3 kHz. The noise signal repeats after every 8192 samples and as a result is periodic.

7. Arduino MEGA to DUE communication

```
Wire.beginTransmission(9); // transmit to device #9
Wire.write(lrflag);              // sends x 
Wire.write(freq);              // sends y 
Wire.write(skip);              // sends skip 
Wire.endTransmission();    // stop transmitting
```

When serial transmission from MEGA is detected, the DUE uses the following code:
```
x = Wire.read();    	// read one byte
y = Wire.read();   	// read one bye
skip = Wire.read();     // read one bye

If y = 2 and x = 1  noise on DAC0
If y = 2 and x != 1  noise on DAC1
If y != 2  and skip = 1  and x = 1    2kHz   on DAC0
If y != 2  and skip = 1  and x = 2    2kHz   on DAC1
If y != 2  and skip = 2  and x = 1    4kHz   on DAC0
If y != 2  and skip = 2  and x = 2    4kHz   on DAC1
If y != 2  and skip = 3  and x = 1    6kHz   on DAC0
If y != 2  and skip = 3  and x = 2    6kHz   on DAC1
If y != 2  and skip = 4  and x = 1    8kHz   on DAC0
If y != 2  and skip = 4  and x = 2    8kHz   on DAC1
If y != 2  and skip = 6  and x = 1    12kHz   on DAC0
If y != 2  and skip = 6  and x = 2    12kHz   on DAC1
If y != 2  and skip = 8  and x = 1    16kHz   on DAC0
If y != 2  and skip = 8  and x = 2    416Hz   on DAC1
If y != 2  and skip = 12  and x = 1    24kHz   on DAC0
If y != 2  and skip = 12  and x = 2    24kHz   on DAC1
If y != 2  and skip = 16  and x = 1    32kHz   on DAC0
If y != 2  and skip = 16  and x = 2    32kHz   on DAC1
```