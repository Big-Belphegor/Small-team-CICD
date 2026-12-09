FROM nginx:alpine
COPY peiwan-admin/dist/ /usr/share/nginx/html/
COPY local_nginx/nginx.conf /etc/nginx/nginx.conf
COPY local_nginx/playwith-frontend.conf /etc/nginx/conf.d/playwith-frontend.conf
COPY local_nginx/playwith-callback.inc /etc/nginx/conf.d/playwith-callback.inc
RUN rm -f /etc/nginx/conf.d/default.conf