# Imagen de PHP con servidor Apache incluido
FROM php:8.2-apache

# Instalamos las herramientas para que PHP hable con MySQL
RUN docker-php-ext-install pdo pdo_mysql mysqli

# Copiamos todo el contenido de la web al servidor
COPY ./TSTWEB/ /var/www/html/