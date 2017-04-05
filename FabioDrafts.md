Guia de instalação Email Server

# INSTALAÇÃO SSL

```ssh
#NEW
sudo certbot --cert-name yellowtown.org -d yellowtown.org  -d atarica.com.br  -d avalcar.com.br  -d consercar.com.br  -d consultabil.net.br  -d nossoestudio.srv.br  -d ofercar.com.br  -d pellegrini.yellowtown.org  -d redemocracia.com.br  -d redemocratizando.com.br  -d senocosseno.com.br  -d senocosseno.net.br  -d senoecosseno.com.br  -d senoecosseno.net.br  -d wiki-do-mei.org  -d wiki.yellowtown.org  -d wpteste.yellowtown.org  -d www.atarica.com.br  -d www.avalcar.com.br  -d www.consercar.com.br  -d www.consultabil.net.br  -d www.nossoestudio.srv.br  -d www.ofercar.com.br  -d www.redemocracia.com.br  -d www.senocosseno.com.br  -d www.senocosseno.net.br  -d www.senoecosseno.com.br  -d www.senoecosseno.net.br  -d www.wiki-do-mei.org  -d www.yellowtown.org  -d www.zenzemar.com.br  -d zenzemar.com.br

# LIXO OLD letsencrypt
$ sudo apt-get update
$ sudo apt-get install python-letsencrypt-apache
$ sudo letsencrypt --apache -d yellowtown.org -d www.yellowtown.org -d wiki.yellowtown.org -d atarica.com.br -d www.atarica.com.br -d fabrincantes.com -d www.fabrincantes.com -d redemocracia.com.br -d www.redemocracia.com.br -d redemocratizando.com.br -d wiki-do-mei.org -d www.wiki-do-mei.org -d zenzemar.com.br -d www.zenzemar.com.br
```
testes em https://www.ssllabs.com/ssltest/analyze.html?d=dominio.com&latest

