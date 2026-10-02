# AMSAT CubeSatSim Lite Kit

These instructions show how to take an AMSAT CubeSatSim Lite and put it in a frame and run it from a USB power pack.

If images fail to load, you can [download this PDF file](https://cubesatsim.org/pages/Lite%20Kit%20-%20alanbjohnston:CubeSatSim%20Wiki.pdf).

<img width="500" alt="lite-in-frame" src="https://github.com/user-attachments/assets/e89398a1-e20f-45ca-9411-3ffd5cc1e311" />

## Parts

You can make your CubeSatSim Lite look like a real CubeSatSim with these additional parts to make a CubeSatSim Lite Kit:

![Lite Kit Parts](https://cubesatsim.org/v2/lite-kit/IMG_0148.jpg)

You will need:

- A fully assembled CubeSatSim Lite with micro USB power cable.
- USB Power Pack that fits inside the frame https://avidopower.com/product/avido-cube-2600mah-pocket-sized-smart-portable-power-bank-charger/
- small piece of velcro to attach power pack to frame.
- Short micro USB to USB cable https://www.amazon.com/dp/B0BXYDNS7C/ref=dp_iou_view_item?ie=UTF8&th=1
- 6" long SMA coax cables https://www.amazon.com/Yuslao-Bulkhead-Extension-Receiver-Cellular/dp/B0FDJQBT6S or (2) https://www.digikey.com/en/products/detail/taoglas-limited/CAB-01043/25550308 with SMA Nuts (2) https://www.digikey.com/en/products/detail/te-connectivity-linx/NT-SMA-G/12821517 and SMA Lock Washers (2) https://www.digikey.com/en/products/detail/te-connectivity-linx/WS-SMA-G/12821516
- Frame (4 parts) https://github.com/alanbjohnston/CubeSatSim/tree/master/hardware/frame/v2.0 (Note: you don't need the part plug_circle_24.stl as it is a RBF plug)
- Digikey parts including the following:
- 23mm standoffs (2) https://www.digikey.com/en/products/detail/raf-electronic-hardware/M2118-2545-SS/10073382
- 11mm + 6mm standoffs (2) https://www.digikey.com/en/products/detail/raf-electronic-hardware/M2106-2545-AL/7681435
- M3 plastic screws for frame (8) https://www.digikey.com/en/products/detail/50M030050P012/145-50M030050P012-ND/11639796 or https://www.digikey.com/en/products/detail/essentra-components/50M030050M016/11638921
- M3 plastic nuts for frame (8) https://www.digikey.com/en/products/detail/709940300/732-12637-ND/9488341
- M2 plastic screws (2) for the camera https://www.digikey.com/en/products/detail/essentra-components/50M020040P012/11638163
- M2 plastic nuts (2) for the camera https://www.digikey.com/en/products/detail/essentra-components/04M020040HN/9677098

## Video

Here's a [Video of this.](https://youtu.be/14wWbG9-5Ms)

## Steps

Start from a fully assembled CubeSatSim Lite

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0015.jpeg)

Next, remove the SMA antennas and unplug the micro USB power cable:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0017.jpeg)

Flip the Lite upside down and unscrew two of the screws into the Pi Zero 2W.  Make sure it is the two that are away from the GPIO header, as shown here:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0018.jpeg)

Screw together the 23mm standoff and the 11mm standoffs:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0019.jpeg)

Attach these standoffs to where you removed the two screws:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0020.jpeg)

Here's a closeup:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0021.jpeg)

Press the M3 nuts into the slots in the frame top and bottom:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0022.jpeg)

Here's how they look when they are installed:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0024.jpeg)

The two screws you removed earlier will attach the frame to the two standoffs you attached.  Place the bottom frame as shown here:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0025.jpeg)

Secure with the two screws:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0028.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0029.jpeg)

Plug in the short micro USB power cable as show:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0031.jpeg)

Attach the two SMA cables as shown:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0033.jpeg)

Next, we will attach the frame top:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0034.jpeg)

Remove all the hardware from the SMA cables and poke them through the frame top holes:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0035.jpeg)

Secure with a washer and nut.  If there are two washers, only use one.

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0037.jpeg)

Next, we will attach the side frame with camera.  Make sure the frame isn't upside down:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0038.jpeg)

The Pi Camera will attach to the frames with 4 M2 screws and nuts.  I have used hot glue to attach the nuts to the camera so that they stay in place.  If you do this, be careful not get any glue in the threads:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0040.jpeg)

Here's how the Pi Camera looks from the back when attached.

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0041.jpeg)

Here's how it looks from the outside:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0043.jpeg)

The frame side is secured using two M3 screws:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0046.jpeg)

Here's how the side looks when attached:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0048.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0049.jpeg)

Next, attach the other frame side using two M3 screws:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0050.jpeg)

Here's how it looks attached:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0051.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0052.jpeg)

The USB power pack is attached with two small pieces of velcro that are attached to the bottom of the power pack and stuck to the frame bottom:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0053.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0056.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0057.jpeg)

![Lite Kit](http://cubesatsim.org/v2/lite-kit/IMG_0058.jpeg)

Put the top down by bending the SMA cables.

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0059.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0060.jpeg)

Attach the SMA antennas:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0061.jpeg)

Plug the USB power cable into the USB power pack to power up the Lite:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0296.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0297.jpeg)

Here's how it looks from all sides:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0298.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0299.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0300.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0301.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0302.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0303.jpeg)

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0304.jpeg)

If your USB power cable is longer, you can route it like this:

![Lite Kit](https://cubesatsim.org/v2/lite-kit/IMG_0062.jpeg)

Your build is complete!

