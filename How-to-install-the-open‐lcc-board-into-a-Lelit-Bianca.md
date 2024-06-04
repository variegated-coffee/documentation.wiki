# How to Install the open-lcc board into a Lelit Bianca

## Tools and other stuff you will need
- Soldering station
- Non conductive tape for display connector
- Double sided Tape for display
- 2 Omron B3S-1000 buttons
- Display (this guide is using CH147QV01A Color-TFT)
- A wifi antenna for the ESP-32 (this guide is using the recommended AFAG2220-SW2 antenna) 

- A coin or big flat screwdriver to remove the tank
- PH1 and PH0 (cross) screwdriver
- Needle nose pliers can help
- Big towel or soft mat to prevent scratches on the machine body when laying th machine onto the table
- Multiple towels (Water can drip if you rotate the machine)

---
## Prepare the open-lcc board, Soldering all the parts

1. Solder the display
2. Add some isolative tape on the exposed connections
3. Solder the two buttons (Omron B3S-1000 or similar) onto the board on position SW1 and SW2
4. Add some doublesided tape and some spacer (~1.5mm) for the display (It should also work without the spacer). Then bend the display onto the double sided tape.

Solder the components             |  Add double sided tape (and spacer)
:-------------------------:|:-------------------------:
![](https://github.com/variegated-coffee/documentation/blob/main/pictures/PCB_Step1.jpg)  |  ![](https://github.com/variegated-coffee/documentation/blob/main/pictures/PCB_Step2.jpg)

5. Solder the TE 280372-1 header (You can use a standard 2.54 mm pin header instead, but this is highly recommended). Note the orientation of the connector. It shall be the same as seen in the picture below.
![](https://github.com/variegated-coffee/documentation/blob/main/pictures/PCB_Step3.jpg)

---
## Replace the original lcc with the open-lcc

Generally to remove the original LCC you can follow the steps in [this video](https://www.youtube.com/watch?v=e3HMpGbFzgA) from Lelit.
Watch out to not scratch the outer surface of your lelit, as this can happen very quickly. Use a soft mat or a towel to protect the covers if you turn the machine on its sides.

Lets start:

1. Remove the watertank from the the machine, there is no need to remove it completely. You can leave the tubes attached to the machine. Remove all other screws on the top:

Remove the screws and tank|  Top removed
:-------------------------:|:-------------------------:
![](https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step1.jpg)  |  ![](https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step1_1.jpg)

---

2. Rotate the machine to its back and remove the 2 front feet by turning them counterclockwise. Untight the marked screws on the bottom so it is possible to slide the cover away.<br />

<img
src="https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step2.jpg"
width="800"
/>

---

3. Rotate the machine 180°. And remove the back cover.<br />

<img
src="https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step3.jpg"
width="800"
/>

---

4. Mount the feets again rotate it to its upright position<br />

<img
src="https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step4.jpg"
width="800"
/>
---

5. Untighten the two orange marked screws on the LCC bracket. Remove the red marked screw. (Be carefull not do drop that screw into the machine, it is a pain to retrieve it again ;)). Remove the bracket that holds the LCC together with the LCC. Gently plug out the 6-Pin connector (Pull on the connector not the cables!)<br />

<img
src="https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step5.jpg"
width="800"
/>

---

6. Remove all the screws and the LCC case.<br />

<img
src="https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step6.jpg"
width="800"
/>

---

7. Remove all the screws that keep the LCC in place.<br />

<img
src="https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step7.jpg"
width="800"
/>

---

8. Mount the open-lcc board in the same way as the stock LCC with the 4 screws and check if you can push the buttons.
---
9. You can drill a hole in the grey plastic cover of the LCC or just route the antenna trough an exiting cutout. Gently plug in the WIFI antenna into the ESP-32(*NOTE: There is a better way to mount the antenna but I do not have any pictures for that, please see the last picture to get the idea of how to route the antenna cable*). Mount the plastic cover with the screws and metal bracket as seen in step 6.<br />

<img
src="https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step9.jpg"
width="800"
/>

---

10. Route the 6-Pin cable trough the opening of the removed metal bracket that holds the LCC case in place and plug it into the open-lcc board. Now is a good moment to turn on the Machine and check if the open-lcc turns on, and you can change the set Temperature with the buttons. **Do not touch any other cables as they are under high voltage (230V AC)!** If you think it works as expected, remove the mains cable from the machine.

---

11. **Check again if the Mains cable is removed ;)** Now you can reassemble the machine. Remount the open-lcc as seen in step 6. Check if the display is not tilted and tighten the middle screw to fix the open-lcc in place. If you unplugged the 6-Pin cable, plug it into the open-lcc board. The antenna should hang out to the side of the machine as seen in the figure below.<br />

<img
src="https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step11.jpg"
width="800"
/>

---

12. Remove the the front feed and mount the back. Mount the back plane in a way that the antenna cable fits in the slot on the side

 Antenna position | Antenna hidden
:-------------------------:|:-------------------------:
|  ![](https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step11_1.jpg) |![](https://github.com/variegated-coffee/documentation/blob/main/pictures/Install_open-lcc_Step11_2.jpg)

### Better Routing of the antenna
 Antenna position | Antenna hidden
:-------------------------:|:-------------------------:
|  ![](https://github.com/variegated-coffee/documentation/blob/main/pictures/antenna_routing_1.jpeg) |![](https://github.com/variegated-coffee/documentation/blob/main/pictures/antenna_routing_2.jpeg)


---

13. Mount the top cover and the watertank as seen in the first step.

Congrats you are now a proud owner of a varigated lelit-bianca :)


 

