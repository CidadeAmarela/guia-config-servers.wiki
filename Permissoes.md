Liberando para mostrar no Apache ... Como? Masks! 

```
chmod -R u+rwX,go+rX,go+w /var/www
```

Ver detalhes em  http://superuser.com/a/91966/276588

PUTZ, nao funciona se deixar www-data...

-----

Aparentemente a máscara inteligente é melhor do que um comando find encriptado com códigos mágicos (777, 755, etc.):

```sh
sudo find /var/www -type d -exec chmod 755 {} \;
sudo find /var/www -type f -exec chmod 644 {} \;
sudo chown -R www-data:www-data /var/www/html/

 # PAU sudo chmod 755 $(find /var/www -type d)
 # PAU sudo chmod 644 $(find /var/www -type f)
```
Ou troca `/var/www`  por outra coisa.
