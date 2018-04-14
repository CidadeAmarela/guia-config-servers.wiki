## Conferir periodicamente com rkhunter
Basta instalar com `sudo apt install rkhunter`. O comando `rkhunter --check`  pode apresentar alguns _warnings_ de "falso positivo", os mais comuns são relativos a:

* `/usr/bin/lwp-request` resolve-se conforme https://unix.stackexchange.com/a/397723/130402
* "passwd file changes" resolve-se com inspeção sobre `more /etc/passwd` ([detalhes](https://askubuntu.com/a/593250/439867)) 
* "group file changes" ...
*   `/dev`  (filesystem check) for suspicious file types
*   (filesystem check) hidden files and directories

Ver `/var/log/rkhunter.log` e outras dicas em [how-to-install-and-use](https://hostpresto.com/community/tutorials/how-to-install-and-use-rkhunter-on-ubuntu-14-04/).

Outros elementos de verificação: [ver dicas aqui](https://askubuntu.com/a/325941/439867)... Mas o ideal, se houver suspeita, é ter a capacidade de reformatar o servidor e começar do zero de forma mais segura, sem riscos durante a reinstalação.

## BasicSecurity

https://wiki.ubuntu.com/BasicSecurity