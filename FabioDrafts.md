# CRIAR GRUPOS E USUÁRIOS - obs:rever permissões
groupadd -g 200 postfix
useradd -u 200 -d /dev/null -s /bin/false -g postfix postfix
groupadd -g 201 postdrop
groupadd -g 202 dovecot
useradd -d /dev/null -s /bin/false -u 202 -g 202 dovecot
groupadd -g 5000 vmail
useradd -d /var/mail/vmail -s /bin/false -u 5000 -g 5000 vmail

# INSTALAÇÃO POSTIFIX
`apt-get install postfix postfix-mysql`

* 1º tela interativa = ok
* 2º tela interativa = Internet Site
* 3º tela interativa = yellowtown.org
* 4º tela interativa = colocar email do system administrator
* 5º tela interativa = $myhostanme, localhost, localhost.$mydomain
* 6º tela interativa = no
* 7º tela interativa = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
* 8º tela interativa = 0
* 9º tela interativa = +
* 10º tela interativa = all

OBS: havendo necessidade, reconfigurar utilizando dpkg-reconfigure postfix.

#INSTALAÇÃO MAIL-UTILS
apt install mailutils
```sh
**teste de envio do postfix**
echo "Teste de e-mail com postfix" | mail -s "Teste Postfix" email@dominio.com

**teste de envio do postfix**
telnet localhost 25
ehlo email.dominio.com ESMTP
250-mail.exemplo.com
250-PIPELINING
250-SIZE 40000000
250-ETRN
250-STARTTLS
250-ENHANCEDSTATUSCODES
250-8BITMIME
250 DSN
quit
221 2.0.0 Bye
Connection closed by foreign host.

**verificar certificado STARTTLS**
openssl s_client -starttls smtp -connect localhost:25 -quiet

```

# CONFIGURAÇÃO POSTFIX

Criar usuário postfix no mysql: `mysql -u root -p`,
```sql
CREATE USER 'postfix'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON * . * TO 'postfix'@'localhost';
FLUSH PRIVILEGES;
```

em seguida criar BD postfix, ainda no mysql:
```sql
CREATE DATABASE postfix DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
```

Adicionar no arquivo /etc/postfix/main.cf:

```
myshostname = nomedoservidor.dominio.com.br
mydomain = dominio.com.br
myorigin = $mydomain
mydestination = $myhostname, localhost, localhost.$mydomain
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128

virtual_mailbox_domains = proxy:mysql:/etc/postfix/sql/mysql_virtual_domains_maps.cfcd /home
virtual_alias_maps =
   proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_maps.cf,
   proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_domain_maps.cf,
   proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_domain_catchall_maps.cf
virtual_mailbox_maps =
   proxy:mysql:/etc/postfix/sql/mysql_virtual_mailbox_maps.cf,
   proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_domain_mailbox_maps.cf

virtual_mailbox_base = /var/mail/vmail

// Additional for quota support
virtual_create_maildirsize = yes
virtual_mailbox_extended = yes
virtual_mailbox_limit_maps = mysql:/etc/postfix/sql/mysql_virtual_mailbox_limit_maps.cf
virtual_mailbox_limit_override = yes
virtual_maildir_limit_message = Sorry, the user's maildir has overdrawn his diskspace quota, please try again later.
virtual_overquota_bounce = yes
```

