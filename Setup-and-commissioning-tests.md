Below is a series of tests to do when implementing donuts on a new telescope:

   1. Make manual connections to camera and telescope
   1. Test PulseGuide and Imaging commands
   1. Set up the instrument specific configuration file
   1. Run the ```calibrate_pulse_guide.py``` script
   1. Add the results from calibration to the instrument specific configuration file
   1. Test ```acp_ag.py``` daemon in debugging mode with ```--debug``` (tests code structure)
   1. Test ```acp_ag.py``` daemon without debugging mode (check for orientation/scale errors, diverging etc)

Once all thee above checks out the system is working in the zeroth order. Further optimisation can be done by:

   1. Adding the coordinate frame rotations for non-perfect RA/Dec --> X/Y orthogonality
   1. Tweak the PID control loop coefficients to minimise the scatter in a guided run (needs automating!). 
