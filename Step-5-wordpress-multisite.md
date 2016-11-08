
#Instalação do WordPress

Criar Base de Dados (`mysql -u root -p`)
```sql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_swedish_ci;
CREATE USER wordpressuser@localhost;
SET PASSWORD FOR wordpressuser@localhost= PASSWORD("password");
GRANT ALL PRIVILEGES ON wordpress.* 
      TO wordpressuser@localhost IDENTIFIED BY 'password';
FLUSH PRIVILEGES;
```

Baixar, instalar e configurar WP:
```sh
sudo apt-get update
sudo apt-get install php5-gd php-ssh2 php-curl php-gd php-mbstring php-mcrypt php-xml php-xmlrpc
```
Em seguida, se precisar, editar com `sudo nano /etc/apache2/apache2.conf` o seguinte:
```xml
<Directory /var/www/html/>
    AllowOverride All
</Directory>
```
então continuar no shell, 
```sh
sudo a2enmod rewrite
sudo systemctl restart apache2
cd /tmp
wget http://wordpress.org/latest.tar.gz
tar xzvf latest.tar.gz
cd /wordpress
cp wp-config-sample.php wp-config.php
sudo rsync -avP /tmp/wordpress/. /var/www/html/ # copia todo conteúdo
cd /var/www/html
sudo mkdir /var/www/html/wp-content/uploads  
# apache user pra tudo (files and directories)
sudo chown -R user:www-data /var/www/html
sudo chown -R :www-data /var/www/html/wp-content/uploads
# e permissoes, usar find se for 755 ou 777 
sudo chmod -R g+w /var/www/html/wp-content
sudo chmod -R g+w /var/www/html/wp-content/themes
sudo chmod -R g+w /var/www/html/wp-content/plugins
```
NOTA: evitar usar `chmod` ou `chown` com `-R` visto que não discrimina pastas de arquivos (é um "bug" legado!)

## Segurança
Gerar chaves de segurança: WordPress secret key generator
```sh
curl -s https://api.wordpress.org/secret-key/1.1/salt/ > /var/www/html/wp-config.php` 
```
> REFS
> * [codex.wordpress.org/Editing_wp-config.php](https://codex.wordpress.org/Editing_wp-config.php)
> * [digitalocean.com/community/tutorials/how-to-install-wordpress-with-lamp-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-lamp-on-ubuntu-16-04)
 
Com   `more /var/www/html/wp-config.php` vai visualizar algo como,
```php
define('AUTH_KEY', 'VALUES COPIED...');
define('SECURE_AUTH_KEY', 'VALUES COPIED...');
define('LOGGED_IN_KEY', 'VALUES COPIED...');
define('NONCE_KEY', 'VALUES COPIED...');
define('AUTH_SALT', 'VALUES COPIED...');
define('SECURE_AUTH_SALT', 'VALUES COPIED...');
define('LOGGED_IN_SALT', 'VALUES COPIED...');
define('NONCE_SALT', 'VALUES COPIED...');
define('DB_NAME', 'wordpress');
define('DB_USER', 'wordpressuser');
define('DB_PASSWORD', 'password');
define('FS_METHOD', 'direct'); // Incluir o método para instalação de plugins
```
Por fim acessar `http://dominio.com/wp-admin` e instalar normalmente.

## MULTISITE

arquivo `/var/www/html/wp-config.php`
```php
define('WP_ALLOW_MULTISITE', true);
/* That's all, stop editing! Happy blogging. */
```

Acessar http://dominio.com/wp-login:
```
No modo admin:
Ferramentas
Instalação da Rede
Nome da rede
E-mail do admin
Instalar (ATENÇÃO: sub-domains ou sub-directories)
Criar uma Rede de Sites em wordPress
Habilitando a rede:
1. copiar grupo de definições e colar em wp-config.php
define('WP_ALLOW_MULTISITE', true);
define('MULTISITE', true);
define('SUBDOMAIN_INSTALL', true);
define('DOMAIN_CURRENT_SITE', '45.55.221.141');
define('PATH_CURRENT_SITE', '/');
define('SITE_ID_CURRENT_SITE', 1);
define('BLOG_ID_CURRENT_SITE', 1);
define('ADMIN_COOKIE_PATH', '/');  // evitar erro de cookie
define('COOKIE_DOMAIN', ''); // evitar erro de cookie
define('COOKIEPATH', '');  // evitar erro de cookie
define('SITECOOKIEPATH', ''); // evitar erro de cookie
2. Copiar grupo de regras e colar em .htaccess (/wordPress/)
Caso seja Sub-domains:
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]

# add a trailing slash to /wp-admin
RewriteRule ^wp-admin$ wp-admin/ [R=301,L]

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^(wp-(content|admin|includes).*) $1 [L]
RewriteRule ^(.*\.php)$ $1 [L]
RewriteRule . index.php [L]
Caso seja Sub-directories:
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]

# add a trailing slash to /wp-admin
RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ $1wp-admin/ [R=301,L]

RewriteCond %{REQUEST_FILENAME} -f [OR]
RewriteCond %{REQUEST_FILENAME} -d
RewriteRule ^ - [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*) $2 [L]
RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$ $2 [L]
RewriteRule . index.php [L]


Painel Multisite
Meus sites -> Painel da rede -> Painel
Sites -> adicionar novo:
Endereço do site (URL): subdominio.dominio.com
Sites -> Editar Site: sitename
Informação:
Endereço do site (URL): http://subdominio.dominio.com/
Configurações:
Siteurl: http://subdominio.dominio.com/
Home: http://subdominio.dominio.com/
```

## MULTISITE PRIMARY DOMAIN
... revisar com a REF.

> REF https://wpengine.com/support/how-to-change-a-multi-site-primary-domain

É delicado, como o WordPress guarda dados serializados no banco MySQL, alterações podem causar corrupção de dados. Abaixo uma lista das 5 tabelas principais e opções que precisam ser alteradas  
(notar que estamos assumindo prefixos de tabela  “wp_”, trocar! se for outro)

* wp_options: opções “siteurl” and “home” 
* wp_site:  "domain" (valor sem HTTP)
* wp_sitemeta: the option named “siteurl” (valor com HTTP)
* wp_blogs: any entries in the “domains” column that have the old domain name
* wp_#_options: Each sub-site will have sets of tables that correspond to the blog_id in the wp_blogs table.  You need to go to the wp_#_options table, where # corresponds to the blog_id, and update the “siteurl” and “home” settings in that table.

A seguir UPDATES:
```SQL
-- conferir com 
SELECT * FROM wp_site LIMIT 0, 100;  -- achar o id correto!
UPDATE wp_site SET domain='??novo??' WHERE id=1;  -- muda o campo

SELECT * FROM wp_sitemeta LIMIT 0, 100;  -- achar o id correto!
UPDATE wp_site SET siteurl='??novo??' WHERE meta_id=13;  -- muda o campo
...
```