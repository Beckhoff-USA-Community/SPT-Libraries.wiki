#Overview
This is a collection of notes and screenshots for working with the XPT XPlanar component.

##Configuration with Config tool
Create the XPlanar with tiles, movers and Real-time settings.  Then export to PLC
![image.png](/.attachments/image-2caf1cea-6c2e-40ab-8f3f-14e2524129c3.png)

##Create Track Groups
In the NC Configuration, create Planar Track groups for each of your planned track segments
![image.png](/.attachments/image-b3625fa8-62f5-4484-a4a0-a3947c1340e0.png)

##PLC Program
Add a PLC Project with the following library references
- SPT Base Types
- SPT_XPlanar
- Tc3_PlanarMotion
- Tc3_Physics
- Tc3_XplanarStandard
- Tc3_PackML_V2 (if using SPT Framework)

###Application Parameters
Set the number of movers, track segments, and stations in the Params_XPlanar list of the Tc3_XPlanarStandard library
![image.png](/.attachments/image-1b937447-1116-4f97-92b7-63da49cec441.png)

###Application Layer PLC logic
- Create any necessary custom station function blocks by extending FB_XPlanarStationBase 
![image.png](/.attachments/image-04531fa9-3a49-498a-a0b5-f385f02919c6.png)

- For operation of a custom station, create and overwriting Execute method.  Make sure to add a SUPER call at the beginning to handle base station functionality
![image.png](/.attachments/image-de35d2f5-5d5d-43f2-b415-4cacad880fbb.png)

- Declare instances of the main XPlanar component as well as instances for each station
![image.png](/.attachments/image-caeeb38b-fd4a-4f8d-af37-3321f17fdb36.png)

- On initialization of the system setup all required station parameters.  **For proper operation you must assign the stations to an interface in the station array**
![image.png](/.attachments/image-f0295f04-72b2-40db-9cce-002a2f7668d5.png)

- On initialization of the system setup each track segment by adding all desired segment points and starting and ending segment interfaces if required
![image.png](/.attachments/image-d3fa2392-7058-4dad-ac66-6f2a0c6032c5.png)

###Additional notes for operation
- The CyclicLogic method of the FB_Component_XPlanar function block must be called every PLC cycle (*This happens inherently when using the SPT Framework*)
- The CyclicLogic method for each Station function block must be called every PLC cycle (*This happens inherently when using the SPT Framework*)
- On starting, call the enable methods in the following order
--EnableGroup()
--EnableMovers()
--EnableTracks()
- Once enabled you can perform any mover recovery actions required by the application.  
- Once mover recovery is complete you can call the RecoverStations() method to do a first pass registration 
for moves that are in a station.  This will squaure up the mover and join them to the appropriate track segment
- Once everything is initialized and enabled to "Run" the system simply call the Execute() method for each station.  This can be done using a FOR loop like below.
![image.png](/.attachments/image-9d3fe7a0-a49c-4903-b001-f8a630341ae7.png)
- For any simple stations that just use the FB_XPlanarStationBase and require no additional processing, simple set the StationComplete property to TRUE to send the mover to the next station.
![image.png](/.attachments/image-374db4e6-b93c-424e-9601-d468eef30897.png)

##Linking and Parameter Setup
###TcCOM 
XPlanar - Set Operation Mode to BasicSimulation if simulating
###Motion
Click on Axis group and link Movers to PLC
###Groups
Link XPlanar and Environment To PLC
Add all the tracks needed and Link to PLC
![image.png](/.attachments/image-fa5740ff-ce5d-4ec3-a2db-02fc351c1f99.png)