Welcome to the Docker-file-vim wiki!
ARG NGINX_VERSION=latest
FROM nginx:${NGINX_VERSION}
ADD index.html /usr/share/nginx/html/index.html
WORKDIR ["nginx","-g","daemon off;"]
EXPOSE 80
LABEL description="krishna"
ENV APP_VERSION=1.0
