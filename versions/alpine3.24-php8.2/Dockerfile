FROM php:8.2.35-fpm-alpine3.24

RUN apk --no-cache add bash \
  gettext \
  nano \
  nginx \
  supervisor

# Install libraries required by the PHP extensions below
RUN apk --no-cache add \
  freetype-dev \
  icu-dev \
  libjpeg-turbo-dev \
  libpng-dev \
  libzip-dev

# Already built into the php:8.2.35-fpm-alpine3.24 base image:
# ctype, curl, dom, fileinfo, iconv, json, mbstring, openssl, pdo,
# pdo_sqlite, phar, posix, session, simplexml, sodium, sqlite3, tokenizer,
# xml, xmlreader, xmlwriter, zlib, opcache
#
# Install the PHP extensions missing from the base image
RUN apk --no-cache add --virtual .build-deps $PHPIZE_DEPS \
  && docker-php-ext-configure gd --with-freetype --with-jpeg \
  && docker-php-ext-install -j$(nproc) \
    bcmath \
    gd \
    intl \
    mysqli \
    pcntl \
    pdo_mysql \
    zip \
  && pecl install redis \
  && docker-php-ext-enable redis \
  && apk del --no-network .build-deps

# install curl
# curl is not installed from alpine package
# because the default curl binary 8.22 comes with alpine 3.24 is buggy
COPY --from=crossrt/alpine:3.24-with-curl-fix /usr/local/bin/curl /usr/local/bin/curl
COPY --from=crossrt/alpine:3.24-with-curl-fix /usr/local/lib/ /usr/local/lib/

# install dcron
RUN apk add --no-cache dcron libcap
RUN chown nobody:nobody /usr/sbin/crond
RUN setcap cap_setgid=ep /usr/sbin/crond
RUN chown -R nobody:nobody /var/spool/cron/crontabs/

# copy profile with some useful alias
COPY config/profile /.bashrc

# Configure nginx
COPY config/nginx.conf /etc/nginx/nginx.conf

# Configure PHP-FPM
COPY config/fpm-pool.conf /usr/local/etc/php-fpm.d/www.conf
COPY config/php.ini /usr/local/etc/php/conf.d/custom.ini

# Configure supervisord
COPY config/supervisord.conf /etc/supervisor/conf.d/supervisord.conf

# Setup document root
RUN mkdir -p /var/www/html

# Make sure files/folders needed by the processes are accessable when they run under the nobody user
RUN chown -R nobody:nobody /var/www/html && \
  chown -R nobody:nobody /run && \
  chown -R nobody:nobody /var/lib/nginx && \
  chown -R nobody:nobody /var/log/nginx

# Switch to use a non-root user from here on
USER nobody

# Add application
WORKDIR /var/www/html
COPY --chown=nobody src/ /var/www/html/public

# Expose the port nginx is reachable on
EXPOSE 8080

# Let supervisord start nginx & php-fpm
CMD ["/usr/bin/supervisord", "-c", "/etc/supervisor/conf.d/supervisord.conf"]

# Configure a healthcheck to validate that everything is up&running
HEALTHCHECK --timeout=10s CMD curl --silent --fail http://127.0.0.1:8080/fpm-ping