**Criar pasta sql em /etc/postfix/**
mkdir sql

**Criar 07 arquivos na pasta /etc/postfix/sql/:**

mysql_virtual_alias_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query = SELECT goto FROM alias WHERE address='%s' AND active = '1'
// #expansion_limit = 100

mysql_virtual_alias_domain_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query = SELECT goto FROM alias,alias_domain WHERE alias_domain.alias_domain = '%d' and alias.address = CONCAT('%u', '@', alias_domain.target_domain) AND alias.active = 1 AND alias_domain.active='1'

mysql_virtual_alias_domain_catchall_maps.cf:
// #handles catch-all settings of target-domain
user = postfix
password = password
hosts = localhost
dbname = postfix
query  = SELECT goto FROM alias,alias_domain WHERE alias_domain.alias_domain = '%d' and alias.address = CONCAT('@', alias_domain.target_domain) AND alias.active = 1 AND alias_domain.active='1'

mysql_virtual_domains_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query = SELECT domain FROM domain WHERE domain='%s' AND active = '1'
// #query = SELECT domain FROM domain WHERE domain='%s'
// #optional query to use when relaying for backup MX
// #query = SELECT domain FROM domain WHERE domain='%s' AND backupmx = '0' AND active = '1'
// #expansion_limit = 100

mysql_virtual_mailbox_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query = SELECT maildir FROM mailbox WHERE username='%s' AND active = '1'
// #expansion_limit = 100

mysql_virtual_alias_domain_mailbox_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query = SELECT maildir FROM mailbox,alias_domain WHERE alias_domain.alias_domain = '%d' and mailbox.username = CONCAT('%u', '@', alias_domain.target_domain) AND mailbox.active = 1 AND alias_domain.active='1'

// For quota support

mysql_virtual_mailbox_limit_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query = SELECT quota FROM mailbox WHERE username='%s' AND active = '1'
```
# INSTALAÇÃO POSTFIXADMIN
```sh
apt-get install php7.0-mbstring
apt-get install php7.0-imap
service apache2 restart

cd /var/www/html
wget http://downloads.sourceforge.net/project/postfixadmin/postfixadmin/postfixadmin-3.0/postfixadmin-3.0.tar.gz
tar -zxf postfixadmin-3.0.tar.gz
mv postfixadmin-3.0 pfadm
cd pfadm
chmod -R 777 templates_c
cp config.inc.php config.inc-sample.php
chown postfix:postfix  /var/www/html/pfadm/
chmod g+rwx  /var/www/html/pfadm/
```
/var/www/pfadm/config.inc.php:
```php
// Setar para true.
$CONF['configured'] = true;
// Definir o tipo de banco de dados, host, usuário, senha e base de dados.
$CONF['database_type'] = 'mysqli';
$CONF['database_host'] = 'localhost';
$CONF['database_user'] = 'postfixadmin';
$CONF['database_password'] = 'sua senha'; // Aqui você coloca sua senha.
$CONF['database_name'] = 'postfix';
// Email do administrador.
$CONF['admin_email'] = 'postmaster@gmail.com';
```

no browser: http://45.55.221.141/pfadm/setup.php

```
**Change setup password**
Setup password
Setup password (again) 
Generate hash password

//editar config.inc.php:
If you want to use the password you entered as setup password, edit config.inc.php or config.local.php and set
$CONF['setup_password'] = '852594c6a73547982879632624cdc92b:6876cc5d985ea1ecf3d228dd64db119f33523f74';

//Create superadmin account
Setup password Lost password?
Administrador: Endereço de email
Senha: Senha (confirmação): 

// tela de login:
http://45.55.221.141/pfadm/login.php
```

#REFS
_Virtual alias domain_:
* http://www.postfix.org/VIRTUAL_README.html
* http://www.postfix.org/postconf.5.html#virtual_alias_domains

# INSTALAÇÃO DOVECOT
sudo apt-get install dovecot-core dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-mysql

**CONFIGURAÇÃO**

/etc/dovecot/dovecot.conf
adicionar:
protocols = pop3 imap lmtp

/etc/dovecot/conf.d/10-mail.conf
comentar a linha:
mail_location = mbox:~/mail:INBOX=/var/mail/%u
adicionar a linha:
mail_location = maildir:/var/mail/vmail/%d/%n

/etc/dovecot/conf.d/10-auth.conf
disable_plaintext_auth = yes
auth_mechanisms = plain login

/etc/dovecot/conf.d/20-pop3.conf
descomentar abaixo:
pop3_uidl_format = %08Xu%08Xv
editar como abaixo:
pop3_client_workarounds = outlook-no-nuls oe-ns-eoh

**Postfix smtp-auth**
/etc/dovecot/conf.d/10-master.conf
comentar abaixo:
#unix_listener auth-userdb {
    #mode = 0666
    #user =
    #group =
  #}
editar como abaixo:
 # Postfix smtp-auth
   unix_listener /var/spool/postfix/private/auth {
    mode = 0666
    user = postfix
    group = postfix
   }

**SSL**
/etc/dovecot/conf.d/10-ssl.conf
ssl = yes
ssl_cert = </etc/ssl/certs/ssl-cert-snakeoil.pem
ssl_key = </etc/ssl/private/ssl-cert-snakeoil.key

**Dovecot *sql setup**
/etc/dovecot/dovecot-sql.conf.ext
driver = mysql
connect = host=localhost dbname=postfix user=postfix password=senha
default_pass_scheme = MD5-CRYPT
user_query = SELECT maildir, 1001 AS uid, 1001 AS gid FROM mailbox WHERE username = '%u' AND active='1'
password_query = SELECT username AS user,password FROM mailbox WHERE username = '%u' AND active='1'
user_query = SELECT CONCAT('/var/mail/vmail/', maildir) AS home, 1001 AS uid, 1001 AS gid, 
	CONCAT('*:bytes=', quota) AS quota_rule FROM mailbox WHERE username = '%u' AND active='1'

**Pastas e usuários**
criar pastas para futuro usuários:
sudo maildirmake.dovecot /etc/skel/Maildir
sudo maildirmake.dovecot /etc/skel/Maildir/.Drafts
sudo maildirmake.dovecot /etc/skel/Maildir/.Sent
sudo maildirmake.dovecot /etc/skel/Maildir/.Trash
sudo maildirmake.dovecot /etc/skel/Maildir/.Templates

e pastas para usuários existentes:
sudo cp -r /etc/skel/Maildir /home/myuser/
sudo chown -R myuser:usergroup /home/myuser/Maildir
sudo chmod -R 700 /home/myuser/Maildir

**Permissões**
chown -R vmail:vmail /var/mail/vmail
chmod u+w /var/mail/vmail

chown -R vmail:dovecot /etc/dovecot
chmod -R o-rwx /etc/dovecot

chmod -R o-rwx /etc/postfix

***************** instalar quota depois *******************
**Dovecot quota**
/etc/dovecot/conf.d/10-mail.conf:
mail_plugins = quota

/etc/dovecot/dovecot.conf
dict {
  quota = mysql:/etc/dovecot/dovecot-dict-quota.conf
}

/etc/dovecot/conf.d/90-quota.conf:
plugin {
  quota = dict:storage=200000 proxy::quota
}

/etc/dovecot/dovecot-sql.conf.ext:
user_query = SELECT maildir, 1001 AS uid, 1001 AS gid, CONCAT('dict:storage=',floor(quota/1000),' proxy::quota') as quota FROM mailbox WHERE username = '%u' AND active='1'

**criar arquivo:**
/etc/dovecot/dovecot-dict-quota.conf:
driver = mysql
connect = host=localhost dbname=postfix user=postfix password=senha
default_pass_scheme = MD5-CRYPT
table = quota
select_field = current
where_field = path
username_field = username

**habilitar suporte a quota no Postfixadmin**
/var/www/html/pfadm/config.inc.php:
$CONF['new_quota_table'] = 'YES'
**************************************************
start dovecot:
/etc/init.d/dovecot start

**Testar Dovecot**
dovecot -n

telnet localhost pop3
telnet localhost imap2

openssl s_client -connect mail.domain.com:993
A1 LOGIN username password
A2 LIST "" "*"
A3 EXAMINE INBOX

verificar se portas 25, 143 e 993 estão abertas:
netstat -A inet -nlp

systemctl status dovecot.service

**Configuração Postfix**
/etc/postfix/main.cf
inserir linhas abaixo:
smtpd_sasl_auth_enable = yes
smtpd_sasl_security_options = noanonymous
smtpd_sasl_local_domain = $myhostname
smtpd_recipient_restrictions = permit_sasl_authenticated,permit_mynetworks, reject_unauth_destination
broken_sasl_auth_clients = yes
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth

/etc/postfix/master.cf
descomentar 2 linhas como abaixo:
submission inet n       -       -       -       -       smtpd
#  -o syslog_name=postfix/submission
#  -o smtpd_tls_security_level=encrypt
#  -o smtpd_sasl_auth_enable=yes
#  -o smtpd_reject_unlisted_recipient=no
#  -o smtpd_client_restrictions=$mua_client_restrictions
#  -o smtpd_helo_restrictions=$mua_helo_restrictions
#  -o smtpd_sender_restrictions=$mua_sender_restrictions
#  -o smtpd_recipient_restrictions=permit_sasl_authenticated,reject
#  -o milter_macro_daemon_name=ORIGINATING
smtps     inet  n       -       -       -       -       smtpd
#  -o syslog_name=postfix/smtps
#  -o smtpd_tls_wrappermode=yes
#  -o smtpd_sasl_auth_enable=yes
#  -o smtpd_reject_unlisted_recipient=no
#  -o smtpd_client_restrictions=$mua_client_restrictions
#  -o smtpd_helo_restrictions=$mua_helo_restrictions
#  -o smtpd_sender_restrictions=$mua_sender_restrictions
#  -o smtpd_recipient_restrictions=permit_sasl_authenticated,reject
#  -o milter_macro_daemon_name=ORIGINATING

service postfix restart





