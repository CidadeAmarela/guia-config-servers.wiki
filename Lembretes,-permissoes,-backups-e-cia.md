no `/var/www/html` ver http://askubuntu.com/a/51337/439867
```
sudo adduser <username> www-data
sudo chown -R www-data:www-data /var/www
sudo chmod -R g+rwX /var/www
```
but ... no permission.. . ver http://askubuntu.com/a/209486/439867

## Backup Mediawiki ##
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

