# INSTALAÇÃO SSL
letsencrypt
$ sudo apt-get update
$ sudo apt-get install python-letsencrypt-apache
$ sudo letsencrypt --apache -d dominio.com -d www.dominio.com  // multiplo dominio
https://www.ssllabs.com/ssltest/analyze.html?d=dominio.com&latest // testar

# USUÁRIOS E PERMISSÕES
$ groupadd -g 200 postfix
$ useradd -u 200 -d /dev/null -s /bin/false -g postfix postfix
$ groupadd -g 201 postdrop
$ groupadd -g 202 dovecot
$ useradd -d /dev/null -s /bin/false -u 202 -g 202 dovecot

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
Find the MX (mail exchange) server
$ dig MX amazon.com +short // 5 amazon-smtp.amazon.com.
Find the ip address of the mx server
$ dig amazon-smtp.amazon.com +short // 207.171.184.25
**LOG**
$ /var/log/mail.log
**COMANDOS**
$ postconf // is the tool to peek inside the configurations of Postfix. It lists out everything in a name=value format linewise. So use the grep command to find whatever needed.
$ dovecot -n
$ systemctl status dovecot.service
$ doveadm user email1@example.com
**MAILUTILS**
$ echo "Teste de e-mail com postfix" | mail -s "Teste Postfix" user@dominio.com // teste de envio do postfix
**PORTAS**
$ netstat -ltnp
$ telnet localhost 25 (465, 587, 993, 995)
ehlo email.dominio.com ESMTP
**PROTOCOLOS**
$ ls -l /usr/share/dovecot/protocols.d // imapd lmtp pop3d
$ telnet localhost pop3
$ telnet localhost imap2
$ openssl s_client -starttls smtp -connect localhost:25 -quiet
$ openssl s_client -connect mail.domain.com:993






# CONFIGURAÇÃO MYSQL
Criar usuário postfix no mysql: mysql -u root -p
CREATE USER 'postfix'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON * . * TO 'postfix'@'localhost';
FLUSH PRIVILEGES;
CREATE DATABASE postfix DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;




# INSTALAÇÃO POSTIFIX
$ apt-get install postfix postfix-mysql
1º tela interativa = ok
2º tela interativa = Internet Site
3º tela interativa = dominio.com
4º tela interativa = colocar email do system administrator
5º tela interativa = $myhostanme, localhost, localhost.$mydomain
6º tela interativa = no
7º tela interativa = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
8º tela interativa = 0
9º tela interativa = +
10º tela interativa = all


OBS: havendo necessidade, reconfigurar utilizando dpkg-reconfigure postfix.


arquivo /etc/postfix/main.cf:
myshostname = mail.dominio.com
mydomain = dominio.com
myorigin = /etc/mailname
mydestination = $myhostname, localhost, localhost.$mydomain
mynetworks = 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
# TLS parameters
smtpd_tls_cert_file=/etc/letsencrypt/live/dominio.com/fullchain.pem
smtpd_tls_key_file=/etc/letsencrypt/live/dominio.com/privkey.pem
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
virtual_mailbox_domains = /etc/postfix/virtual_mailbox_domains // example.com OK mysite.com OK
# virtual_mailbox_maps = /etc/postfix/virtual_mailbox_maps // Lista de emails válidos. Não precisa, dovecot irá verificar
virtual_mailbox_domains =
proxy:mysql:/etc/postfix/sql/mysql_virtual_domains_maps.cf
virtual_alias_maps =
proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_maps.cf,
proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_domain_maps.cf,
proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_domain_catchall_maps.cf
virtual_mailbox_maps =
proxy:mysql:/etc/postfix/sql/mysql_virtual_mailbox_maps.cf,
proxy:mysql:/etc/postfix/sql/mysql_virtual_alias_domain_mailbox_maps.cf


$ postmap /etc/postfix/virtual_mailbox_domains


$ mkdir /etc/postfix/sql


Adicionar os arquivos abaixo:
/etc/postfix/sql/mysql_virtual_alias_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query = SELECT goto FROM alias WHERE address='%s' AND active = '1'
#expansion_limit = 100


/etc/postfix/sql/mysql_virtual_alias_domain_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query = SELECT goto FROM alias,alias_domain WHERE alias_domain.alias_domain = '%d' and alias.address = CONCAT('%u', '@', alias_domain.target_domain) AND alias.active = 1 AND alias_domain.active='1'


/etc/postfix/sql/mysql_virtual_alias_domain_catchall_maps.cf:
# handles catch-all settings of target-domain
user = postfix
password = password
hosts = localhost
dbname = postfix
query  = SELECT goto FROM alias,alias_domain WHERE alias_domain.alias_domain = '%d' and alias.address = CONCAT('@', alias_domain.target_domain) AND alias.active = 1 AND alias_domain.active='1'


/etc/postfix/sql/mysql_virtual_domains_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query = SELECT domain FROM domain WHERE domain='%s' AND active = '1'
#query = SELECT domain FROM domain WHERE domain='%s'
#optional query to use when relaying for backup MX
#query = SELECT domain FROM domain WHERE domain='%s' AND backupmx = '0' AND active = '1'
#expansion_limit = 100


/etc/postfix/sql/mysql_virtual_mailbox_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query    = SELECT maildir FROM mailbox WHERE username='%s' AND active = '1'
#expansion_limit = 100


