Os steps

# step0 

ssh IP  com root, ex. `ssh root@11.22.221.141`. Se der erro (certamente dará se já usou antes do rebuild com mesmo IP), fazer `ssh-keygen -f "/home/fulano/.ssh/known_hosts" -R 11.22.221.141`.
obs:
    -trocar fulano pelo usuário local
    -a senha será enviada por email


# step1 
* https://github.com/CidadeAmarela/guia-config-servers/blob/master/scripts/step1.sh
ok

# step2
* https://github.com/CidadeAmarela/guia-config-servers/blob/master/scripts/step2.sh
pode pular se for só teste sem segurança.

# step3- ..
* https://github.com/CidadeAmarela/guia-config-servers/blob/master/scripts/step3.sh

# step4 - Postfix
wget https://sourceforge.net/projects/postfixadmin/files/postfixadmin/postfixadmin-3.0/postfixadmin-3.0.tar.gz/download

sudo DEBIAN_PRIORITY=low apt-get install postfix postfix-mysql

Configuração da instalação:
    General type of mail configuration -> Internet Site
    System mail name -> cidadeamarela
    Root and postmaster mail recipient -> usuário
    Other destinantions to accept mail for -> localhost, localhost.$mydomain
    Force sybchronous updates on mail queue -> No
    Local networks -> 127.0.0.0/8 [::ffff:127.0.0.0]/104 [::1]/128
    Mailbox size limit -> 0
    Local address extension character -> +
    Internet protocols to use -> all        

* https://github.com/CidadeAmarela/guia-config-servers/blob/master/etc/pfadmin_DOCUMENTS/POSTFIX_CONF.txt

# ...

* https://github.com/CidadeAmarela/guia-config-servers/blob/master/etc/pfadmin_DOCUMENTS/BACKUP_MX.txt
* 