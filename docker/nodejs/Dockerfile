FROM nginx:alpine
COPY peiwan-admin/dist/ /usr/share/nginx/html/
COPY /home/jenkins/services/config/nginx.conf /etc/nginx/nginx.conf
COPY /home/jenkins/services/config/playwith-frontend.conf /etc/nginx/conf.d/playwith-frontend.conf
COPY /home/jenkins/services/config/playwith-callback.inc /etc/nginx/conf.d/playwith-callback.inc
RUN rm -f /etc/nginx/conf.d/default.conf