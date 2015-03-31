##Needed software

ffmpeg (with flv, h264, webm support)

[ngingx source package](http://nginx.org/en/download.html) with [rtmp-module](https://github.com/arut/nginx-rtmp-module)

``./configure --add-module=/home/pi/git/nginx-rtmp-module/ --with-http_ssl_module --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --conf-path=/etc/nginx/nginx.conf``
``make && sudo make install``