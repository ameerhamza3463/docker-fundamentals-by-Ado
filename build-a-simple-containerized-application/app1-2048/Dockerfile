# Baseline image of nginx to run the application
FROM nginx:latest

# Metadata of the image
LABEL maintainer="ameerhamza" 

# Copy 2048 directory from local to the given path inside the container image
COPY 2048 /usr/share/nginx/html

# Port application runs on inside the container
EXPOSE 80

# Set nginx web server as the intial process that runs within the container when container starts.
CMD ["nginx", "-g", "daemon off;"]
