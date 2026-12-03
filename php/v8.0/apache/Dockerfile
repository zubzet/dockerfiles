FROM php:8.0-apache

COPY --from=mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/

# php:8.0 is based on Debian bullseye, whose security packages were moved off
# deb.debian.org; they are still served by archive.debian.org.
RUN echo 'Acquire::Retries "5";' > /etc/apt/apt.conf.d/80-retries \
 && sed -i 's|deb.debian.org/debian-security|archive.debian.org/debian-security|' /etc/apt/sources.list \
 && apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates git curl unzip \
 && install-php-extensions \
      bcmath bz2 calendar curl exif gd intl mbstring \
      mysqli pdo_mysql sockets iconv session zip \
      xmlreader xmlwriter simplexml \
 && a2enmod rewrite \
 && curl -sS https://getcomposer.org/installer | php -- \
      --install-dir=/usr/local/bin --filename=composer \
 && rm -rf /var/lib/apt/lists/*

COPY config-apache/site-000-default.conf /etc/apache2/sites-available/000-default.conf

WORKDIR /var/www/html
