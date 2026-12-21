FROM almalinux:9
EXPOSE 80
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginx/html/*
RUN mkdir /app 
WORKDIR /app
ADD https://roboshop-artifacts.s3.amazonaws.com/frontend-v3.zip /app
CMD ["nginx", "-g", "daemon off;"]