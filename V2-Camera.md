## ESP32-CAM for Pico

The camera for the Pico board is an ESP32-CAM board, which has its own ESP32 processor that needs to be programmed.

Here are the parts you need:

![IMG_6590](https://user-images.githubusercontent.com/25288070/213926096-94ee40e4-6d7d-4876-be37-a2701c6912e2.jpeg)

- ESP32-CAM board with micro-USB adapter plugged in
- Camera with ribbon cable
- Micro USB Cable for programming
- Flat head jewelers screwdriver (not shown)

## Testing the Camera

You will test the Camera by using the demo application with the camera plugged into your PC running the Arduino Integrated Development Environment.

Start by plugging the micro USB cable into the ESP32-CAM and then follow these instructions to program it using the Arduino IDE:  https://github.com/alanbjohnston/CubeSatSim/tree/pico/cubesatsim/esp32-cam-send-jpeg-serial#readme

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
