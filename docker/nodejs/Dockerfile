FROM nginx:alpine
COPY dist/ /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/nginx.conf
COPY playwith-frontend.conf /etc/nginx/conf.d/playwith-frontend.conf
COPY playwith-callback.inc /etc/nginx/conf.d/playwith-callback.inc
RUN rm -f /etc/nginx/conf.d/default.conf