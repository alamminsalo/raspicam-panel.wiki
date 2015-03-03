##About the project

I took part to a embedded systems-course at school on spring 2015
and got assigned a hunting camera. 

The application will be deployed on raspberry-pi; an ARM-based device which meets the size- and power-usage-requirements set for the project. Hardware-wise it uses an external PIR-motion sensor and a camera.
Upon sensor detecting movement (thermal difference threshold in delta-time) the camera activates and saves an image to the device storage. Then the image gets sent to a set email address along with a timestamp (because we can't always know if the message arrival time is the same as the time the picture was taken)
and the image is removed from the storage (could be due to change).

However the hunting cam poses a problem and it's the configuration aspect of the device. 
It needs a management/configuration webpanel so it can be accessed and modified from outside (external network). The panel will be implemented using php on apache-server.

