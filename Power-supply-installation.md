# Power supply installation
## Solar panel
The solar panel has been installed on a wall close the the coop with 35° inclination to optimize light capture at my latitude.
The solar panel is connected to the entry of the PWM charge regulator
## PWM charge regulator
Its job is to regulate the entry voltage from solar panel to constant voltage compatible with lead battery charging, whatever the light intensity. In case not enough light is captured  by solar panel (at nights for example), it also prevents the battery sending back current to the panel. The PWM regulator has 3 connections: 
- the entry : receiving polarities from the solar panel
- the battery
- the load : in this case the robot to open/close the door of the coop 
PWM regulator is installed within the garden shed and protected from rain exposure and the 12V lead battery sits next to it.
## 12V Lead battery
The battery is 7Ah capacity, which is probably an over-kill for the project but makes sure that there is enough energy buffer available even if some days may be very dark and prevent full recharge. In winter and cold temperature, I envisage to insulate the battery a bit and prevent it to be too cold to function properly.
## The load
Load terminals of the PWM are connected to the power input of L298 bridge that can handle up to 35V at entry. The latter is also used to provide 5V power to the controller circuit (see in electronic connections).
