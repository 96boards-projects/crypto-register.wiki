## 1.1) Software Installation

In order to run the application begin with installing the following packages :

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.) Ensure that both python and python3 are both installed because some libraries only exist in python. <br />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.) Install thermal printer library <br />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.) Install qr code library <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pip install qrcode`<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Note that this needs to be installed for python2.7 because it is used with a printer library written in python

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.) Install PyQt (UI library) <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`sudo apt-get install python3-pyqt4`<br />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5.) Install bitcoin library for algorithms needed for TronAPI <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pip3 install python-bitcoinlib`<br />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.) Install CoinMarketCap library <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`pip3 install coinmarketcap`<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Note that this is used to find the exchange rate and is not very quick. In order to change the API, find the function getTRXtoUSD() and replace that function with the new API. The binance API is already in the sourcecode, replace "import CoinMarketCap" with "import Binance" in 

## 1.2) Running the Application

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.) Clone the repository<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`git clone https://github.com/96boards-projects/crypto-register.git`<br />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.) Move to the correct directory<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`cd src`<br />

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.) Run Application<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`python3 main.py`<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note that this needs to be installed for python2.7 because it is used with a printer library written in python


## 1.3) Make an account

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.) Click on Register<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.) Enter your information<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.) (Optional) The current app writes user info to a json file. If a database needs to be connected, then do it under /src/src/Login.py<br />