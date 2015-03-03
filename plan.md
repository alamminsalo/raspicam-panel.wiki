#Project Plan

##Goal

My goal is to implement a functioning admin panel for a hunting camera device.
User should be able to setup and manage his/her hunting camera application/server, which will be running in raspberry pi. Both systems (Apache Server/PHP, raspicam-server) run on same local machine.

##RaspiCam-server

The raspicam-server takes care of using hardware. It will be implemented using C, C++ and a couple of unix shell scripts. It needs to have mail server installed for sending images to user. Doesn't need a  database, instead it uses local configuration files (text-files) and parses them accordingly.

Basically it runs a background daemon, which checks for PIR-sensor status and takes a picture with the camera if movement is detected. Then the picture is sent to user's email using a mailserver.

The server logs events to a .log file, which can be used for debugging purposes. 

Theoretically speaking you could make certain site "activity" tracking, then comparing data from multiple spots to see which give the most optimal results (most animal movement etc). Might get implemented, but as the project stands it will not be implemented on this iteration.

##RaspiCam-panel

Features

* HTTP Basic-authentication
* Apache server
* Implementation using PHP
* Login page
* Management page

The panel's bread job is to take user interaction and transform them to configuration files for the raspicam-server to use. Upon applying changes, the configuration files will be written and the raspicam server restarted, setting the changes online.

My goal is to also create general usability tools for the panel, which include
* SSH enabling/disabling
* SSH username and password management
* Device reboot
* Log viewer 


The panel will be written with PHP. Some file operations might be made using shell scripting or even C, depending on convenience factor, and implemented using simple system calls from the php-side.

##Workload Balancing

This is a one-man-project, so workload balancing is going to be solid 1:1 for the whole project. However, if you're not happy with that information, [here's a gantt-chart](gantt) for those who want to know more.
