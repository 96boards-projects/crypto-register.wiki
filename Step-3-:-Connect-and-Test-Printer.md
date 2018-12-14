### Thermal Printer Setup
  
First, screw two wires (positive and negative) on to the Female DC power adaptor. Connect the positive port to the VH pin of the printer. Connect the ground to the GND pin. 

For more detailed instructions of how to hook up the thermal printer, look into [here](https://learn.adafruit.com/mini-thermal-receipt-printer/microcontroller) (labeled as product #2753) 


IMPORTANT:
- The ground pin from the power adaptor must also be connected to the ground pin of the Dragon Board
- Your power adaptor needs to supply at least 1.5A at 5V. Thermal printer requires a lot of power!

Since we used a USB Serial Port, we simply connect the USB port of the board to the USB connector. 

| USB Serial Port  | Thermal Printer |
| ------------- | ------------- |
| RX  | TX  |
| TX  | RX  |

IMPORTANT:
- We connected the TX and the RX opposite from what the USB Serial Port has labeled in order for it to work. However, this is highly unlikely for other cases. 
- J1 on the PCB acts as a reset button. Just use a wire to short them when you want to use the button feature. 


### Test Printing

For adafruit mini thermal printer git, there are two holes(J1). The J1 holes work as a switch for this printer. You have to short those as you connect a wire into the holes. Version number and baudrate number is printed out on the test printing.

**printer version number : 2.69
printer baudrate number : 9600**
(version number and baudrate number is different depending on the printer)

### Print receipt

In the thermal printer library that you downloaded, you can find example folder and file.

```python3
cd Adafruit_CircuitPython_Thermal_Printer
cd examples
vim thermal_printer_simpletest.py
```

You have to change the version number and baudrate number in the example file code.

This is the example code to activate the printer.

```
import adafruit_thermal_printer
import serial

ThermalPrinter = adafruit_thermal_printer.get_printer_class(2.69)

uart = serial.Serial("/dev/ttyUSB0", baudrate=9600, timeout=3000)
 
printer = ThermalPrinter(uart)

printer.warm_up()
```

After you change the information, test the code for printing.
```python3
python3 <file.py>
```