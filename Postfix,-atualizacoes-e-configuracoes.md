Aumentando o tamanho dos anexos.

```
sudo postconf -d | grep message_size_limit
message_size_limit = 10240000

sudo postconf -e message_size_limit=52428800
service postfix restart
```