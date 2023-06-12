Guide to full implementation. EE level.

**Code Modifications**

Our system code is stored in the [repository](https://github.com/NWFSC-OA-lab/field_sensors) connected to this wiki. [Shuckmaster](https://github.com/NWFSC-OA-lab/field_sensors/tree/main/ShuckMaster) is the main Arduino code for our project, it utilizes various default libraries and custom support files to control the microcontroller and its external components. [ShuckManager](https://github.com/NWFSC-OA-lab/field_sensors/tree/main/ShuckManager) is the main Android app code for our project.
* **ShuckMaster**: the ShuckMaster code is written in Arduino code (A subset of C/C++). It controls and receives data from any connected sensors, and sends that data to the Android app.
* **ShuckManager**: The ShuckManager code is written in Kotlin. It scans and connects to a nearby ShuckMaster module using Bluetooth. It can then request data from the system and display that data on the phone. Additionally, the code can be used to change the settings of the ShuckMaster module, as well as forward the data to the web server.

**Custom Sensor Implementation**

Our implemented PCB design includes headers for all unused ports on the Arduino mega. This allows implementation of an additional shield or sensors on top of the board. As such, any additional sensors that use standard input/output ports on an Arduino should be fully implementable on top of our design. See out [circuit design page](https://github.com/NWFSC-OA-lab/field_sensors/wiki/Circuit-Design) for our full PCB design.

**Extracting Data**

By default, data can be extracted from the associated Android app or the web server. Data is initially stored on the on-board SD-card in the form of JSON packets. When the data is requested by the android app, the requested packets are sent over Bluetooth to the app.

