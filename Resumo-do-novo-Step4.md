(PERIGO, NAO ESTAMOS MAIS USANDO letsencrypt, é certbot)

Depois do step3, é oportuno criar e testar os certificados SSL.

## Criando SSL com letsencrypt

Instrucoes deste [digitalocean.com/tutorials/how-to](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04), resumo em linhas de comando já configurando:

```sh
apt-get install python-letsencrypt-apache

# faz um certificado só para todos: 
letsencrypt --apache -d yellowtown.org -d www.yellowtown.org -d wpteste.yellowtown.org -d pellegrini.yellowtown.org -d wiki.yellowtown.org -d zenzemar.com.br -d www.zenzemar.com.br -d wiki-do-mei.org -d www.wiki-do-mei.org -d senocosseno.com.br -d www.senocosseno.com.br -d senoecosseno.com.br -d www.senoecosseno.com.br -d atarica.com.br -d www.atarica.com.br -d fabrincantes.com -d www.fabrincantes.com -d redemocracia.com.br -d www.redemocracia.com.br -d redemocratizando.com.br avalcar.com.br -d www.avalcar.com.br -d consercar.com.br -d www.consercar.com.br -d consultabil.net.br -d www.consultabil.net.br -d nossoestudio.srv.br -d www.nossoestudio.srv.br -d ofercar.com.br -d www.ofercar.com.br -d senocosseno.net.br -d www.senocosseno.net.br -d senoecosseno.net.br -d www.senoecosseno.net.br
```

Atenção é mais longo,e precisa ir com tudo no expand,
```sh
letsencrypt --apache -d yellowtown.org -d atarica.com.br  -d avalcar.com.br  -d consercar.com.br  -d consultabil.net.br  -d fabrincantes.com  -d nossoestudio.srv.br  -d ofercar.com.br  -d redemocracia.com.br  -d redemocratizando.com.br  -d senocosseno.com.br  -d senocosseno.net.br  -d senoecosseno.com.br  -d senoecosseno.net.br  -d wiki-do-mei.org  -d zenzemar.com.br  -d www.atarica.com.br  -d www.avalcar.com.br  -d www.consercar.com.br  -d www.consultabil.net.br  -d www.fabrincantes.com  -d www.nossoestudio.srv.br  -d www.ofercar.com.br  -d www.redemocracia.com.br  -d www.redemocratizando.com.br  -d www.senocosseno.com.br  -d www.senocosseno.net.br  -d www.senoecosseno.com.br  -d www.senoecosseno.net.br  -d www.wiki-do-mei.org  -d www.yellowtown.org  -d www.zenzemar.com.br
```
Depois de ter feito o primeiro, se aparecerem novos domínios ou subdomínios, acrescentar  `--expand`

Em seguida testar os sites no HTTPS, e por fim certificar uma amostra deles com [ssllabs.com/ssltest](https://www.ssllabs.com/ssltest), por exemplo [ssltest com yellowtown.org](https://www.ssllabs.com/ssltest/analyze.html?d=yellowtown.org).

Como é esperado também usar o **SSL no Postfix e Dovecot**, fica a dúvida se precisa de algo mais além do `--apache`: não (!), é apenas isso mesmo. 

PS: na dúvida confira discussões da *community.letsencrypt* ([exemplo](https://community.letsencrypt.org/t/using-le-with-postfix-dovecot-pop3-ssl/10289/4)), e experiências similares &mdash; vários exemplos como  [docker-mailserver/wiki/Configure-SSL](https://github.com/tomav/docker-mailserver/wiki/Configure-SSL#lets-encrypt-recommended), [processo arcaico com certbot manual](https://ubuntu101.co.za/ssl/postfix-and-dovecot-on-ubuntu-with-a-lets-encrypt-ssl-certificate), etc. Mas já atestamos que são inúteis.

Depois lembre-se retomar a **renovação** indicada no [digitalocean.com/tutorials/how-to](https://www.digitalocean.com/community/tutorials/how-to-secure-apache-with-let-s-encrypt-on-ubuntu-16-04): temos um `crontab` para ser preparado e testado.

NOTA: não usar `revoke`, exceto com plena confiança do que faz  `letsencrypt revoke --cert-path /caminho/do/seusite-cert.pem`, pois ele tira o certificado do ar, e não é preciso na expanção nem na substituição de domínios ou subdomínios.

Mais uma ref: [LetsEncrypt, Ubuntu 16.04, Apache, Postfix and Dovecot SSL](https://schipka.com/archives/130).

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
chown -R postfix:postfix /etc/postfix/
find /etc/postfix/ -type d -exec chmod 755 {} \;
find /etc/postfix/ -type f -exec chmod 644 {} \; # ou 0600 

chown -R vmail:vmail /var/mail/
find /var/mail/ -type f -exec chmod 0600 {} \; # aqui 600 foi o recomendado

chown -R dovecot:dovecot /etc/dovecot/
find /etc/dovecot -type d -exec chmod 755 {} \;
chgrp vmail /etc/dovecot/dovecot.conf

```

Uma referência concisa e importante é [ubuntu.com/community/Dovecot](https://help.ubuntu.com/community/Dovecot).
