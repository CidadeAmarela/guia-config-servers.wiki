

Depois do step3, é oportuno criar e testar os certificados SSL.

## Criando SSL com letsencrypt

Instrucoes deste [digitalocean.com/tutorials/how-to](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04), resumo em linhas de comando já configurando:

```sh
apt-get install python-letsencrypt-apache

# faz um certificado só para todos: 
letsencrypt --apache -d yellowtown.org -d www.yellowtown.org -d wiki.yellowtown.org -d atarica.com.br -d www.atarica.com.br -d fabrincantes.com -d www.fabrincantes.com -d redemocracia.com.br -d www.redemocracia.com.br -d redemocratizando.com.br -d www.redemocratizando.com.br -d wiki-do-mei.org -d www.wiki-do-mei.org -d zenzemar.com.br -d www.zenzemar.com.br
```

Em seguida testar os sites no HTTPS...

Mas, como é esperado também usar o **SSL no Postfix e Dovecot**, algumas configurações podem ser necessárias: conferir se realmente não precisa de mais nada...[conferir nesta discussão community.letsencrypt](https://community.letsencrypt.org/t/using-le-with-postfix-dovecot-pop3-ssl/10289/4).
Refs talvez inuteis:  [docker-mailserver/wiki/Configure-SSL](https://github.com/tomav/docker-mailserver/wiki/Configure-SSL#lets-encrypt-recommended), [processo arcaico com certbot manual](https://ubuntu101.co.za/ssl/postfix-and-dovecot-on-ubuntu-with-a-lets-encrypt-ssl-certificate).

Depois retomar a **renovação** indicada no [digitalocean.com/tutorials/how-to](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04).

NOTA: além da renovação a cada 60 dias, pode ser necessário adicionar mais dominios, o que demanda revogar o certificado vigente, substituindo-o por um novo com todos os dominios... Ver `letsencrypt revoke --cert-path /caminho/do/seusite-cert.pem` e coisas similares.

## Enfim, Postfix (antigo step4) 

```ssh
apt-get install postfix postfix-mysql
apt install mailutils
```
...

`apt-get install dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-mysql`

... Configurações:
```ssh
nano /etc/postfix/main.cf
nano /etc/postfix/virtual_mailbox_domains
nano /etc/postfix/master.cf
```
PS: verificacao dos protocolos com   `ls -l /usr/share/dovecot/protocols.d`.

Em seguida: `nano /etc/dovecot/conf.d/10-mail.conf`... e 
```ssh
nano /etc/dovecot/conf.d/10-auth.conf
nano /etc/dovecot/conf.d/auth-passwdfile.conf.ext
nano /etc/dovecot/dovecot-users
nano /etc/dovecot/conf.d/10-ssl.conf
```

NÃO ESQUECER `chmod` e `chown` para os arquivos editados!

Parece que funciona o seguinte:
```
chown -R dovecot:dovecot /etc/dovecot/
chown -R vmail:vmail /var/mail/
find /var/mail/ -type f -exec chmod 0600 {} \;
find /etc/dovecot -type d -exec chmod 755 {} \;
```


Uma referência concisa e importante é [ubuntu.com/community/Dovecot](https://help.ubuntu.com/community/Dovecot).
