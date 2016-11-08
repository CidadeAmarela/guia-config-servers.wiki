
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
> * [codex.wordpress.org/Editing_wp-config.php](https://codex.wordpress.org/Editing_wp-config.php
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

# WORDPRESS MULTISITE

## MULTISITE PRIMARY DOMAIN