###Requirements specification

##Features

* HTTP Basic-authentication
* Apache server
* Implementation using PHP
* Login page
* Management page

##Login page

* Upon arrival, a user lands on login page.
* The page uses a local file (not relational database) to update and read the admin password.
* Only one user because of the nature of the product (a personal hunting device).
* When given the correct password, the server logs the user in and the user can manage the device

##Management page

###Tabbed interface for different sections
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

  *Live view
   * User can view live image (still images on a timer of 1-5 sec) to test device camera

  * Logout