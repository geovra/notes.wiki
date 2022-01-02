Tools 4 JS

# • &nbsp;build - laravel-mix

N/A

&nbsp;

# • &nbsp;build - laravel-mix - HMRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRR

via Laravel 8, Docker, PHP7.4, Node15, laravel-mix 6

&nbsp;

`package.json`

Notice a few important dependencies in the package.json file: vue@^2, vuetify@^2, laravel-mix@^6, inertia-vue@^0.5. Important: Vuetify 2 only supports Vue 2.

The script needed to run HMR with laravel-mix is `"hot"`.

```json
{
  "private": true,
  "version": "1.0",
  "homepage": "myapp.ro",
  "scripts": {
    "hot": "mix watch --hot",
    ...
  },
  "devDependencies": {
    "@fortawesome/fontawesome-free": "^5.15.2",
    "@inertiajs/inertia": "^0.8.2", "@inertiajs/inertia-vue": "^0.5.4",
    "@vue/composition-api": "^1.2.1",
    "autoprefixer": "^10.0.2",
    "babel-cli": "^6.26.0",
    "babel-preset-env": "^1.7.0",
    "laravel-mix": "^6.0.11",
    "postcss": "^8.1.14", "postcss-import": "^12.0.1",
    "resolve-url-loader": "^3.1.2",
    "sass": "^1.27.0", "sass-loader": "^8.0.2",
    "vue": "2.6.14", "vue-loader": "^15.9.6", "vue-style-loader": "^4.1.3", "vue-template-compiler": "2.6.14",
    "vuetify": "^2.4.3", "vuetify-loader": "^1.7.3",
    "webpack-livereload-plugin": "^2.3.0",
    "ziggy": "^2.4.0"
  }
}
```

&nbsp;

`composer.json`

The composer file for a Laravel 8 project.

```json
{
  "name": "myapp",
  "type": "project",
  "require": {
    "php": "^7.4|^8.0", "dompdf/dompdf": "^0.8.2", "fideloper/proxy": "^4.4", "fruitcake/laravel-cors": "^2.0", "guzzlehttp/guzzle": "^7.0.1",
    "inertiajs/inertia-laravel": "^0.4",
    "laravel/framework": "^8.2", "laravel/jetstream": "^2.1", "laravel/sanctum": "^2.6",
    "laravel/tinker": "^2.5", "owen-it/laravel-auditing": "^12.0", "paypal/paypal-checkout-sdk": "1.0.1", "spatie/laravel-permission": "^4.0",
    "facade/ignition": "^2.5", "fakerphp/faker": "^1.9.1", "filp/whoops": "^2.0", "fzaninotto/faker": "^1.4", "laracasts/cypress": "^1.4", "laravel/sail": "^1.0.1", "mockery/mockery": "^1.4.2", "nunomaduro/collision": "^5.0", "orangehill/iseed": "^2.5", "phpunit/phpunit": "^9.3.3",
    "tightenco/ziggy": "^1.0"
  },
  ...
}
```

&nbsp;

`webpack.mix.js`

The JS files are transpiled by calling mix.js(...).vue() \(this is for laravel-mix@^6\).
The hmrOptions property is used by the client package to communicate with the webpack-dev-server instance.
Inside the node container, the webpack-dev-server is started on interface 0.0.0.0 and port 8080.
The webpack server will proxy all requests to the "web" container over HTTP port 80.

Flow: docker > container=node > npm run hot > Starts a new webpack-dev-server instance on local guest port 8080 > The 8080 port from docker is mirrored in the host as port 53183.

