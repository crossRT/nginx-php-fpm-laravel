# Docker image ready for Laravel
---

[TrafeX/docker-php-nginx](https://github.com/TrafeX/docker-php-nginx) is the origin of this repo. It's very minimal and has a very good performance of running php server. Most important thing is I have learn so many things from his setup <3.

Thus I decide to clone this repo and customize it further to suit for my laravel projects.

## What's included
* alpine
* nginx
* php-fpm
* php extensions to run laravel: php-pdo php-pdo_mysql php-tokenizer php-fileinfo and so on.
* useful linux binaries: `bash` & `nano` & `envsubst`
* `alias ls='ls -lh'` by default

## How to use
Copy your laravel source code into `/var/www/html` with `nobody` user.

Nginx root directory is already pointing to `/var/www/html/public`.

### example
```
FROM crossrt/nginx-php-fpm-laravel:latest

USER nobody
COPY --chown=nobody . /var/www/html

# do your other stuff like add in the init.sh.
# which update your .env with container environments.
CMD /var/www/html/docker/init.sh
```

### Versions
Each actively maintained alpine/php combination has its own Dockerfile under
`versions/<image-tag>/Dockerfile`, and the folder name is the docker image tag. All of them build with
the repo root as the build context, so they share the top-level `config/` files instead of duplicating
them.

A fix or update to a version's Dockerfile bumps a revision suffix on the image tag: `-r1`, `-r2`, `-r3`,
and so on (e.g. `alpine3.24-php8.5-r3`, then `alpine3.24-php8.5-r4` for the next fix). The tag without a
suffix is the first/original revision. See the table below for examples.

Images are built and pushed to Docker Hub manually, per version, from the repo root:

```
# build
docker build --platform=linux/amd64 -f versions/alpine3.23-php8.5/Dockerfile -t crossrt/nginx-php-fpm-laravel:alpine3.23-php8.5 .

# push
docker push crossrt/nginx-php-fpm-laravel:alpine3.23-php8.5
```

|image tag| alpine | php | nginx | curl | notes |
|--|--|--|--| -- | -- |
|alpine3.24-php8.2-r2|3.24.4|8.2.37|1.30.9|8.14.1| upgrades php to 8.2.37 |
|alpine3.25-php8.3-r0|3.25.1|8.3.38|1.30.9|8.14.1| upgrades php to 8.3.38 |
|alpine3.25-php8.4-r0|3.25.1|8.4.29|1.30.9|8.14.1| upgrades php to 8.4.29 |
|alpine3.25-php8.5-r0|3.25.1|8.5.14|1.30.9|8.14.1| upgrades php to 8.5.14 |
|alpine3.24-php8.2-r1|3.24.4|8.2.36|1.30.7|8.14.1| upgrades php to 8.2.36 and nginx to 1.30.7 |
|alpine3.24-php8.3-r1|3.24.1|8.3.37|1.30.7|8.14.1| upgrades php to 8.3.37 and nginx to 1.30.7 |
|alpine3.24-php8.4-r1|3.24.1|8.4.28|1.30.7|8.14.1| upgrades php to 8.4.28 and nginx to 1.30.7 |
|alpine3.24-php8.5-r5|3.24.1|8.5.13|1.30.7|8.14.1| upgrades php to 8.5.13 and nginx to 1.30.7 |
|alpine3.24-php8.4|3.24.1|8.4.27|1.30.4|8.14.1| uses php version 8.4.27 to provide fix for CVE-2026-109618 and CVE-2026-109619 |
|alpine3.24-php8.3|3.24.1|8.3.36|1.30.4|8.14.1| uses php version 8.3.36 to provide fix for CVE-2026-109618 and CVE-2026-109619 |
|alpine3.24-php8.2|3.24.3|8.2.35|1.30.4-r1|8.14.1| uses php version 8.2.35 to provide fix for CVE-2026-109618 and CVE-2026-109619 |
|alpine3.24-php8.5-r4|3.24.1|8.5.12|1.30.6|8.14.1| upgrades php to 8.5.12 as per request for developer team |
|alpine3.24-php8.5-r3|3.24.1|8.5.10|1.30.4-r1|8.14.1| uses curl with version 8.14.1 to avoid issues in curl version 8.22 |
|alpine3.24-php8.5|3.24.1|8.5.10|1.30.4-r1| | |
|alpine3.23-php8.5|3.23.5|8.5.6|1.28.3-r4| | |

Older tags (`alpine3.19-php8.3-3`, `alpine3.18-php8.1-*`, `alpine3.13-php7.4`, ...) are still available as
git tags from before this repo moved to the `versions/` folder layout, but are no longer maintained.
