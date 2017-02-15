no `/var/www/html` ver http://askubuntu.com/a/51337/439867
```
sudo adduser <username> www-data
sudo chown -R www-data:www-data /var/www
sudo chmod -R g+rwX /var/www
```
but ... no permission.. . ver http://askubuntu.com/a/209486/439867

## Backup Mediawiki ##
Usando [antiga receita](http://stackoverflow.com/questions/1002258/exporting-and-importing-images-in-mediawiki/8771896#8771896) com algumas adaptações... Passo a passo:


```sh
php maintenance/dumpUploads.php | \
   sed 's~mwstore://local-backend/local-public~./images~' > ~/bkMediawikis2016/Wiki-do-MEI.Xpack/imageFull.txt
mkdir ~/bkMediawikis2016/Wiki-do-MEI.Xpack/imageFull
cp $(cat ~/bkMediawikis2016/Wiki-do-MEI.Xpack/imageFull.txt) ~/bkMediawikis2016/Wiki-do-MEI.Xpack/imageFull
# talvez mais simples pipe com | cpio -pvdum DESTINATION_FOLDER
```





