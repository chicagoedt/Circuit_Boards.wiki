# Rigid Printed Circuit Board Fabrication:

## Transfering the Circuit:

1. In PCB Designer export your finalized layout to the PostScript (.ps) file type. To do this go to File -> Export Layout... -> ps. Now make sure to check "mirror", otherwise your circuit will be inverted when you transfer it.

2. If you don't already have Gimp installed on your system you should install it by typing the following command in terminal.   
`sudo apt-get install gimp`
Once installed run Gimp, and go to File -> Open..., find your .ps file you exported and hit "open". Now enter the page number of the layer you would like to fabricate and press "Import". **It should be noted that it will be easiest if you open only one page at a time.** 

Now the layer you are going to fabricate will be in Gimp. Go to the toolbox menu and select the black box to change the color to green by pressing the green button just above the "reset" button, and press "Okay". Next press Shift + O and click on any of the black traces to select all of them. Now press Shift + B and select inside of any of the black traces to change them all to green (make sure that Affected Area (Shift) is set to "Fill whole selection" otherwise it will not replace all of the black with green).

Next, save the file as whatever you want, but be sure to have the .ps extension.

Repeat this process for each layer of the board.

3. Open up your saved .ps file that has green traces and print it. With the printed page take the dark blue or light blue transfer paper (whichever you prefer) and cut a piece that is just slightly larger than your circuit board dimensions and tape it, shiny side facing up, to the paper just over the circuit, make sure none of the tape overlaps where the image will be printed. Now place the paper back into the printer and print the layer again. **Be sure not to touch the shiny side.  **

4. Cut out a copper board to the size of the layed out circuit.

5. Using steel wool scrape/clean the side of the board you are going to etch doing so in a circular pattern, this will removed the ayer of oxidation from the copper board. The board should be entirely shiny, now clean the shiny side of the board with soap and water found at the sink in rear of the shop on the Civil engineering side. Once washed the board should be dried using a clean cloth, or towel. Be sure to remove all moisture from the board, otherwise the transfer may not take.

6. Remove the transfer paper from the page and place it, face down, on top of the shiny side of the copper board. Cut any excess of the transfer paper to prevent issues in the next step. **Do not tape the transfer to the copper board to prevent transfer issues.**

7. Power on the Apache laminator by flipping the switch on the back of the unit. Once the unit is on set the temperature to 379°F, wait for the laminator's "Ready" light to turn on. With the transfer paper on top of the copper board feed it into the rollers. When the board with transfer paper goes all the way through and makes a pop as it comes out the other end hold the "Rev" button and feed it in backwards until the audible pop again, let go of the "Rev" button and feed the board back, repeating the process several more times.

8a. If the **light blue paper** was used then the board will need to be placed in water for around one minute after laminating to allow the transfer paper to let go. Now remove the transfer paper to view the traces. 

8b. If the **dark blue paper** was used then the board should be left out to cool down, once cooled to a reasonable temperature remove the transfer paper to view the traces. 

9. Set the temperature of the laminator to 000°F and let the unit run for around 30-40 minutes to cool down before being shut off. 

10. Correct any mistakes in the transfer with a permanent marker.

***

## Etching:

***
***
***

# Flexible Printed Circuit Board Fabrication:
No flexible circuit boards have been built due to low demand for these in shop. 