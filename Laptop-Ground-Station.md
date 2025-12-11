# Laptop Ground Station

If you have Windows laptop (or any laptop or PC that is x86/AMD), you can use this USB disk image to get a fully featured CubeSatSim Ground Station without having to install anything.  Just download the disk image file and write it to a 16 GB or larger USB flash drive.  When you reboot your computer, it will boot to Ubuntu and you will have the full set of ground station software features available on the Raspberry Pi as the Fox-in-a-Box!

### 1. Create the USB flash drive using BelanaEtcher.

You can either download the disk image and write it, or you can write it without downloading.  The URL for the image is

https://CubeSatSim.org/download/ubuntu-desktop.iso.zip

The file is about 8GB.  You don't need to unzip it to its full size of 16 GB.

You can download BalenaEtcher here https://etcher.balena.io

Run BalenaEtcher, select the URL or the downloaded ZIP file, select your USB flash drive then select Flash.

![](https://cubesatsim.org/v2/BalanaEtcher.jpg)

Your flash drive is now ready!

### 2. Configure Windows to use the Flash Drive

You need to tell Windows to use the Flash Drive instead of starting Windows normally.  The easiest way to do this is to go to Settings and select System.

/Recovery and select Restart Now.  Follow the screen prompts to Choose An Option as Use A Device then USB Storage, then select your USB flash drive to start the Ubuntu boot process.


![](https://cubesatsim.org/v2/system.jpg)

Then select Recovery 

![](https://cubesatsim.org/v2/recovery.jpg)

Then, with the Flash Drive plugged into your computer, select Restart Now 

![](https://cubesatsim.org/v2/restart_now.jpg)

3. Use the Flash Drive

If you followed Step 2 with the Flash Drive plugged in, you then need to select it.

The men will ask you to Choose An Option.  Use the cursor keys to select Use A Device.

![](https://cubesatsim.org/v2/Choose_An_Option.jpg)

Then use the cursor keys to select USB Storage

![](https://cubesatsim.org/v2/Use_A_Device.jpg)

Then select your Flash Drive in the list (the easiest way is to notice the size of the drive in GB).

After a few seconds, you will see the Ubuntu boot menu

![Ubuntu Boot Menu](https://cubesatsim.org/v2/grub2.jpg)

You don't need to select anything in this menu.  After 5 seconds Ubuntu will boot and you will see the AMSAT desktop and FoxTelem will run.

To go back to Windows, just shutdown then remove the Flash Drive.  Next time you power up, Windows will run normally.  

To go back to the Ground Station software, repeat Step 2.

### 4. Use the Ground Station Software 

You can run software in the [FIABv4 Beta](FIABv4-Beta) image (except for the FUNcube Telem which hasn't been installed yet).
