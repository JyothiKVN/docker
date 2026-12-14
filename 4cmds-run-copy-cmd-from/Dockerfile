#to install base os installation in docker
FROM almalinux:9
# to install nginx 
RUN dnf install nginx -y
#old files will get deleted
RUN rm -rf usr/share/nginx/html/* 
#coping local to ngnix target server
COPY html/ usr/share/nginx/html/
#enabling th e ngnix, n this format we have to give comds
CMD ["nginx", "-g", "daemon off;"]
