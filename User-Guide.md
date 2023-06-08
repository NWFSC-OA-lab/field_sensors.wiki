Basic steps to build and implement. Average User Level.

**Construction Steps**

* **Arduino Hardware:**

Ordering PCBs:

To order PCBs, simply upload the ‘Intertidal PH 2.0 Gerbers.zip’ file to JLCPCB. Leave the settings at default, and if you would like to use a stencil add that to the order here


Assembling SMD Components:

The design features a single SMD component, the humidity sensor. This part must be assembled first. 

1. Place the board on a clean, flat surface that can get hot. 

2. If using the stencil, line up the hole in the stencil with the footprint and secure with tape or similar. 

   a. Apply a small amount of solder paste to the footprint hole (enough to fill up the gap completely

   b. Using a razor, squeegee, old credit card, or something similar, scrape over the hole until it is completely filled to being flat with the top of the stencil. 

   c. Remove the stencil, and ensure the application is even and consistent. If it is not, clean off with rubbing alcohol and repeat

3. If not using the stencil, place a small amount of solder paste onto the pads with a toothpick or similar

4. Place the part on the board, carefully aligning the pins to their pads and ensuring the notch in the ground pad lines up with the footprint. 

5. Apply hot air to the board until the solder can be seen wetting to the pins. 

6. Examine with a microscope/magnifying glass and clear any shorts with solder wick. 


Assembling Through Hole Components: 

1. For the resistors, capacitors, and barrel jack, simply place the leads through the holes, solder, and trim the excess lead with flush cutters

2. For all other components, use female pin headers so components can be removed easily. 

   a. When soldering pin headers, first do a test placement of all the headers, using full ones wherever possible and trimming them down to fill the gaps where necessary. Make sure the headers sit flat on the board (you may need to trim down/sand down the edges on some).
 
   b. Going through each header one at a time, solder a single pin down to each separate header. This will keep it in place. 

   c. Ensure all headers are sitting flat against the board, and if this isn’t the case, re melt the solder joint holding the header in place and push it flat. 

   d. Solder the rest of the pins. 

   e. On headers that will connect to the arduino, leave the extra pin length so you can plug the device into the arduino. On the headers for actual parts, trim the excess length with flush cutters. 

To finish up, clean any residues on the board with rubbing alcohol and make sure all parts fit properly. 


* **Durafet Probe:**

* **Pico-pH Probe:**

* **Conductivity Probe:**
![](https://github.com/NWFSC-OA-lab/field_sensors/blob/main/images/Conductivity%20sensor%20connections.PNG)

**Cellular Implementation Steps**

We are Currently in the progress of implementing cellular connectivity. Implementation details will be added when our cellular connectivity is functional.

**Arduino Code Steps**

1. Connect completed hardware system to a computer through the Arduino's USB type B port.
2. Ensure you have installed the [Arduino IDE](https://www.arduino.cc/en/software).
3. Download the full folder of [ShuckMaster Arduino Code](https://github.com/NWFSC-OA-lab/field_sensors/tree/main/ShuckMaster) from GitHub. Open the shuckmaster.ino file.
4. Ensure you have installed the necessary Arduino libraries.

      a. In the Arduino IDE, navigate to Tools > Manage Libraries

      b. Install the following libraries: Adafruit ADS1X15, RTCLib
5. In the Arduino IDE, go to Tools > Board, and ensure it is set to "Arduino Mega or Mega 2560"
6. Also check that Tools > Ports is set to the COM port assigned to your board.
7. Click the upload button in the upper left corner of the Arduino IDE.

**Android App Steps**

**Durafet Calibration** Written By: Paul McElhany 2022.05.24

1. Put enough tris buffer in a beaker that you can suspend the fully submerged.
1. Put the beaker of tris in a water bath with a stable temperature. It is best if this temperature is near the temperature range where the Durafet will be deployed.
1. Suspend the Durafet in the beaker of tris
1. Wait at least 20 minutes for the Durafet temperature and pH voltage reading to stabilize.
1. Record the temperature in the beaker of tris with a reference thermometer. Check the temperature regularly to make sure the temperature remains stable. If temperature is not stable, fix the water bath.
1. Record the pH voltage reading from the Durafet using ph volatage reading device (e.g. arduino with A to D module, labjack with labview, etc.). Record for sufficient duration to smooth out transient noise as in a regular pH reading. Watch the voltage readings for several minutes to before recording data to make sure it is stable. If it is not stable, wait an little longer for the probe to reach equilibrium and check that water bath is stable.
1. Record the uncorrected Durafet temperature reading from the temperature reading devise (e.g. arduino with A to D module, labjack with labview, etc.)
1. Calculate the pH of the Tris at the observed tris temperature measured with the reference thermometer (step 5) using the “tris” function in the R seacarb function. The relationship between temperature and tris pH is shown in figure 1. In the range 10-15°C, the relationship can be approximated by the linear function.

         tris_ph = (-0.03348)t + 8.91597
1. Use the reference thermometer temperature, the pH voltage reading and the calculated tris pH as input parameters for the pH calibration of the sensor.
1. Use the difference between the reference thermometer reading the uncorrected temperature reading from the Durafet as an offset correction factor for the Durafet temperature calibration. The correction function is simply:

             Corrected_durafet_t = uncorrected_durafet_t + correction_factor
          
   Note that the correction factor can be positive or negative.



**Pico-pH Calibration** (TO BE UPDATED when we implement the pico-pH probe, need to include how to set calibration mode on software side.)

The Pico-pH sensor can be calibrated with a 1-point calibration, a 2-point calibration, and a pH-offset adjustment. The 1-point calibration is required and uses highly acidic conditions of pH < 3. The 2-point calibration is highly recommended and uses both highly acidic conditions with pH < 3 and highly basic conditions with pH > 10. The pH-offset adjustment is used for a complex medium and uses a solution within the range of pHs that you expect to measure. The one- and two-point calibrations use dissolvable tablets sold by PyroScience to create the solutions. For best measurement results, PyroScience recommends at least a 2-point calibration before each measurement.

1. Open the PyroScience pH buffer capsules with pH 2. Dissolve the capsule in 100 mL demineralized water and mix well.
   -It is recommended to calibrate at a temperature similar to what you will be measuring
2. Place the sensor in the solution and ensure it is completely immersed and no bubbles are near the sensor.
3. If the sensor was previously stored in dry conditions, leave the sensor in the solution for at least 60 minutes.
4. If the sensor was not previously being stored in dry conditions, let the sensor soak until the stable sensor signal is received from the device. It is recommended to soak the sensor for at least 15 minutes regardless of the sensor output.
5. If you will be using a second calibration point, repeat steps 1-4 with an 11-pH buffer capsule.

**Conductivity Probe Calibration**

The conductivity probe can be calibrated in either UART or I2C mode, but UART mode is recommended. The probe can be calibrated in one mode, then switched to the other if needed. The probe must first use a dry calibration, then either a one- or two-point calibration. The conductivity probe has an automatic temperature compensation but can also be calibrated to have a more accurate temperature compensation.