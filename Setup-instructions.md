##Needed software

####ffmpeg (with flv, h264, webm support)
- needs built from source (beware, takes 6-9 hours on raspberry pi)

- test with

`raspivid -t 0 -w 640 -h 360 -o - | ffmpeg -f h264 -i - -f flv -vcodec copy -r 30 rtmp://127.0.0.1:1935/live/stream`

[ngingx source package](http://nginx.org/en/download.html) with [rtmp-module](https://github.com/arut/nginx-rtmp-module)
- Build it with (adjust module path accordingly):

`./configure --add-module=/home/pi/git/nginx-rtmp-module/ --with-http_ssl_module --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --conf-path=/etc/nginx/nginx.conf && make && sudo make install`


###Nginx with rtmp-module

####[Nginx https guide](https://www.digitalocean.com/community/tutorials/how-to-create-an-ssl-certificate-on-nginx-for-ubuntu-14-04)

####[To setup nginx rtmp-streaming module](http://ftp.tuebingen.mpg.de/pub/kyb/towolf/raspberry-camera-streaming/)

To add nginx and php server user (with me was 'www-data') to video group (to use the camera):

`sudo chmod -a -G video www-data`

###Raspicam

Before running install.sh, check that correct user (the user with the mutt email configured) is used on the email send line

`git clone https://github.com/alamminsalo/raspicam-panel`

`cd raspicam-panel`

`./install.sh`

- It will ask for sudo rights, so make sure you do this on administration account

**Needed deps include: php5-fpm mutt raspivid raspistill**

Be sure to configure mutt for the user

Sadly can't remember all the dependencies but they were easy to google!