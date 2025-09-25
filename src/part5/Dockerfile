FROM nginx:latest

COPY nginx.conf /etc/nginx/nginx.conf
COPY mini_server.c /
COPY run.sh /

RUN apt-get update; \
    apt-get upgrade; \
    apt-get install -y spawn-fcgi libfcgi-dev gcc; \
    useradd Stonetry; \
    chown -R Stonetry:Stonetry /etc/nginx/nginx.conf; \
    chown -R Stonetry:Stonetry /var/cache/nginx; \
    chown -R Stonetry:Stonetry /home; \
    touch /var/run/nginx.pid; \
    chown -R Stonetry:Stonetry /var/run/nginx.pid; \
    rm -rf /var/lib/apt/lists/*; \
    chmod g-s /usr/bin/expiry; \
    chmod u-s /usr/bin/newgrp; \
    chmod g-s /usr/bin/chage; \
    chmod g-s /sbin/unix_chkpwd; \
    chmod u-s /bin/mount; \
    chmod g-s /usr/bin/wall; \
    chmod u-s /bin/su; \
    chmod u-s /usr/bin/passwd; \
    chmod u-s /usr/bin/chfn; \
    chmod u-s /usr/bin/chsh; \
    chmod u-s /usr/bin/gpasswd; \
    chmod u-s /bin/umount

USER Stonetry

HEALTHCHECK --interval=30s --start-period=3s --timeout=5s CMD curl -f https://localhost:81 || exit 1

ENTRYPOINT ["bash", "run.sh"]