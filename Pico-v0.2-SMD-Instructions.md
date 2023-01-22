# Building the CubeSatSim Pico SMD

These are the instructions for building the Pico Board and Solar Board as Surface Mount Device (SMD) Boards

Here is the software for the CubeSatSim Pico: https://github.com/alanbjohnston/CubeSatSim/tree/pico/cubesatsim

# Pico Board v0.2

These are the instructions for building the Pico v0.2 board SMD Components.

You will need these tools:

- Safety glasses (to protect eyes while soldering or trimming leads) 
- Soldering iron with fine tip and very thin solder (I use lead-free solder, but leaded solder is easier to work with)
- Flux pen
- Tweezers
- Needle nose pliers (to bend leads and hold parts)


## Assembly

Here is the Pico v0.4 PCB:

![unnamed-2](https://user-images.githubusercontent.com/25288070/202867855-d2891e12-2b6e-45d9-aab8-8b26ca13e20d.png)

![unnamed-3](https://user-images.githubusercontent.com/25288070/202867861-49705925-9fed-439b-ae2a-af07fa6aaeb6.png)

Here is the schematic: 

<img width="1094" alt="Screen Shot 2022-11-19 at 2 20 30 PM" src="https://user-images.githubusercontent.com/25288070/202867885-e3e1cf56-12b5-48e0-a8a0-3087bca3ff83.png">

https://github.com/alanbjohnston/CubeSatSim/blob/pico/hardware/pico/v0.4/cubesatsim-pico-0.4_schematic.pdf

First solder the surface mount parts.  If the SAW filter, SR_FRS transmitter, USB-C, and clockgen components are already mounted, you can skip to the Through Hole Parts section. 

![PCB_SMD_v0 4](https://user-images.githubusercontent.com/25288070/202867775-0aeb7fa4-abec-454e-935a-7f34c4969032.jpg)

## SMD Parts

To do the SMD soldering, you will need these tools:

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3729.jpeg)

Start with the SAW Filter U7 and the SR_FRS board U6.  

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3728.jpeg)

Apply liquid flux to the footprint, 

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3731.jpeg)

then place the SAW filter with tweezers. 

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3732.jpeg)

While soldering the first pin, hold the part in place by pressing down with the tweezers.  Once one pin is soldered, the part should stay in place as you solder the remaining parts.  Be careful not to apply too much solder.  If there are any bridges, apply lots of liquid flux then drag the soldering iron across the pins and the bridge should go away.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3735.jpeg)

Next solder the SR_FRS board.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3741.jpeg)

Apply plenty of liquid flux to all pins, then place the part on the pads. Again, solder one pin while holding down the part with the tweezers. Here, I solder the pin on the lower left.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3743.jpeg)

Then, solder one pin on the other side of the part, in this case the lower left pin.  You may need to apply more liquid flux. Keep applying soldering until the whole pad is filled and the solder is a nice triangle that bridges the pin and the pad.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3746.jpeg)

Continue soldering the rest of the pins.  

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3754.jpeg)

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3757.jpeg)

This image shows a good solder joint on the right and a bad one on the left.  On the right see the triangular shape that covers the pad and connects to the pin. On the left, the solder is in a ball and does not make good contact with the pin.  Apply lots of liquid flux and reheat, making sure the pin gets heat. 

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3762.jpeg)

Now, both pins are fixed.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3774.jpeg)

A closeup.

![Pico PCB](https://countingfromzero.net/amsat/pico0v2/IMG_3765.jpeg)

Finally, solder the SMD components USB-C connector J9, clockgen IC U10, crystal Y1, and capacitor C6 (no photo shown).

