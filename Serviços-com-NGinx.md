
Na instalação padrão do UBUNTU as páginas estáticas HTTP ficam na pasta `/usr/share/nginx/html`.

Comandos padrão funcionam com o comando `service nginx`, por exemplo `service nginx restart`.
 
`sudo ln -s /etc/nginx/sites-available/lixo /etc/nginx/sites-enabled/lixo`

Para gerenciar outros endpoints ou subdomínios... 

```sh
chown -R www-data:www-data /var/www
find /var/www -type d -exec chmod 775 {} \; # ou 755 permissao para criar pastas
find /var/www -type f -exec chmod 655 {} \; # mais livre que 644
# se for 755 e 644 equivale a chmod -R a=r,u+w,a+X /foo
...
rm /etc/nginx/sites-enabled/default 
rm /var/log/nginx/error.log
...
service nginx restart
```

## See also

Official guide:
* [beginners_guide](http://nginx.org/en/docs/beginners_guide.html)

Dummy tutorials:
* [how-do-i-put-up-a-simple-static-website](https://www.digitalocean.com/community/questions/how-do-i-put-up-a-simple-static-website)
* [how-to-set-up-nginx-virtual-hosts](https://www.digitalocean.com/community/tutorials/how-to-set-up-nginx-virtual-hosts-server-blocks-on-ubuntu-12-04-lts--3)
* [how-to-install-nginx-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-16-04)


Examples:
* Oficial /usr/share/doc/nginx-doc/examples/
* [example of PHP site config](https://gist.github.com/ghalusa/94614f546d2ee1dc8a70)

## Wordpress e Wordpress-MU sob Docker

* https://hub.docker.com/_/wordpress/
* https://goldsounds.com/archives/2015/04/16/docker-for-wordpress-multisite-development/
