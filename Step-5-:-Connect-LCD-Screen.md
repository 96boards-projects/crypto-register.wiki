
### LCD Screen Setup

Place the sensor Mezzanine on top, so it is fully covering the Dragonboard. Then connect the power adaptor on the Dragonboard to turn on.

IMPORTANT:
- DO NOT connect the Mezzanine while the Dragonboard is TURNED ON! It will short the circuit and break the board. 

The LCD screens needs 3.3V, which is not supplied from the Dragonboard. (1.8V and 5V only) There are three ways to connect the LCD. First, use the 3.3V pins from the Mezzanine board to connect to the LCD screen. Second, use only 3.3V pin and Ground to use it for the reference for level shifter. Third, from the 5V of Dragonboard, simply create a voltage divider circuit to drop the voltage from 5V to 3.3V. 

The first option would be the best choice. However, the team did not have enough time to do proper research on the sensor Mezzanine to have a full understanding of how to use the 3.3V signal pins. So, we decided to stick with second option. The third option does not establish a proper connection between the LCD and the board. It works for now, but might run into problems when the component is changed to something that requires more power. 

For more hookup guide, look into [Sparkfun’s Level Convertor hookup guide](https://learn.sparkfun.com/tutorials/bi-directional-logic-level-converter-hookup-guide/all). (Although it’s from Sparkfun, it works well with any level shifter)


The High Voltage side is connected to the Dragonboard

| Dragonboard  | Thermal Printer |
| ------------- | ------------- |
| GND (pin 2)  | GND  |
| 5V  | HV  |
| Pin 8  | B1 |
| Pin 14  | B2  |
| Pin 24 | B3  |
| Pin 26  | B4  |
| 3.3V | LV  |

One thing to note is that the GND of HV and LV side need to be wired. 


To connect the Level shifter to LCD screen, 

| Level Shifter | LCD Screen |
| ------------- | ------------- |
| GND  | GND  |
| LV | VCC  |
| A1  | CLK  |
| A2  | DIN  |
| A3  | D/C  |
| A4  |  CS |
| 3.3V from Board |  RST |
| NC  | LED  |

You should place 10k ohm resistor betwwen the 3.3V from the board and RST.
CLK and DIN must be Clock and Serial Data In (MOSI) respectively, but D/C and CS can be any GPIO Pin. Note that RST is connected directly to the board meaning it is always stated HIGH. The LCD cannot use it’s RESET purpose, but it works, so don’t worry!