```js
const path = require('path');
const mix = require('laravel-mix');
const { VueLoaderPlugin } = require('vue-loader');

function jsFiles() {
  mix
    .js('resources/js/app.js', 'js/app.js').vue() // .extract(['vue'], 'js/vendor.js').vue()
    .copy(path.resolve(__dirname, './node_modules/jquery/dist/jquery.js'), path.resolve(__dirname, './public/js/jquery.js'));
}

function cssFiles() {
  mix
    .sass('resources/css/app.scss', 'css/app.css');
}

mix.options({
  processCssUrls: false,

  autoprefixer: {
    remove: false,
  },

  hmrOptions: { // Take the host and port of the Node docker container as visible on the HOST machine
    https: false,
    host: 'localhost',
    port: 53183,
  }
});

mix.webpackConfig({
  target: 'web',
  mode: 'development',
  infrastructureLogging: { level: 'verbose' },

  output: {
    filename: '[name].js',
    publicPath: 'http://localhost:53183/',
    // chunkFilename: '[name].js',
  },

  externals: {
    'jquery': 'jQuery',
  },

  resolve: {
    alias: {
      '@': path.resolve('resources/js'),
      '@admin': path.resolve('resources/js/Pages/Admin'),
      '@components': path.resolve('resources/js/components'),
    },
  },

  devServer: {
    host: '0.0.0.0', // '0.0.0.0',
    allowedHosts: 'all',
    port: 8080,
    hot: true,
    historyApiFallback: false,
    proxy: {
      '*': {
        host: 'web',
        protocol: 'http',
        disableDotRule: true,
        port: 80,
      },
      disableDotRule: true,
      publicPath: '/',
      ignorePath: true,
      changeOrigin: true,
      secure: false
    },
  },

  plugins: [
    // new VueLoaderPlugin()
  ],
});

jsFiles();
cssFiles();

mix.dump();

if (mix.inProduction()) {
  mix.version();
}
```

&nbsp;

`docker-compose.yml`

The PHP and Apache container exposes its port 80 to the host port 53180 and the node container exposes the webpack server from guest port 8080 to host port 53183.

```Dockerfile
version: "3"

services:

  web:
    build:
      context: .
      dockerfile: Dockerfile.web
      args:
        PROJECT_NAME: myapp
        XDEBUG_INI_LOCATION: /usr/local/etc/php/conf.d/xdebug.ini
    image: acme/php74-apache:v1
    container_name: myapp-web
    ports:
      - "53180:80" # // ... The Apache web server is exposed to the host machine on port 53180
    extra_hosts:
      "myapp.acme acme": 127.0.0.1
    working_dir: /var/www/html/myapp
    restart: always
    volumes:
      - /home/acme/development/myapp:/var/www/html/myapp
    networks:
      net_1:
        ipv4_address: 192.168.10.80

  node:
    build:
      context: .
      dockerfile: Dockerfile.node
      args:
        PROJECT_NAME: myapp
        XDEBUG_INI_LOCATION: /usr/local/etc/php/conf.d/xdebug.ini
    image: acme/node15:v1
    container_name: myapp-node
    environment:
      TIMESTAMP: "etc"
    ports:
      - "53183:8080" # // ... The local port 8080 from the node container is exposed to the host machine on port 53183
    extra_hosts:
      "myapp.acme acme": 192.168.10.80 # // ... This should have the IPv4 address of the PHP or "web" container
    working_dir: /var/www/html/myapp
    command: [ "tail", "-f", "/dev/null" ]
    volumes:
      - /home/acme/development/myapp:/var/www/html/myapp
    networks:
      net_1:
        ipv4_address: 192.168.10.81

networks:
  net_1:
    ipam:
      driver: default
      config:
        - subnet: "192.168.10.10/24"
```

&nbsp;

`Dockerfile.web`

Simple container with PHP 7.4 and Apache.

```Dockerfile
FROM php:7.4-apache-buster

ARG PROJECT_NAME="myapp"
ARG XDEBUG_INI_LOCATION="/usr/local/etc/php/conf.d/xdebug.ini"

RUN apt-get update && apt-get install -y vim iproute2 zip libzip-dev && \
  \
  # RUN apt-get install -y vim iproute2 && \
  docker-php-ext-install mysqli pdo pdo_mysql zip && \
  docker-php-ext-enable mysqli pdo_mysql && \
  \
  pecl install xdebug && \
  echo "zend_extension=$(find / xdebug.so 2>/dev/null | grep xdebug.so)" | tee $XDEBUG_INI_LOCATION \
  echo ";config/xdebug/v3" | tee -a $XDEBUG_INI_LOCATION && \
  echo "xdebug.log=/tmp/xdebug.log" | tee -a $XDEBUG_INI_LOCATION && \
  echo "xdebug.var_display_max_data=-1" | tee -a $XDEBUG_INI_LOCATION && \
  echo "xdebug.client_port=9003" | tee -a $XDEBUG_INI_LOCATION && \
  echo "xdebug.mode=debug" | tee -a $XDEBUG_INI_LOCATION && \
  echo "xdebug.start_with_request=trigger" | tee -a $XDEBUG_INI_LOCATION && \
  echo "xdebug.discover_client_host=true" | tee -a $XDEBUG_INI_LOCATION && \
  \
  a2enmod rewrite headers && \
  chown -R www-data:www-data /var/www/html && \
  \
  echo "source /etc/apache2/envvars" >> /opt/docker-entrypoint.sh && \
  echo "chmod -R ugo+rwx /var/www/html/${PROJECT_NAME}/storage 2>/dev/null || true" >> /opt/docker-entrypoint.sh && \
  echo "chown -R 48:48 /var/www/html/${PROJECT_NAME}/storage 2>/dev/null || true" >> /opt/docker-entrypoint.sh && \
  echo "/usr/local/bin/apache2-foreground" >> /opt/docker-entrypoint.sh && \
  chmod +x /opt/docker-entrypoint.sh && \
  \
  curl -sS https://getcomposer.org/installer | php && \
  yes | mv -f composer.phar /usr/local/bin/composer && \
  chmod 755 /usr/local/bin/composer && \
  \
  groupadd -g 1000 web && \
  useradd -u 1000 -ms /bin/bash -g web web && \
  \
  apt-get clean && rm -rf '/var/lib/apt/lists/*' '/tmp/*' '/var/tmp/*'

COPY devops/${PROJECT_NAME}.conf /etc/apache2/conf-enabled/${PROJECT_NAME}.conf
COPY devops/php.ini /usr/local/etc/php/php.ini

ENTRYPOINT /opt/docker-entrypoint.sh

EXPOSE 80

CMD [ "apache2-foreground" ]
```

