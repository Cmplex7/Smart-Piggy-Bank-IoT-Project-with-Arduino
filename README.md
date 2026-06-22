# Smart Piggy Bank IoT Project

An interactive IoT-based smart savings box built with Arduino. This project automates the process of saving money by detecting paper currency insertion, classifying the denomination based on color analysis, and displaying the real-time total balance.

## Key Features

* Automated Insertion Detection: Utilizes an Infrared (IR) sensor to detect when a paper bill is inserted into the bank.
* Denomination Classification: Integrates a TCS3200 Color Sensor to analyze the color spectrum of the inserted bill and determine its value.
* Real-time Balance Display: Features an LCD screen that updates and displays the current total savings immediately after a successful deposit.
* Hardware Integration: Demonstrates practical skills in wiring, sensor calibration, and embedded microcontroller programming.

## Hardware & Technologies

* Microcontroller: Arduino 
* Sensors: Infrared (IR) Obstacle Avoidance Sensor, TCS3200 Color Sensor
* Output: LCD Display (with I2C module)
* Language: C/C++ (Embedded)
* Circuit Design: Fritzing
* Documentation: Microsoft Word

## Project Structure

* SmartPiggyBank.ino: The core firmware source code containing the logic for sensor reading, data processing, and LCD output.
* Smart_Piggy_Bank.fzz: The Fritzing schematic file detailing the breadboard wiring and component connections.
* Bản báo cáo Project.docx: The comprehensive project report detailing the system architecture, component specifications, and testing results (in Vietnamese).

## Setup & Deployment

1. Clone the repository:
   git clone https://github.com/Cmplex7/Smart-Piggy-Bank-IoT-Project-with-Arduino.git

2. Hardware Assembly:
   Open the `Smart_Piggy_Bank.fzz` file using Fritzing to view the circuit diagram. Wire the Arduino, IR sensor, Color sensor, and LCD according to the schematic.

3. Software Upload:
   Open `SmartPiggyBank.ino` in the Arduino IDE. Ensure the correct board and port are selected in the Tools menu.
   Install necessary libraries (e.g., LiquidCrystal_I2C) if prompted.
   Compile and upload the code to the Arduino.

## Author
Tran Thanh Dat (CmpleX7)
