FROM nginx:1.24.0
RUN rm -f /usr/share/nginx/html/index.html
RUN rm -f /etc/nginx/nginx.conf
RUN rm -f /etc/nginx/conf.d/default.conf
COPY nginx.conf /etc/nginx/nginx.conf
COPY static /usr/share/nginx/html/



# if few cases, default.conf (/etc/nginx/conf.d/default.conf) will set instead of nginx.conf. so we need to remove the default.comf as well. 
# so that nginx.conf will be set as default configuration file.
# if we face that error run above commented command to remove the default.conf file. and then rebuild the image. then it will work fine.


