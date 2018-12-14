## Materials

### Main Processor
- 1 x Dragon Board 410C
- 1 x dragonboard sensor Mezzanine
- 1 x [12V 2A plug-in Adaptor](https://www.arrow.com/en/products/wm24p6-12-a-ql/autec-power-systems) (When purchases, comes with compatible power adaptor)
 
### Thermal Printer
- 1 x [Adafruit Thermal Printer Guts](https://www.adafruit.com/product/2753)
- 1 x [2.1mm Female DC Power adapter](https://www.adafruit.com/product/368) 
- 1 x [5V 2A power supply](https://www.adafruit.com/product/276) 
- 1 x [Nokia 5110 (PCD 8544)](https://www.adafruit.com/product/338)
  
### LCD Screen
- 1 x [PCD 8544 (Nokia 5110)](https://www.adafruit.com/product/338)
- 1 x [BSS138 4 Channel Bi-directional level shifter](https://www.adafruit.com/product/757) 
  
### Connector
  - 1 x USB to TTL Serial Cable
  - 1 x Breadboard 
  - 1 x 10k ohm resistor
  - 10 x male-female wire
  - 10 x male-male wire
  - 10 x female-female wire




## 1.2) Hardware Setup



### DragonBoard 410C Setup

Place the sensor Mezzanine on top, so it is fully covering the Dragonboard. Then connect the power adaptor on the Dragonboard to turn on.

IMPORTANT:
- DO NOT connect the Mezzanine while the Dragonboard is TURNED ON! It will short the circuit and break the board. 


## 2.2) Modules and Libraries

### 1. Update / Upgrade

```python3
sudo atp-get update
```
```python3
sudo apt-get upgrade
```
### 2. Circuitpython bundle

```python3
python3 –m venv .env
sourse .env/bin/activarte
pip install circuitpython-build-tools
```

### 3. Sphinx documendation
```python3
python3 –m venv .env
sourse .env/bin/activarte
pip install Sphinx-rtd-theme
```

After install, you have to activate this
```python3
cd docs
sphinx0-build –E –W –b html . _build/html
```

### 4. Install python libraries
```python3
sudo atp-get update
```
```python3
pip3 install RPI.GPIO
```
```python3
pip3 install adafruit-blinka
```

### 5. Install thermal printer library
```python3
git clone https://github.com/adafruit/Adafruit_CircuitPython_Thermal_Printer.git
```
```python3
pip install setup.py
```

## 2.3) Printing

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
## 2.4) Code