/etc/postfix/sql/mysql_virtual_alias_domain_mailbox_maps.cf:
user = postfix
password = password
hosts = localhost
dbname = postfix
query = SELECT maildir FROM mailbox,alias_domain WHERE alias_domain.alias_domain = '%d' and mailbox.username = CONCAT('%u', '@', alias_domain.target_domain) AND mailbox.active = 1 AND alias_domain.active='1'


$ postmap -q yellowtown.org mysql:/etc/postfix/sql/mysql_virtual_alias_maps.cf
$ postmap -q yellowtown.org mysql:/etc/postfix/sql/mysql_virtual_alias_domain_maps.cf
$ postmap -q yellowtown.org mysql:/etc/postfix/sql/mysql_virtual_alias_domain_catchall_maps.cf
$ postmap -q yellowtown.org mysql:/etc/postfix/sql/mysql_virtual_domains_maps.cf
$ postmap -q yellowtown.org mysql:/etc/postfix/sql/mysql_virtual_mailbox_maps.cf
$ postmap -q yellowtown.org mysql:/etc/postfix/sql/mysql_virtual_alias_domain_mailbox_maps.cf


$ chown -R  user /etc/postfix/sql


arquivo /etc/postfix/master.cf:
descomentar
submission inet n       -       -       -       -       smtpd // enables the MSA service on port 587
smtps     inet  n       -       -       -       -       smtpd // starts the SSL-enabled SMTP service on port 465


$ chmod -R o-rwx /etc/postfix
$ sudo service postfix restart


# INSTALAÇÃO DOVECOT
sudo apt-get install dovecot-imapd dovecot-pop3d dovecot-lmtpd dovecot-mysql


arquivo /etc/dovecot/dovecot.conf:
descomentar:
!include_try /usr/share/dovecot/protocols.d/*.protocol
!include_try local.conf


$ ls -l /usr/share/dovecot/protocols.d // verificar protocolos imapd lmtp pop3d


arquivo /etc/dovecot/conf.d/10-mail.conf:
mail_location = maildir:/var/mail/vhosts/%d/%n // /var/mail/vhosts/dominio.com/mailuser/
mail_privileged_group = mail


$ ls -ld /var/mail // verificar permissão
$ mkdir /var/mail/vhosts/dominio.com  // armazenar emails
$ chown -R vmail:vmail /var/mail // trocar proprietário


arquivo /etc/dovecot/conf.d/10-master.conf:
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
    mode = 0600
        user = postfix
        group = postfix

  }
service auth {
.....
  # Postfix smtp-auth
  unix_listener /var/spool/postfix/private/auth {
    mode = 0666
        user=postfix
        group=postfix
 }
unix_listener auth-userdb {
    mode = 0600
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


arquivo /etc/dovecot/conf.d/10-auth.conf:
disable_plaintext_auth = yes // TLS/SSL encriptação para autenticação
auth_mechanisms = plain login // formato do password
Comentar:
#!include auth-system.conf.ext // system users from /etc/passwd
Descomentar:
!include auth-passwdfile.conf.ext // arquivo separado de usuários
!include auth-sql.conf.ext


arquivo /etc/dovecot/conf.d/auth-passwdfile.conf.ext:
passdb {
  driver = passwd-file
  args = scheme=PLAIN username_format=%u /etc/dovecot/dovecot-users
}
userdb {
  driver = static
#  args = username_format=%u /etc/dovecot/dovecot-users
args = uid=vmail gid=vmail home=/var/mail/vhosts/%d/%n

  # Default fields that can be overridden by passwd-file
  #default_fields = quota_rule=*:storage=1G

  # Override fields from passwd-file
  #override_fields = home=/home/virtual/%u
}


$ mkdir /etc/dovecot/dovecot-users:
user1@dominio.com:{plain}abc123
user2@dominio.com:{MD5-CRYPT}$1$JdyRMc6$qUwKZT40EVp/oIpVfAEXF1
$ doveadm pw -s MD5-CRYPT // gerar hash 
Enter new password: 
Retype new password: 
{MD5-CRYPT}$1$JdyRMcO6$qUwKZT40EVp/oIpVfAEXF1 // hash gerado


arquivo /etc/dovecot/conf.d/auth-sql.conf.ext:
passdb {
  driver = sql
  args = /etc/dovecot/dovecot-sql.conf.ext
}
userdb {
  driver = static
  args = uid=vmail gid=vmail home=/var/mail/vhosts/%d/%n
}


arquivo /etc/dovecot/dovecot-sql.conf.ext:
driver = mysql
connect = host=localhost dbname=postfix user=postfix password=senha
default_pass_scheme = MD5-CRYPT
user_query = SELECT maildir, 1001 AS uid, 1001 AS gid FROM mailbox WHERE username = '%u' AND active='1'
password_query = SELECT username AS user, password FROM mailbox WHERE username = '%u' AND active='1'
user_query = SELECT CONCAT('/var/mail/vhosts/', maildir) AS home, 1001 AS uid, 1001 AS gid, CONCAT('*:bytes=', quota) AS quota_rule FROM mailbox WHERE username = '%u' AND active='1'


$ chown -R vmail:dovecot /etc/dovecot


arquivo /etc/dovecot/conf.d/10-ssl.conf:
ssl = required
ssl_cert = </etc/letsencrypt/live/dominio.com/fullchain.pem
ssl_key = </etc/letsencrypt/live/dominio.com/privkey.pem


$ sudo service dovecot restart


# INSTALAÇÃO POSTFIXADMIN
apt-get install php7.0-mbstring php7.0-imap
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
$CONF['admin_email'] = 'postmaster@gmail.com';
```


no browser: http://45.55.221.141/pfadm/setup.php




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