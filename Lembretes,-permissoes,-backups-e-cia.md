no `/var/www/html` ver http://askubuntu.com/a/51337/439867
```
sudo adduser <username> www-data
sudo chown -R www-data:www-data /var/www
sudo chmod -R g+rwX /var/www

sudo find /var/www -type d -exec chmod 775 {} \; # permissao para criar pastas, senao 755
sudo find /var/www -type f -exec chmod 655 {} \; # mais livre que 644, para editar manutencao
```

## Removendo Mediawiki Spam ##
Ver https://www.mediawiki.org/wiki/Manual:CleanupSpam.php
e demais opções indicadas no dump.

## Backup de dump-Mediawiki ##
O dump-Mediawiki é a copia exata (FTP) da pasta Mediawiki e o *dump* do banco de dados (tipicamente `mysqldump`). Expressando como `scp` remoto temos,

```sh
...
scp ...
mysqldump -u xpto -p -h mysql08.xpto.hostXPTOsites.ws xpto \
    | gzip > ~/bkMediawikis2016/XPTO-mysql08.bk2016.sql.gz
# or (not secure) use --password='pwd' 
```

## Restauro de dump-Mediawiki ##
... Caso haja necessidade de aproveitar filtros SQL , esse é o momento...   

Exemplo: após [ataque de spam-bot](https://www.mediawiki.org/wiki/User:Neoshinji#Prevent_spam_bots_from_registering), obter usuários cadastrados por hacker em determinada data, bem como páginas criadas por eles. [Deletar usários](http://www.inmotionhosting.com/support/edu/mediawiki/getting-started-mediawiki/mediawiki-manage-user-accounts) é mais facil no MySQL.

Passo-a-passo:

1. preparar o ambiente com versões compativeis de PHP e MySQL
2. criar base e carregar o mysql com o dump SQL 
3. exportar o zip da pasta original para o Apache (ex. '/var/www/html/oldWiki`) e preparar as permissões para isso 
4. testar em localhost
5. fazer a manutenção desejada no MySQL ou com ferramentas da API
6. exportar para XPack-Mediawiki, garantindo preservação e interoperabilidade do backup.

```sh
cd /var/www/  # supondo permissao 775 no html...
tar -xvzf ~/bkMediawikis2016/Wiki-do-MEI.tar.gz  -C html  # cria pasta Wiki-do-MEI
nano html/Wiki-do-MEI/
# edit $wgServer = "http://localhost";
# edit $wgDBserver = "localhost";
# edit $wgDBname to created database
# edit $wgDBuser to root or created user
# edit $wgDBpassword 
# ^x and save
```

## Backup XPack-Mediawiki ##
O XPack-Mediawiki é um backup de apenas conteúdos XML e imagens originais, é a melhor forma de "zerar" a Wikimedia para começar denovo, e para fins de **preservação de longo prazo**.

Usando [antiga receita](http://stackoverflow.com/questions/1002258/exporting-and-importing-images-in-mediawiki/8771896#8771896) com algumas adaptações... Tomando como exemplo o backup da Wiki-do-MEI.

Passo a passo para **criar pasta *XPack* do backup**:

```sh
mkdir ~/bkMediawikis2016/Wiki-do-MEI.Xpack  # a seguir backup demora e gera avisos
php dumpBackup.php --full > ~/bkMediawikis2016/Wiki-do-MEI.bkpack/dumpContent.xml
php maintenance/dumpUploads.php \
   | sed 's~mwstore://local-backend/local-public~./images~' \
   > ~/bkMediawikis2016/Wiki-do-MEI.Xpack/imageFull.txt
mkdir ~/bkMediawikis2016/Wiki-do-MEI.Xpack/imageFull
cp $(cat ~/bkMediawikis2016/Wiki-do-MEI.Xpack/imageFull.txt) \
   ~/bkMediawikis2016/Wiki-do-MEI.Xpack/imageFull
# talvez mais simples pipe com | cpio -pvdum DESTINATION_FOLDER
```
Em seguida o novo ambiente de Mediawiki deve ser criado, configurado e testado antes de receber o backup.

Passo a passo para **restaurar *XPack* numa nova Wiki**:

