# copy is used to copy the code 
FROM almalinux:9
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginx/ihtml/ndex.html
COPY index.html /usr/share/nginx/html/index.html