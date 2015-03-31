##Needed software

ffmpeg (with flv, h264, webm support)
- preferably built from source (beware, takes 6-9 hours on raspberry pi)

- test with

`raspivid -t 0 -w 640 -h 360 -o - | ffmpeg -f h264 -i - -f flv -vcodec copy -r 20 rtmp://127.0.0.1:1935/live/stream`

[ngingx source package](http://nginx.org/en/download.html) with [rtmp-module](https://github.com/arut/nginx-rtmp-module)
- Build it with:

`./configure --add-module=/home/pi/git/nginx-rtmp-module/ --with-http_ssl_module --prefix=/etc/nginx --sbin-path=/usr/sbin/nginx --conf-path=/etc/nginx/nginx.conf && make && sudo make install`

Sadly can't remember all the dependencies but they were easy to google :^)