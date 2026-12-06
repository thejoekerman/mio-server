FROM php:8.6.0-fpm

RUN apt-get update && \
 apt-get install -y --no-install-recommends \
 zlib1g-dev \
 g++ \
 git \
 libicu-dev \
 libonig-dev \
 zip \
 libzip-dev \
 unzip && \
 docker-php-ext-install intl mbstring pdo pdo_mysql zip && \
 rm -rf /var/lib/apt/lists/*

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html

ENV PATH="/var/www/html/bin:/var/www/html/vendor/bin:${PATH}"

CMD ["php-fpm"]
