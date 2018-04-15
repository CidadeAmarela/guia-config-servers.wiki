Lembretes:

*  `php.ini` a ser editado é o indicado por  `php --info | grep php.ini`, que está também no locate. 

* numa instalação de PHP com QR-code, precisa de **browscap**, confira `php --info | grep -i browscap` e atualize o ini conforme http://browscap.org  e wget `http://browscap.org/stream?q=Lite_PHP_BrowsCapINI -O lixo.ini'

* https://github.com/eric-brechemier/zero-passwords-server (conferir se há algo mais simples, senao trazar um fork para cá).
* Confira sugestões (cuidado parte técnica só Debian puro não Ubuntu) https://www.inventati.org/who/policy
* ...

----
## Restauro 

Antes de qualquer procedimento, comparar LocalSettings.php novo e velho, 
sobretudo `define` de constantes e declarações de `$wgExtraNamespaces`. Sem isso a importação é interrompida sem avisos, mesmo com debug ativo.


```sh
## lixo1
php maintenance/importDump.php --no-updates \
    --image-base-path ~/bkMediawikis2016/Wiki-do-MEI.Xpack/imageFull \
    ~/bkMediawikis2016/Wiki-do-MEI.Xpack/dumpContent-withSPAM.xml

## lixo2
zcat ~/bkMediawikis2016/Wiki-do-MEI-mysql04.bk2016.sql.gz \
     | mysql -u root  --password='xxxxx' -h localhost oldmei
unzip  ~/bkMediawikis2016/wiki-do-mei-locaweb.zip -d html/wiki-do-mei
```
-----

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

```sql
SELECT user_id, user_name, user_real_name, user_registration  
from meiuser 
where user_id > 5 and user_registration<'20160625001810' and user_registration>'20160130124544';

CREATE TABLE delspam AS  -- cache the spammer IDs
  SELECT user_id from meiuser 
  where user_id>5 AND user_registration<'20160625001810' and user_registration>'20160130124544';

select rev_id, rev_timestamp, rev_user, rev_user_text FROM meirevision where rev_user=0 AND rev_timestamp<'20160625001810' and rev_timestamp>'20160130124544';

select distinct rev_user_text FROM meirevision where rev_user=0 AND rev_timestamp<'20160625001810' and rev_timestamp>'20160130124544' order by 1;
select distinct rev_user_text FROM meirevision where rev_user=0 AND (rev_timestamp>'20160625001810' or rev_timestamp<'20160130124544') order by 1;

-- select * FROM meirevision where rev_user>5 AND rev_user in (select user_id from delspam) ;
-- DELETING!
DELETE FROM meirevision where rev_user>5 AND rev_user in (select user_id from delspam) AND rev_comment LIKE 'Criou%';
DELETE FROM meirevision where rev_user>5 AND rev_user in (select user_id from delspam) AND rev_comment>'';
DELETE FROM user WHERE user_id>5 AND user_id IN  (select user_id from delspam);
```

Ideal poder conferir reverso dos IPs, ex. `host 75.126.43.235`... Mas isso no log da Mediawiki, nao ajuda tanto ver um ano depois.

```sh
php maintenance/rebuildall.php  # ! important
php maintenance/purgeOldText.php
```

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

## Lembrete, Wikifarm ##

Entrar em contato com http://biowikifarm.net/meta/Biowikifarm
pois aparentemente o projeto na Mediawiki foi abandonado em favor de soluções tipo Docker... Roda em cima da VM com [Vagrant](https://www.mediawiki.org/wiki/MediaWiki-Vagrant).
ver tb [Wiki_family](https://www.mediawiki.org/wiki/Manual:Wiki_family)

A comunidade de experts tb pode responder perguntas sobre uso e instalação do VisualEditor e [questoes especificas](http://stackoverflow.com/q/42247339/287948). 

## Lembrete JWT 
Talvez mais eficiente e simples, para lidar com cabeçalhos HTTP, o uso direto da autenticação no web-server:

* Apache2 https://github.com/AnthonyDeroche/mod_authnz_jwt
* NGINX  http://nginx.org/en/docs/http/ngx_http_auth_jwt_module.html  https://www.nginx.com/solutions/api-gateway/

Opções de solução em nuvem orientada a API Gateway: https://www.nginx.com/blog/expedia-uses-nginx-for-cloud-migration-at-scale/

## Lembrete zip

Padrão ZIP que todo mundo consegue abrir em qualquer maquina:
* `zip -r myfiles.zip mydir`
* ... lembrar de ver zips no home/_usuario_ e trazer com `sftp`

## MySQL, recuperação direta da base física
Sem dump.
* https://stackoverflow.com/questions/484750/restoring-mysql-database-from-physical-files

## Dovecot
O comando  `doveadm mailbox list -u fulano@zenzemar.com.br` mostra que tem INBOX
Asim posso deletar a caixa explicitamente (senao nem deixa), `doveadm expunge -u fulano@zenzemar.com.br mailbox INBOX all`. Comprovadoa que deleta:  o zip do `/var/mail/vhosts/zenzemar.com.br` reduziu de 710816 para 22667.

