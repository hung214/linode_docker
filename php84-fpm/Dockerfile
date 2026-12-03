# 使用PHP 8.4的官方镜像
FROM php:8.4-fpm
ARG TIMEZONE

# 安装必要的软件包
RUN apt-get update && apt-get install -y \
    openssl \
    git \
    zip \
    unzip \
    mariadb-client \
    vim \
    libzip-dev \
    libfreetype6-dev \
    libjpeg62-turbo-dev \
    libpng-dev \
    procps \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) gd zip mysqli pdo_mysql bcmath \
    && rm -r /var/lib/apt/lists/*

# 设置时区
RUN ln -snf /usr/share/zoneinfo/${TIMEZONE} /etc/localtime && echo ${TIMEZONE} > /etc/timezone
RUN printf '[PHP]\ndate.timezone = "%s"\n' ${TIMEZONE} > /usr/local/etc/php/conf.d/tzone.ini

# 安装Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer
RUN composer --version

# 安装并启用Redis扩展
RUN pecl install redis && docker-php-ext-enable redis

# 安装并启用Xdebug扩展（PHP 8.4 需 Xdebug 3.4+，pecl 会自动安装兼容版本）
RUN pecl install xdebug && docker-php-ext-enable xdebug

# 配置Xdebug（Xdebug 3.x 语法，不使用 xdebug 2 的 remote_* 设置）
# client_port 用 9005：主机 9000/9003/9004 已被各 FPM 埠绑定，9003 也是 php81 xdebug 预设，必须避开
RUN echo "xdebug.mode=debug" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
    && echo "xdebug.start_with_request=yes" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
    && echo "xdebug.client_host=host.docker.internal" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
    && echo "xdebug.client_port=9005" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini \
    && echo "xdebug.discover_client_host=0" >> /usr/local/etc/php/conf.d/docker-php-ext-xdebug.ini

# 更新www-data用户UID
RUN usermod -u 1000 www-data

# 设置工作目录并调整权限
WORKDIR /var/www/html
RUN chown -R www-data:www-data /var/www/html
USER www-data
