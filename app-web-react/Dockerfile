# docker run -dit --name apache-test -p 8080:80 --rm app-web-react:latest
# docker build -f src/main/docker/Dockerfile -t app-authors .
#docker build -f Dockerfile -t app-web-react .
FROM httpd:2.4.66-alpine
ENV LANGUAGE='en_US:en'

WORKDIR /usr/local/apache2/htdocs
COPY dist/index.html ./ 
COPY dist/vite.svg ./
COPY dist/assets ./assets
EXPOSE 80
