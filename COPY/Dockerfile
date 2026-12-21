FROM almalinux:9
EXPOSE 80
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginx/html/*
COPY qi /usr/share/nginx/html
CMD ["nginx", "-g", "daemon off;"]