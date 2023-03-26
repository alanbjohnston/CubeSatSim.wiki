## Camera for CubeSatSim V2

The camera for the Pico board is an ESP32-CAM board, which has its own ESP32 processor that needs to be pfrogrammed.

Here are the parts you need:

![IMG_6590](https://user-images.githubusercontent.com/25288070/213926096-94ee40e4-6d7d-4876-be37-a2701c6912e2.jpeg)

- ESP32-CAM board with micro-USB adapter plugged in
- Camera with ribbon cable
- Micro USB Cable for programming
- Flat head jewelers screwdriver (not shown)

## Testing the Camera

You will test the Camera by using the demo application with the camera plugged into your PC running the Arduino Integrated Development Environment.

The following steps are derived based on https://randomnerdtutorials.com/upload-code-esp32-cam-mb-usb/

Start by plugging the micro USB cable into the ESP32-CAM and then follow these instructions to program it using the Arduino IDE:  https://github.com/alanbjohnston/CubeSatSim/tree/pico/cubesatsim/esp32-cam-send-jpeg-serial#readme

First, install the Arduino IDE 1.8.x (I don't recommend the 2.0 version as I've had issues with it - these instructions are for the v1.8.x version).  Download it here for Windows: https://downloads.arduino.cc/arduino-1.8.19-windows.exe?_gl=1*slp2y4*_ga*MTE1MjQwNTcxMy4xNjQ4Njg0NTEx*_ga_NEXN8H46L5*MTY3OTc3ODI0Ny45Mi4xLjE2Nzk3NzgyNzIuMC4wLjA. 

Run Arduino and it will open a window.  Go under `File` then `Preferences` to open the Preferences window.

<img width="468" alt="Screen Shot 2023-03-25 at 8 43 38 PM" src="https://user-images.githubusercontent.com/25288070/227749156-b2b323d2-f8ae-4115-a6ca-424644f91d59.png">

There is a box labeled `Additional Boards Manager URLs`.  You want to copy and paste this URL into this box:

`https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json`

<img width="579" alt="Screen Shot 2023-03-25 at 5 15 01 PM" src="https://user-images.githubusercontent.com/25288070/227743106-4ee784e0-f643-43b1-92c0-1a178ce3aad6.png">

Then click `OK`

<img width="576" alt="Screen Shot 2023-03-25 at 5 15 40 PM" src="https://user-images.githubusercontent.com/25288070/227743127-5551b9b4-1992-4863-8bf3-07d768ec38ad.png">

Now go under `Tools` then Board then `Boards Manager`

<img width="624" alt="Screen Shot 2023-03-25 at 5 18 46 PM" src="https://user-images.githubusercontent.com/25288070/227743150-f2491177-c0e0-4ca7-8afc-7027208481d9.png">

In the window that opens, type `esp32`

<img width="806" alt="Screen Shot 2023-03-25 at 5 20 00 PM" src="https://user-images.githubusercontent.com/25288070/227743175-7766712e-bb1f-4dcb-bac2-ece03b8fc688.png">

It will take a few moments, but the `esp32 boards package by Espressiv Systems` should appear.

<img width="802" alt="Screen Shot 2023-03-25 at 5 20 25 PM" src="https://user-images.githubusercontent.com/25288070/227743191-91957ca9-f8ea-4366-acfa-f103e97d0a3e.png">

Click on it, then click the `Install` button that appears.  

<img width="802" alt="Screen Shot 2023-03-25 at 5 20 25 PM" src="https://user-images.githubusercontent.com/25288070/227743222-09670fc3-ee8d-485b-9d74-3ca3d41fc56e.png">

It will take a while to download and look like this:

<img width="737" alt="Screen Shot 2023-03-25 at 6 27 16 PM" src="https://user-images.githubusercontent.com/25288070/227745295-9dcb5ce1-0bde-4dbd-a963-7e026584da98.png">

When it is finished, it will look like this:

<img width="738" alt="Screen Shot 2023-03-25 at 6 29 21 PM" src="https://user-images.githubusercontent.com/25288070/227745355-30cb28fa-78b4-4c48-9359-5c1c32208de1.png">

Click the `Close` button.

Now you can go under `Tools` then `Boards` and select `ESP32 Arduino` and you will see a long list.  Scroll until you see `AI Thinker ESP32-CAM` and select it:

<img width="984" alt="Screen Shot 2023-03-25 at 6 40 38 PM" src="https://user-images.githubusercontent.com/25288070/227745698-ef1f97bf-9e39-4915-95fa-a3a8c00a6398.png">

Then go back under `Tools` and select `Port` and note the ports present.  Plug in your ESP32-CAM with a micro USB cable and go back under `Tools` and `Ports` and you should see a new port - select that port.  My new port was COM32:

<img width="669" alt="Screen Shot 2023-03-25 at 7 37 51 PM" src="https://user-images.githubusercontent.com/25288070/227747473-c3e41698-e402-4f31-8eb0-49a725b7bc61.png">

Now go under `File` then `Examples` then `ESP32` then `Camera` and select `CameraWebServer` which will load some example code.  

<img width="573" alt="Screen Shot 2023-03-25 at 7 42 05 PM" src="https://user-images.githubusercontent.com/25288070/227747745-281c39a9-207f-4f63-a8d6-3cef2bb83db2.png">

Scroll down to where it says `Select Camera Model`

<img width="449" alt="Screen Shot 2023-03-25 at 7 44 06 PM" src="https://user-images.githubusercontent.com/25288070/227747750-c54c963e-2920-420c-9867-31aec4d7bfab.png">

 and make sure every line starting `#define CAMERA_MODEL...` starts with `//` except for the line `#define CAMERA_MODEL_AI_THINKER`

<img width="461" alt="Screen Shot 2023-03-25 at 7 44 24 PM" src="https://user-images.githubusercontent.com/25288070/227747751-c090de04-f9c5-4482-a619-00b713269556.png">

Then scroll down to set the WiFi credentials

<img width="510" alt="Screen Shot 2023-03-25 at 7 53 20 PM" src="https://user-images.githubusercontent.com/25288070/227747876-1ace1c46-2c2a-4c07-887e-414b4c428c5a.png">

Set your wiFi credentials.  For the class network, it will be `CubeSatSim` and `amsatao7` 

<img width="475" alt="Screen Shot 2023-03-25 at 7 53 45 PM" src="https://user-images.githubusercontent.com/25288070/227747880-79e1b05f-01c5-41e1-940d-a488ebf393c1.png">

Click on the `Serial Monitor` button (on the top right of the window with the magnifier icon) and select `115200` as the speed:

<img width="984" alt="Screen Shot 2023-03-25 at 8 08 20 PM" src="https://user-images.githubusercontent.com/25288070/227748361-a335ab40-adc8-4601-9ddb-7803b1ffe0ee.png">

Now compile the code by clicking the Right Arrow icon at top (yellow in this image):

<img width="464" alt="Screen Shot 2023-03-25 at 7 50 13 PM" src="https://user-images.githubusercontent.com/25288070/227747789-5c0bd583-8e43-49ec-8066-f9165885631b.png">

It will take a few minutes to compile and upload until it says `Done uploading` at the bottom:

<img width="516" alt="Screen Shot 2023-03-25 at 7 51 36 PM" src="https://user-images.githubusercontent.com/25288070/227747809-04c8e270-cbf5-45a0-a593-129d806ca88f.png">

The `Serial Monitor` window should then show something like this:

<img width="965" alt="Screen Shot 2023-03-25 at 8 10 09 PM" src="https://user-images.githubusercontent.com/25288070/227748377-03b51cd2-c822-4884-8c1e-a6b198a6d48d.png">

Copy the URL and paste it into your browser (without the '').  If your computer is on the same WiFi that you configured the camera for, you should get this page:

<img width="1312" alt="Screen Shot 2023-03-25 at 8 12 15 PM" src="https://user-images.githubusercontent.com/25288070/227748407-8816bea6-17ff-4512-b868-689c8ef99930.png">

Scroll down and click the `Get Still` button and you should get an image:

<img width="1317" alt="Screen Shot 2023-03-25 at 8 12 56 PM" src="https://user-images.githubusercontent.com/25288070/227748412-eca45db0-a7e3-4676-a660-f4dc56a77e6c.png">

Your camera is working!

## Installing Camera Software for CubeSatSim

The CameraWebServer code allows you to verify that the Camera works and to see the images.

To install the Camera code so the image is sent to the Pico and transmitted, follow these steps.

First, open this page in your browser: https://github.com/alanbjohnston/CubeSatSim/tree/pico

Click on the `Code` button then select the `Download ZIP` option.  

<img width="1236" alt="Screen Shot 2023-03-25 at 8 27 59 PM" src="https://user-images.githubusercontent.com/25288070/227749383-4a37519e-9842-41b3-ac1f-64db74711d63.png">

This will download a file `CubeSatSim-pico.zip`  Unzip the file and open the folder then `cubesatsim` then `esp32-cam-send-jpeg-serial` and double click on the `esp32-cam-send-jpeg-serial.ino` file

This will open the code in the Arduino IDE.  Check to make sure the Board is still AI Thinker and the Port is still set. Make sure the Serial Monitor is open. Click on the right arrow icon to compile and upload (yellow in this image);

<img width="907" alt="Screen Shot 2023-03-25 at 8 36 23 PM" src="https://user-images.githubusercontent.com/25288070/227748966-4135615d-8d34-4371-9d79-4a73e5f7a8ec.png">

When it is done compiling, you should see messages scrolling off the Serial Monitor page.  The red LED on the Camera should blink once, then twice, then repeat.

<img width="873" alt="Screen Shot 2023-03-25 at 8 42 00 PM" src="https://user-images.githubusercontent.com/25288070/227749096-951ac20c-16f2-4836-af81-6a0825a9a4bd.png">

If this is the case, then your Camera software is installed and working.

## Camera Image Sensor Replacement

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

Now connect it to your PC, and run the Arduino IDE Serial Monitor, and the operation should be the same as before.

## Installing on the Pico Processor Board

To plug the Camera into the Pico PCB, you will need to unplug it from the USB adapter board. Here's how it plugs into the Pico PCB:

![IMG_5424 2](https://user-images.githubusercontent.com/25288070/213926517-52697395-386a-4a39-88b3-c6e76a2a8cc3.jpeg)

Here's how it looks plugged into the Pico board when the three boards are stacked:

![IMG_6610](https://user-images.githubusercontent.com/25288070/213926482-153d0d62-8270-4aa0-b174-bda8c20a75b3.jpeg)
