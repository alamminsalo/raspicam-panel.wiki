#Requirements Specification

##Description
RaspiCam-panel is a php-written web management panel for RaspiCam. 
The features include account management, onboard system configuration management and
a landing page for logging in.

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
  * User can logout