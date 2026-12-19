# Static portfolio served by nginx.
# The repo already contains the built site (index.html, assets/, *.hdr),
# so there's no build step — copy it in, lift the nginx config into place,
# and drop deploy/ so the manifests aren't web-served.
FROM nginx:1.30.9-alpine@sha256:83cc137be6094da4a311e2882a048eb15d463ff06250f4c05dd611d27468bdce

COPY . /usr/share/nginx/html
RUN mv /usr/share/nginx/html/deploy/nginx.conf /etc/nginx/conf.d/default.conf \
    && rm -rf /usr/share/nginx/html/deploy

EXPOSE 80
