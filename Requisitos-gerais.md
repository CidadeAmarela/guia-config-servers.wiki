Requisitos gerais do servidor (máquina virtual) e dos serviços

## Hardware Mínimo ##
* RAM: **1 GB**
* DISK: **SSD 30 GB** (3.5 GB swap) 

## Sistema e servers ##

* *Sys*: **Ubuntu server 16.04.1 LTS**, kernel **64 bits** ([automático](https://cloud.digitalocean.com/droplets/new?size=1gb&region=nyc2))
* *Web server*: **Apache v 2.2**
* *E-mail server*: 
 * SMPT server: **PostFix v3.1+**
 * mail transfer agent (MTA): **PostFix** 
 * POP3 e IMAP server: [Dovecot](https://en.wikipedia.org/wiki/Dovecot_(software)) ou [DBMail](http://www.dbmail.eu/)

* *Database server*: 
  * PostgreSQL v 9.6+ (principal)
  * MySQL v5.7+ (quando requerido)

## Linguagens e frameworks ##

* Linguagens (terminal e módulo Apache): PHP v 7.0+; Python v3.5+; NodeJS v4.6+ LTS.
* Libs gerais: XML-DOM e XSLT: [Libxml2](https://en.wikipedia.org/wiki/Libxml2)
* ...

