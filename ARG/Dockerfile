FROM almalinux:9
EXPOSE 80
ARG course="docker" \
      trainer="immu" \
      duration="10hrs"
RUN dnf install nginx -y
RUN echo "Hello you are learning : ${course } and trainer : ${trainer}"
CMD ["nginx", "-g", "daemon off;"]