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
  * General settings
    * Change admin password
    * Enable ssh
      * Set ssh user and password??
    * Reboot device

  * Camera settings
    * Toggle video/image mode
    * Set video mode capture length in seconds
    * Set device sleep time after activating
  
  * Email settings
    * Change the associated email account for this device

  * Log Info
   * View the device log on browser

  * Log out
    * Logs the user out