FROM nginx:alpine
COPY peiwan-admin/dist/ /usr/share/nginx/html/
COPY nginx/nginx.conf /etc/nginx/nginx.conf
COPY nginx/playwith-frontend.conf /etc/nginx/conf.d/playwith-frontend.conf
COPY nginx/playwith-callback.inc /etc/nginx/conf.d/playwith-callback.inc
RUN rm -f /etc/nginx/conf.d/default.conf