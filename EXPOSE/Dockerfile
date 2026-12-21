FROM almalinux:9
EXPOSE 80
LABEL course="docker" \
      trainer="immu" \
      duration="10hrs"
RUN dnf install nginx -y
CMD ["nginx", "-g", "daemon off;"]