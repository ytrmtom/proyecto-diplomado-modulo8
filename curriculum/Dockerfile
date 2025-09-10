# Usa una imagen oficial de Nginx como base
FROM nginx:latest

# Copia los archivos de la página web al directorio raíz del servidor
COPY index.html /usr/share/nginx/html/
COPY style.css /usr/share/nginx/html/
COPY perfil.png /usr/share/nginx/html/

# Expone el puerto 80
EXPOSE 80

# Nginx se inicia automáticamente