# CONFIGURAÇÃO MYSQL
Criar usuário postfix no mysql: `mysql -u root -p`. 
```sql
CREATE USER 'postfix'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON * postfix. * TO 'postfix'@'localhost';
FLUSH PRIVILEGES;
CREATE DATABASE postfix 
 DEFAULT CHARACTER SET utf8 
 DEFAULT COLLATE utf8_swedish_ci;
```
Ver considerações sobre *collate* [na Wiki sobre create table](https://github.com/CidadeAmarela/guia-config-servers/wiki/Conven%C3%A7%C3%B5es-MySQL-e-PostgreSQL).

# INSTALAÇÃO POSTIFIX

```sh
$ apt-get install postfix postfix-mysql
```
```
1º tela interativa = ok
2º tela interativa = Internet Site
3º tela interativa = yellowtown.org
4º tela interativa = peter@yellowtown.org
5º tela interativa = $myhostanme, localhost, localhost.$mydomain
6º tela interativa = no
7º tela interativa = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
8º tela interativa = 0
9º tela interativa = +
10º tela interativa = all

**OBS: havendo necessidade, reconfigurar utilizando dpkg-reconfigure postfix.**
```

**arquivo /etc/postfix/main.cf:**
myshostname = yellowtown.org
mydomain = dominio.com
myorigin = /etc/mailname
mydestination = $myhostname, localhost, localhost.$mydomain
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
# TLS parameters
smtpd_tls_cert_file=/etc/letsencrypt/live/yellowtown.org/fullchain.pem
smtpd_tls_key_file=/etc/letsencrypt/live/yellowtown.org/privkey.pem
smtpd_use_tls=yes
smtpd_tls_auth_only = yes
smtpd_tls_session_cache_database = btree:${data_directory}/smtpd_scache
smtp_tls_session_cache_database = btree:${data_directory}/smtp_scache
#Handing off local delivery to Dovecot's LMTP
virtual_transport = lmtp:unix:private/dovecot-lmtp
#Enabling SMTP for authenticated users, and handing off authentication to Dovecot
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_auth_enable = yes
#Virtual domains, users, and aliases
virtual_mailbox_domains =
mysql:/etc/postfix/sql/mysql_virtual_domains_maps.cf
virtual_mailbox_maps =
mysql:/etc/postfix/sql/mysql_virtual_mailbox_maps.cf,
mysql:/etc/postfix/sql/mysql_virtual_alias_domain_mailbox_maps.cf
virtual_alias_maps =
mysql:/etc/postfix/sql/mysql_virtual_alias_maps.cf,
mysql:/etc/postfix/sql/mysql_virtual_alias_domain_maps.cf,
mysql:/etc/postfix/sql/mysql_virtual_alias_domain_catchall_maps.cf

$ mkdir /etc/postfix/sql

**/etc/postfix/sql/mysql_virtual_domains_maps.cf:**
user = postfix
password = password
hosts = 127.0.0.1
dbname = postfix
query = SELECT domain FROM domain WHERE domain='%s' AND active = '1'
#query = SELECT domain FROM domain WHERE domain='%s'
#optional query to use when relaying for backup MX
#query = SELECT domain FROM domain WHERE domain='%s' AND backupmx = '0' AND active = '1'
#expansion_limit = 100

**/etc/postfix/sql/mysql_virtual_mailbox_maps.cf:**
user = postfix
password = password
hosts = 127.0.0.1
dbname = postfix
query    = SELECT maildir FROM mailbox WHERE username='%s' AND active = '1'
#expansion_limit = 100

**/etc/postfix/sql/mysql_virtual_alias_domain_mailbox_maps.cf:**
user = postfix
password = password
hosts = 127.0.0.1
dbname = postfix
query = SELECT maildir FROM mailbox, alias_domain WHERE alias_domain.alias_domain = '%d' and mailbox.username = CONCAT('%u', '@', alias_domain.target_domain) AND mailbox.active = '1' AND alias_domain.active='1'

**/etc/postfix/sql/mysql_virtual_alias_maps.cf:**
user = postfix
password = password
hosts = 127.0.0.1
dbname = postfix
query = SELECT goto FROM alias WHERE address='%s' AND active = '1'
#expansion_limit = 100

**/etc/postfix/sql/mysql_virtual_alias_domain_maps.cf:**
user = postfix
password = password
hosts = 127.0.0.1
dbname = postfix
query = SELECT goto FROM alias, alias_domain WHERE alias_domain.alias_domain = '%d' and alias.address = CONCAT('%u', '@', alias_domain.target_domain) AND alias.active = '1' AND alias_domain.active='1'

**/etc/postfix/sql/mysql_virtual_alias_domain_catchall_maps.cf:**
# handles catch-all settings of target-domain
user = postfix
password = password
hosts = 127.0.0.1
dbname = postfix
query  = SELECT goto FROM alias, alias_domain WHERE alias_domain.alias_domain = '%d' and alias.address = CONCAT('@', alias_domain.target_domain) AND alias.active = '1' AND alias_domain.active='1'

$ sudo chgrp postfix /etc/postfix/sql/mysql_*.cf
$ sudo chmod 640 /etc/postfix/sql/mysql_*.cf

$ sudo service postfix restart

**arquivo /etc/postfix/master.cf:**
descomentar
submission inet n       -       -       -       -       smtpd // enables the MSA service on port 587
smtps     inet  n       -       -       -       -       smtpd // starts the SSL-enabled SMTP service on port 465


$ chmod -R o-rwx /etc/postfix
$ sudo service postfix restart


# INSTALAÇÃO DOVECOT
sudo apt-get install dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-mysql


**arquivo /etc/dovecot/dovecot.conf:**
descomentar:
!include_try /usr/share/dovecot/protocols.d/*.protocol
!include_try local.conf


$ ls -l /usr/share/dovecot/protocols.d


**arquivo /etc/dovecot/conf.d/10-mail.conf:**
mail_location = maildir:/var/mail/vhosts/%d/%n
mail_privileged_group = mail


$ ls -ld /var/mail
$ mkdir -p /var/mail/vhosts/yellowtown.org
$ mkdir -p /var/mail/vhosts/fabrincantes.com
$ mkdir -p /var/mail/vhosts/zenzemar.com.br
$ groupadd -g 5000 vmail
$ useradd -g vmail -u 5000 vmail -d /var/mail
$ chown -R vmail:vmail /var/mail

**arquivo /etc/dovecot/conf.d/10-auth.conf:**
disable_plaintext_auth = yes
auth_mechanisms = plain login
Comentar:
#!include auth-system.conf.ext
Descomentar:
!include auth-sql.conf.ext

**arquivo /etc/dovecot/conf.d/auth-sql.conf.ext:**
passdb {
  driver = sql
  args = /etc/dovecot/dovecot-sql.conf.ext
}
userdb {
  driver = static
  args = uid=vmail gid=vmail home=/var/mail/vhosts/%d/%n
}

**arquivo /etc/dovecot/dovecot-sql.conf.ext:**
driver = mysql
connect = host=127.0.0.1 dbname=postfix user=postfix password=senha
default_pass_scheme = MD5-CRYPT
password_query = SELECT email as user, password FROM virtual_users WHERE email='%u';

$ chown -R vmail:dovecot /etc/dovecot
$ chmod -R o-rwx /etc/dovecot

**arquivo /etc/dovecot/conf.d/10-master.conf:**
service imap-login {
  inet_listener imap {
    #port = 143
  }
  inet_listener imaps {
    port = 993
    ssl = yes
  }
service pop3-login {
  inet_listener pop3 {
    #port = 110
  }
  inet_listener pop3s {
    port = 995
    ssl = yes
  }
}
service lmtp {
  unix_listener /var/spool/postfix/private/dovecot-lmtp {
    mode = 0666
        user = postfix
        group = postfix
  }
service auth {
  unix_listener /var/spool/postfix/private/auth {
    mode = 0666
        user=postfix
        group=postfix
 }
unix_listener auth-userdb {
    mode = 0666
    user = vmail
    #group =
  }
# Auth process is run as this user.
  user = dovecot
service auth-worker {
  # Auth worker process is run as root by default, so that it can access
  # /etc/shadow. If this isn't necessary, the user should be changed to
  # $default_internal_user.
  user = vmail
}

**arquivo /etc/dovecot/conf.d/10-ssl.conf:**
ssl = required
ssl_cert = </etc/letsencrypt/live/yellowtown.org/fullchain.pem
ssl_key = </etc/letsencrypt/live/yellowtown.org/privkey.pem

$ sudo service dovecot restart

# INSTALAÇÃO POSTFIXADMIN
$ apt-get install php7.0-mbstring php7.0-imap
$ service apache2 restart


$ cd /var/www/html
$ wget http://downloads.sourceforge.net/project/postfixadmin/postfixadmin/postfixadmin-3.0/postfixadmin-3.0.tar.gz
$ tar -zxf postfixadmin-3.0.tar.gz
$ mv postfixadmin-3.0 pfadm
$ cd pfadm
$ chmod -R 777 templates_c
$ cp config.inc.php config.inc-sample.php
$ chown postfix:postfix  /var/www/html/pfadm/
$ chmod g+rwx  /var/www/html/pfadm/


arquivo /var/www/pfadm/config.inc.php:
// Setar para true.
$CONF['configured'] = true;
// Definir o tipo de banco de dados, host, usuário, senha e base de dados.
$CONF['database_type'] = 'mysqli';
$CONF['database_host'] = 'localhost';
$CONF['database_user'] = 'postfixadmin';
$CONF['database_password'] = 'sua senha'; // Aqui você coloca sua senha.
$CONF['database_name'] = 'postfix';
// Email do administrador.
$CONF['admin_email'] = 'postmaster@dominio.com';
$CONF['encrypt'] = 'md5crypt';
$CONF['domain_path'] = 'YES';
$CONF['domain_in_mailbox'] = 'NO';


Digitar no browser: http://45.55.221.141/pfadm/setup.php


**Change setup password**
Setup password
Setup password (again)
Generate hash password


arquivo /var/www/pfadm/config.inc.php: // colocar o password gerado acima
$CONF['setup_password'] = '852594c6a73547982879632624cdc92b:6876cc5d985ea1ecf3d228dd64db119f33523f74';


//Create superadmin account
Setup password Lost password?
Administrador: Endereço de email
Senha: Senha (confirmação):


// tela de login:
http://45.55.221.141/pfadm/login.php

# CONFIGURAR EMAIL NO GMAIL
**Enviar e-mails de um endereço ou alias diferente**
Se você for o proprietário de outro endereço de e-mail, é possível enviar e-mail com esse endereço. Por exemplo:
Yahoo, Outlook ou outro endereço que não seja do Gmail
Seu domínio ou alias do trabalho, da escola ou da empresa, como @suaescola.edu ou seualias@gmail.com
Outro endereço do Gmail
**Etapa 1: Adicionar um endereço de e-mail que você possui**
Abra o Gmail no computador.
No canto superior direito, clique em Configurações  Configurações.
Clique na guia Contas e importação ou Contas.
Na seção "Enviar e-mail como", clique em Adicionar outro endereço de e-mail que você possui.
Digite seu nome e o endereço com o qual pretende enviar mensagens.
Clique em Próxima etapa.
Insira o servidor SMTP (yellowtown.org) e o nome de usuário@dominio e a senha dessa conta.
Clique em Adicionar conta.
**Etapa 2: Confirmar o endereço**
Faça login na conta que você adicionou.
Abra a mensagem de confirmação que você recebeu do Gmail.
Clique no link.
**Etapa 3: Alterar o endereço "De"**
Na mensagem, clique na linha "De".
(Se você não vir o campo "De", clique no espaço ao lado do e-mail do destinatário.)
Selecione o endereço de envio.



# RESUMO
´´´
# USUÁRIOS E PERMISSÕES
$ groupadd -g 5000 vmail
$ useradd -r -g vmail -u 5000 vmail -d /var/mail/vhosts -c "virtual mail user"

# PASTAS E PERMISSÕES
chown -R vmail:vmail /var/mail/vhosts
chmod u+w /var/mail/vhosts
chown -R vmail:dovecot /etc/dovecot
chmod -R o-rwx /etc/dovecot
chmod -R o-rwx /etc/postfix

# BACKUPS
$ cp /etc/postfix/main.cf /etc/postfix/main.cf.orig
$ cp /etc/postfix/master.cf /etc/postfix/master.cf.orig
$ cp /etc/dovecot/dovecot.conf /etc/dovecot/dovecot.conf.orig
$ cp /etc/dovecot/conf.d/10-mail.conf /etc/dovecot/conf.d/10-mail.conf.orig
$ cp /etc/dovecot/conf.d/10-auth.conf /etc/dovecot/conf.d/10-auth.conf.orig
$ cp /etc/dovecot/dovecot-sql.conf.ext /etc/dovecot/dovecot-sql.conf.ext.orig
$ cp /etc/dovecot/conf.d/10-master.conf /etc/dovecot/conf.d/10-master.conf.orig
$ cp /etc/dovecot/conf.d/10-ssl.conf /etc/dovecot/conf.d/10-ssl.conf.orig

# VERIFICAÇÕES

**MX**
Find the MX (mail exchange) server (exemplo: amazon)
$ dig MX amazon.com +short
Find the ip address of the mx server
$ dig amazon-smtp.amazon.com +short

**LOG**
$ /var/log/mail.log

**COMANDOS**
$ dovecot -n
$ ps -A | grep dovecot
$ systemctl status dovecot.service
$ doveadm user email1@dominio.com

**MAILUTILS**
$ echo "Teste de e-mail com postfix" | mail -s "Teste Postfix" user@dominio.com

**PORTAS**
$ netstat -ltnp
$ telnet localhost 25 (465, 587, 993, 995)
ehlo email.dominio.com ESMTP

**PROTOCOLOS**
$ ls -l /usr/share/dovecot/protocols.d
$ telnet localhost pop3
$ telnet localhost imap2
$ openssl s_client -starttls smtp -connect localhost:25 -quiet
$ openssl s_client -connect mail.dominio.com:993
A1 LOGIN username password
A2 LIST "" "*"
A3 EXAMINE INBOX
netcat mail.dominio.com 25
ehlo dominio.com
mail from: root@dominio.com
rcpt to: fmaster@dominio.com
Data
Subject: My first mail for my domain
Hi, Are you there? Regards, Admin
. (and Enter In a new Line)
Quit
netcat mail.dominio.com 143
* OK [CAPABILITY IMAP4rev1 UIDPLUS CHILDREN NAMESPACE THREAD=ORDEREDSUBJECT THREAD=REFERENCES SORT QUOTA IDLE ACL ACL2=UNION STARTTLS XCOURIEROUTBOX=INBOX.Outbox] Courier-IMAP ready. Copyright 1998-2005 Double Precision, Inc.  See COPYING for distribution information.
a login fmaster password
a OK LOGIN Ok.
a logout

**SSL**
https://www.sslshopper.com/ssl-checker.html