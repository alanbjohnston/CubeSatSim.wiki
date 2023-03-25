## ESP32-CAM for Pico

The camera for the Pico board is an ESP32-CAM board, which has its own ESP32 processor that needs to be pfrogrammed.

Here are the parts you need:

![IMG_6590](https://user-images.githubusercontent.com/25288070/213926096-94ee40e4-6d7d-4876-be37-a2701c6912e2.jpeg)

- ESP32-CAM board with micro-USB adapter plugged in
- Camera with ribbon cable
- Micro USB Cable for programming
- Flat head jewelers screwdriver (not shown)

## Testing the Camera

You will test the Camera by using the demo application with the camera plugged into your PC running the Arduino Integrated Development Environment.

Start by plugging the micro USB cable into the ESP32-CAM and then follow these instructions to program it using the Arduino IDE:  https://github.com/alanbjohnston/CubeSatSim/tree/pico/cubesatsim/esp32-cam-send-jpeg-serial#readme

First, install the Arduino IDE 1.8.x (I don't recommend the 2.0 version as I've had issues with it - these instructions are for the v1.8.x version).  Download it here for Windows: https://downloads.arduino.cc/arduino-1.8.19-windows.exe?_gl=1*slp2y4*_ga*MTE1MjQwNTcxMy4xNjQ4Njg0NTEx*_ga_NEXN8H46L5*MTY3OTc3ODI0Ny45Mi4xLjE2Nzk3NzgyNzIuMC4wLjA. 

Run Arduino and it will open a window.  Go under File then Preferences to open the Preferences window.  There is a box labeled "Additional Boards Manager URLs".  You want to copy and paste this URL into this box:

`https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`
<img width="579" alt="Screen Shot 2023-03-25 at 5 15 01 PM" src="https://user-images.githubusercontent.com/25288070/227743106-4ee784e0-f643-43b1-92c0-1a178ce3aad6.png">

Then click OK

<img width="576" alt="Screen Shot 2023-03-25 at 5 15 40 PM" src="https://user-images.githubusercontent.com/25288070/227743127-5551b9b4-1992-4863-8bf3-07d768ec38ad.png">

Now go under Tools then Board then Boards Manager

<img width="624" alt="Screen Shot 2023-03-25 at 5 18 46 PM" src="https://user-images.githubusercontent.com/25288070/227743150-f2491177-c0e0-4ca7-8afc-7027208481d9.png">

In the window that opens, type `esp32 `

<img width="806" alt="Screen Shot 2023-03-25 at 5 20 00 PM" src="https://user-images.githubusercontent.com/25288070/227743175-7766712e-bb1f-4dcb-bac2-ece03b8fc688.png">

It will take a few moments, but the esp32 boards package by Espressiv Systems should appear.

<img width="802" alt="Screen Shot 2023-03-25 at 5 20 25 PM" src="https://user-images.githubusercontent.com/25288070/227743191-91957ca9-f8ea-4366-acfa-f103e97d0a3e.png">

Click on it, then click the Install button that appears.  

<img width="802" alt="Screen Shot 2023-03-25 at 5 20 25 PM" src="https://user-images.githubusercontent.com/25288070/227743222-09670fc3-ee8d-485b-9d74-3ca3d41fc56e.png">

It will take a while to download and look like this:

<img width="737" alt="Screen Shot 2023-03-25 at 6 27 16 PM" src="https://user-images.githubusercontent.com/25288070/227745295-9dcb5ce1-0bde-4dbd-a963-7e026584da98.png">

When it is finished, it will look like this:

<img width="738" alt="Screen Shot 2023-03-25 at 6 29 21 PM" src="https://user-images.githubusercontent.com/25288070/227745355-30cb28fa-78b4-4c48-9359-5c1c32208de1.png">

Click the Close button.

Now you can go under Tools then Boards and select ESP32 Arduino and you will see a long list.  Scroll until you see `AI Thinker ESP32-CAM` and select it:

<img width="984" alt="Screen Shot 2023-03-25 at 6 40 38 PM" src="https://user-images.githubusercontent.com/25288070/227745698-ef1f97bf-9e39-4915-95fa-a3a8c00a6398.png">

Then go back under Tools and select Port and note the ports present.  Plug in your ESP32-CAM with a micro USB cable and go back under Tools and Ports and you should see a new port - select that port.  My new port was COMX:












Before doing the next steps, you should test the camera by unplugging the micro-USB adapter board and plugging it into the 1x8 female socket on the Pico board.  In SSTV mode, after sending one stored image (AMSAT logo with white background), it should then send images from the camera.  If not, double check your software installation.

Once you know the camera is working and programmed, you will need to swap out the camera sensor:

![IMG_6595](https://user-images.githubusercontent.com/25288070/213926268-0c67a405-e688-4f24-9a00-6c56d16e272f.jpeg)

First carefully lift up the black locking tab on the camera ribbon cable:


![IMG_6597](https://user-images.githubusercontent.com/25288070/213926308-605f08d9-e628-4ae0-9830-ad5710807890.jpeg)

![IMG_6598](https://user-images.githubusercontent.com/25288070/213926309-aa293526-9a4a-410f-9958-ac12ba3de5ce.jpeg)

Once you have done this, the ribbon cable will be able to slide out.

![IMG_6599](https://user-images.githubusercontent.com/25288070/213926334-e82e2c29-4ce4-4a54-8b3d-4b90611a767e.jpeg)

Next, you will plug in the wide angle camera ribbon cable:

![IMG_6601](https://user-images.githubusercontent.com/25288070/213926353-7791d014-bfe1-423e-b2a3-371186e2816d.jpeg)

Slide the ribbon cable into the connector, then carefully press down on the black locking tab to secure it in place:

![IMG_6605](https://user-images.githubusercontent.com/25288070/213926368-ecb9e6d3-5bb3-4036-8ed2-815de67f7ffe.jpeg)

![IMG_6602](https://user-images.githubusercontent.com/25288070/213926366-7615ebf4-48cb-49c4-942d-5dc47a57bb4d.jpeg)

![IMG_6604](https://user-images.githubusercontent.com/25288070/213926367-3fec2900-b602-4233-9783-41a70ba713ea.jpeg)

Next, cut a small square of double stick tape and apply it to the back of the new camera sensor:

![IMG_6606](https://user-images.githubusercontent.com/25288070/213926412-56b57f34-7c37-4190-9e28-5929f09da8ce.jpeg)

![IMG_6607](https://user-images.githubusercontent.com/25288070/213926413-9558b9ab-fa5f-4307-9ed2-c3f9fcf0a40b.jpeg)

Stick it onto the ESP32-CAM board, rotating it 90 degrees as shown:

![IMG_6609](https://user-images.githubusercontent.com/25288070/213926449-fee5541f-7c21-4133-8959-7db043f86b1b.jpeg)

Plug it back into the Pico PCB and test again:

![IMG_5424 2](https://user-images.githubusercontent.com/25288070/213926517-52697395-386a-4a39-88b3-c6e76a2a8cc3.jpeg)

Here's how it looks plugged into the Pico board when the three boards are stacked:

![IMG_6610](https://user-images.githubusercontent.com/25288070/213926482-153d0d62-8270-4aa0-b174-bda8c20a75b3.jpeg)
