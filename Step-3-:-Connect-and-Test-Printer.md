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
