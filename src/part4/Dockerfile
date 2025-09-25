FROM nginx:latest

COPY nginx.conf /etc/nginx/nginx.conf
COPY mini_server.c /
COPY run.sh /

RUN apt-get update; \
    apt-get upgrade; \
    apt-get install -y spawn-fcgi libfcgi-dev gcc;
    rm -rf /var/lib/apt/lists/*

ENTRYPOINT ["bash", "run.sh"]