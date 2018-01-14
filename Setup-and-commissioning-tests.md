Below is a series of tests to do when implementing donuts on a new telescope:

   1. Make manual connections to camera and telescope
   1. Make manual PulseGuide and Imaging commands
   1. Set up the instrument specific configuration file
   1. Run the ```calibrate_pulse_guide.py``` script
   1. Add the results from calibration to the instrument specific configuration file
   1. Confirm that Donuts class is set up correctly for imager
   1. Test ```acp_ag.py``` daemon in debugging mode with ```--debug``` (tests code structure)
   1. Test ```acp_ag.py``` daemon without debugging mode (check for orientation/scale errors, diverging etc)

Once all the above checks are done the system is working in the zeroth order. Further optimisation can be done by:

   1. Test guiding at different declinations (checking if cos(dec) is working). 
   1. Adding the coordinate frame rotations for non-perfect RA/Dec --> X/Y orthogonality
   1. Tweak the PID control loop coefficients to minimise the scatter in a guided run (needs automating!). 

# Commissioning on SPECULOOS (Io)

| Test | Results |
| ---- | ------- |
| Manual camera/telescope connections | OK |
| Manual PulseGuide and Imaging commands | OK |
| Set up instrument config | OK |
| Run ```calibrate_pulse_guide.py``` | OK |
| Update PulseGuide settings in config file | OK |
| Check Donuts class for imager | *Incomplete* | 
| Run ```acp_ag.py --debug``` around meridian/equator | OK |
| Run ```acp_ag.py``` around meridian/equator | OK | 
| Run ```acp_ag.py``` at different declinations | *Incomplete* |
| Test frame rotation for non-perfect orthogonality | *Incomplete* |
| Tweak PID loop coefficients | *Incomplete* |
