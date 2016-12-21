Liberando para mostrar no Apache 
```sh
sudo find /var/www -type d -exec chmod 755 {} \;
sudo find /var/www -type f -exec chmod 644 {} \;
sudo chown -R www-data:www-data /var/www/html/

 # PAU sudo chmod 755 $(find /var/www -type d)
 # PAU sudo chmod 644 $(find /var/www -type f)
```
Ou troca `/var/www`  por outra coisa.
