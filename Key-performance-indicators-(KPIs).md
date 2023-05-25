1. **Air Quality Monitoring Sensors Accuarcy**

   This KPI measures the output accuracy of weather stations.  
   Build 2 weather stations using Thingy: 52. The weather stations should interfact and report following air quality values using onboard sensors 
   LPS22HB, HTS221, CCS811 devices:  
       1. Pressure   
       2. Temperature, Humidity  
       3. Carbon dioxide (CO2) levels, Volatile Organic Compounds (VOCs).   
   All sensor values should be the processed values produced by the sensor libraries. The sampling time should be configurable and should range from 
   2s to 5 minutes. The sensor values must have an accuracy of 2 decimal places if possible. 

2. **Stability of Weather Station Connecticvity**

   This KPI measures the connection stability between each weather station.  
   The 2 weather stations should be able to establish a connection using bluetooth to exchange raw data from sensors with each other and ensure reliable 
   data transmission.

3. **Stability of Base Node Connectivity**

   This KPI measures the connection stability between weather stations and base node.  
   There must be a base node (e.g. ESP32 connected to PC) which should be used to request air quality sensor data from 2 weather station. The base node 
   should use Bluetooth Mesh technology to establish communication with all the weather stations.

4. **Power Consumption Level**

   This KPI measures the energy efficiency of the weather station.  
   The weather station should be able to run with minimum power consumption. It should be able to run on the given solar panel without charging the 
   Thingy: 52 board (e.g. does not need extra charge to Thingy:52).

5. **Consistancy of Web Dashboard**

   This KPI measures the functionaility of user interface.  
   A real-time updated web-based dashboard (e.g. tagio) for viewing air quality data must be implemented, which provides a user-friendly interface to 
   visualize and analyze the air quality information. The air quality sensor values should be uploaded to the online dashboard in a reasonable frequency.
   The web dashboard should update every second. 
