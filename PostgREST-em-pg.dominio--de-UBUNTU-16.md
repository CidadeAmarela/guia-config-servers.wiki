Primeira tentativa em [postgrest/issues/811](https://github.com/begriffs/postgrest/issues/811)...

```sh
sudo apt update
sudo apt install postgresql postgresql-contrib

# service postgresql restart Failed: Unit postgesql.service not found.
systemctl unmask postgresql
service postgesql restart   # ok 

cd ~
wget -c https://github.com/begriffs/postgrest/releases/download/v0.4.0.0/postgrest-0.4.0.0-ubuntu.tar.xz
tar xf  postgrest-0.4.0.0-ubuntu.tar.xz
ls -l postgrest
chmod 777 postgrest  # need it?
```

## Apoio
* [how-to-install-and-use-postgresql-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-postgresql-on-ubuntu-16-04)
* ...
