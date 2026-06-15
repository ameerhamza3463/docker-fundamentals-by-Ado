# Baseline of redhat/ubi8
FROM redhat/ubi8

# Metadata of the image
LABEL maintainer="ameerhamza"

# Install Apache Web server
RUN yum -y install httpd

# Copy assets from current local directory to /var/www/html/ inside the container
COPY index.html /var/www/html/

COPY containerandcat*.jpg /var/www/html/

# Run the Apache server when starting the container
ENTRYPOINT ["/usr/sbin/httpd", "-D", "FOREGROUND"]

# Port on which application is running inside the container. It just shows the port, it is not setting up app to run or prt 80.
EXPOSE 80

