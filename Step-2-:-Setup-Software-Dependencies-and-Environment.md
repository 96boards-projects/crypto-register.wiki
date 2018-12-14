## 1.1) OS Installation
Flash an OS onto the DragonBoard. Follow these [instructions](https://www.96boards.org/documentation/consumer/dragonboard/dragonboard410c/installation/)

## 1.2) Software Installation

### 1. Update / Upgrade

```python3
sudo apt-get update
```
```python3
sudo apt-get upgrade
```
DO NOT UPGRADE STEP if you are using latest Linaro Debian, it will make the OS unreachable!

### 2. Python AND Python3
Ensure that both python and python3 are both installed because some libraries only exist in python. <br />

### 3. Circuitpython bundle

```python3
python3 –m venv .env
sourse .env/bin/activarte
pip install circuitpython-build-tools
```

### 4. Sphinx documendation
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

### 5. Install python libraries
```python3
sudo apt-get update
```
```python3
pip3 install RPI.GPIO
```
```python3
pip3 install adafruit-blinka
```

### 6. Install thermal printer library
```python3
git clone https://github.com/adafruit/Adafruit_CircuitPython_Thermal_Printer.git
```
```python3
pip install setup.py
```
### 7. Install QRCode Library 

```python
pip install qrcode
```
Note that this needs to be installed for python2.7 because it is used with a printer library that prints the QR Code is in python
### 8. Install PyQt4 (UI Package)
```
sudo apt-get install python3-pyqt4
```

### 9. Install Bitcoin Library
```
pip3 install python-bitcoinlib
```

### 10. Install an Exchange API package 

You can use binance if you have a API key and password or CoinMarketCap

For Binance 
```
pip3 install binance
```

For CoinMarketCap
```
pip3 install coinmarketcap
```
Note that this is used to find the exchange rate and is not very quick. In order to change the API, find the function getTRXtoUSD() and replace that function with the new API. The binance API is already in the sourcecode, replace "import CoinMarketCap" with "import Binance" in src/src/Exchange.py
