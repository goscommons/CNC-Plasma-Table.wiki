1. Move to the extends of all axes. MAke sure that there are not any obstructions (dirt in the rails, drag chains caught up somewhere, uneven Y gantry plates' location, probe cable etc) 
2. Test the axes if they have accurate stepping. (They move the exact distance they supposed to) Move a specific distance and confirm with measureing tape
3. Find out the max speed the axes move and define it in grbl and in CAM. Maybe reduce to 80%


4. Check if the kerf that is cut is the same as the CAM setting. (So it can offset the paths correct)
5. Feed rate. Make 5 cuts of 6 inches each, with 10ipm difference. Start with 20ipm less than the suggested value. This has to be done for every material/thickness and wrote down. A Jet Tool for each ideal cut has to be made (etc. Steel 3/16" 50ipm, or Aluminum 1/4" 60ipm)
6. Cutting distance. Check for beveling on the side walls of the cut. Adjust the THC voltage. Wider top means the check voltage is too high, and the opposite
7. Pierce delay. The torch has to move just 0.1sec before the arc. 
8. Pierce height. Start with 0.2in and observe if the arc is wondering around. It should go right on the material
9. Pause at the end of the cut. Do we need it?
