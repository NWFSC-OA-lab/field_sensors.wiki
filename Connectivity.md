Our sensor system is designed to implement both Bluetooth communication and cellular communication. Currently, we have successfully implemented Bluetooth communication, and are working on implementing cellular communication.

**Bluetooth**

Our system uses DSD Tech's Bluetooth module to communicate with an android app. After data is collected, it is stored on the system's SD card. Once data is stored, the data can be requested from the android app. Requested data is sent using JSON packets over the Bluetooth connection. The android app will display the data in a readable format. From the android app, the data can be sent to an online server for further collection and processing.

**Cellular**

Cellular communication will require an additional shield component and SIM card. When the system has a cellular connection, data can be sent immediately to the online web server for display and processing. The cellular system is currently unfinished but has the goal of collecting data consistently for remote viewing.

**Web Server**

Our system is set up to send data from the android app to a web server via an internet connection. The app sends an HTTP request to a server, allowing the server to store data within a database.