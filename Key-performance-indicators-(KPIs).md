1. **Air Quality Monitoring Sensors Accuarcy**

   Build 2 weather stations using Thingy: 52. The weather stations should interfact and report following air quality values using onboard sensors 
   LPS22HB, HTS221, CCS811 devices:  
       1. Pressure   
       2. Temperature, Humidity  
       3. Carbon dioxide (CO2) levels, Volatile Organic Compounds (VOCs).   
   All sensor values should be the processed values produced by the sensor libraries. The sampling time should be configurable and should range from 
   2s to 5 minutes. The sensor values must have an accuracy of 2 decimal places if possible. 

2. **Weather Station Network Connectivity**

   The 2 weather stations should be able to establish a connection using bluetooth to exchange raw data from sensors with each other and ensure reliable 
   data transmission.

3. **Base Node Connectivity**

   There must be a base node (e.g. a desktop) which should be used to request air quality sensor data from 2 weather station. The base node should use  
   Bluetooth Mesh technology to establish communication with all the weather stations.

4. **Data Transmission and Storage**

   This task involves establishing a reliable data transmission mechanism between the monitoring stations and a central data storage location, and 
   validate the data transmission process to ensure accurate and timely data transfer from the monitoring stations to the central storage location.

5. **Able to Upload and View Data Using Online Dashboard**

   A real-time updated web-based dashboard for viewing air quality data must be implemented, which provides a user-friendly interface to visualize and 
   analyze the air quality information.