&nbsp;

`Dockerfile.node`

Simple container with Node 15.

```Dockerfile
FROM node:15-alpine3.10

RUN apk add --update --no-cache build-base gcc make python2 bash && \
  ln -sf python2 /usr/bin/python

CMD [ "tail" "-f" "/dev/null" ]
```

&nbsp;

Build the docker images

```bash
$ docker build --force-rm -t "acme/php74-apache:v1" -f "Dockerfile.web" # // ... Build the web image
$ docker build --force-rm -t "acme/node15:v1" -f "Dockerfile.node" # // ... Build the node image
```

&nbsp;

Start new containers: web and php

```bash
$ docker-compose up -d # // ... Start new containers for services: web and node (See docker-compose.yml > services > web and docker-compose.yml > node)
```

&nbsp;

Optional. Fix permissions for the storage directory \(Laravel specific\)

```bash
$ docker-compose exec -u 0 web bash -c "chown -R 48:48 /var/www/html/$PROJECT_NAME/storage" # // ... Why is this always necessary? Because not everything in life has to be perfect!
$ docker-compose exec -u 0 web bash -c "chmod -R ugo+rwx /var/www/html/$PROJECT_NAME/storage"
```

&nbsp;

Start webpack server with HMR

```bash
$ docker-compose exec -u 1000:1000 node npm run hot # // ... Starts the webpack server on local port 8080 (container=node) and 53183 (host)
```

&nbsp;

Verify the Apache virtual host configuration

`/home/acme/development/myapp/devops/myapp.conf -> /etc/apache2/conf-enabled/myapp.conf`
```conf
# // See Dockerfile.web > ... COPY devops/${PROJECT_NAME}.conf /etc/apache2/conf-enabled/${PROJECT_NAME}.conf
<VirtualHost *:80>
  DocumentRoot "/var/www/html/myapp/public"
  ServerName myapp.acme

  CustomLog /var/log/apache2/myapp_acme.log combined
  ErrorLog /var/log/apache2/myapp_acme-error.log

  DirectoryIndex index.php
  RewriteEngine on
  <Directory "/var/www/html/myapp/public">
      AllowOverride All
  </Directory>
</VirtualHost>
```

&nbsp;

Update /etc/hosts on the "host" machine

```bash
echo '192.168.10.80 myapp.acme acme' | sudo tee -a '/etc/hosts' # // ... This points to the web container
```

&nbsp;

Use the mix helper when referencing the generated JS and CSS files

```blade
<!-- /home/acme/development/myapp/resources/views/welcome.blade.php -->
</html>
<body>
  ...
  <div id="app"></div>
<body>
<!-- The path to the JS file is the same used in webpack.mix.js > ... mix.js('resources/js/app.js', 'js/app.js').vue(); -->
<script src="{{ mix('js/app.js') }}"></script>
</html>
```

&nbsp;

Browse your project

```bash
[GET] http://myapp.acme/
[GET] localhost:53180
```

&nbsp;

# • &nbsp;build - webpack

N/A
