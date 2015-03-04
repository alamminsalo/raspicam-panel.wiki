#Requirements Specification

##Description

The software is made as a personal assignment for a couple of courses at Jyväskylä University of Applied Sciences. These courses are embedded systems development, web-server technologies and software designing, respectively. 

###Panel
RaspiCam-panel is a php-written web management panel for RaspiCam. 
The features include account management, onboard system configuration management and
a landing page for logging in. It runs over apache server with PHP service enabled.

###System service
The RaspiCam is a daemon process written in C/C++ and some shell scripting. Its purpose is to act as a hunting camera background software. Once deployed and running, the software checks  Raspberry Pi's GPIO pin status for PIR-sensor activation, which measures thermal activity in front of the sensor. Once activated, the software takes an image with the camera device plugged onto the board and saves it to the local directory. Then it sends aforementioned image to a recipients email, alerting the user of activity near the device.

###Hardware
Raspberry Pi is a small ARM-based device developed for mostly educational and diy-purposes. It has fairly good amount of processing power compared to its size and basically acts as a miniature PC. It should be noted that in this project it won't be using an external battery, so performance and power-usage requirements can be relaxed.

###Operating system
The operating system to be installed on the device is Minibian, which essentially is a netinst image for Raspbian OS. Raspbian is an ARM-compliant, Debian based Linux-distribution. 

All of this project's software is meant to run locally on the same device.

##Features
###Login page

* Upon arrival, a user lands on login page.
* The page uses a local file (not relational database) to update and read the admin password.
* Only one user because of the nature of the product (a personal hunting device).
* When given the correct password, the server logs the user in and the user can manage the device

###Management page
* Account settings
  * Change admin password
  * Change associated email

* System settings
  * Toggle video/image cameramode
  * Set video mode capture length in seconds
  * Set device sleep time after activating
  * Enable/disable SSH
  * Reboot device

* Log Info
 * View the device log on browser

* Live view
 * User can view live image (still images on a timer of 1-5 sec) to test device camera

* Logout
  * User can logout from the panel

##Architecture description
The architecture will be implemented using shared resources on the system, such as shared configuration files. These include definitions of camera operations upon activation, sleep timers and user's email address as well as template email file. The front-end (webpanel) can read and write these files and back-end is meant to only read these files on start. The back-end program will be made with minimal approach; only required components are implemented, with minimal amount of allocation of heap variables, and minimal amount of coding overall. The reason for this approach is to take advantage of the various well-tested gnu-tools using system calls from the service, rather than implementing them to the service itself, which would only lengthen the testing and implementation process without much gains.

Below is crude model of the overall structure of the system.
![](http://student.labranet.jamk.fi/~G7719/raspicam/architecture.png)

##Quality requirements
Quality requirements are set so that they meet the requirements set by the delivering party.
These include

* Implementing raspicam-server to the device successfully, with minimal amount of out-of-box binaries used
* Implementing the admin panel php-page successfully
* Integrating both systems successfully
* Deployment package creation
* Throughout documentation
* Throughout testing for critical components

##Performance requirements

* The operating system should have minimal packages installed to have a working system, to shorten boot-up time
* Minimal operations when "idling", with a long enough sleep time after activating to reduce power-consumption
* Minimal amount of running background services

##Delivery
Once finished and accepted by the developing party, the software source is packed and delivered to the authoring teacher holding the courses.