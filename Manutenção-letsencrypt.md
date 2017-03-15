Certificados em ordem, mesmo que navegador diga o contrário (redireciona para IP), ver todos sob yellow: https://www.ssllabs.com/ssltest/analyze.html?d=yellowtown.org

IMPORTANTE: segundo [community.letsencrypt.org/we-really-need-to-use-letsencrypt-command](https://community.letsencrypt.org/t/we-really-need-to-use-letsencrypt-command-better-certbot/24474/4?u=ppkrauss) o melhor é usar comando `certbot` (!!) e no caso de renovação o comando é `certbot renew`. Ver Stacl e cia.. `certbot --help renew` e exemplos.

* Instalação com PPA: https://launchpad.net/~certbot/+archive/ubuntu/certbot
* Renew contínui: https://certbot.eff.org/#debianjessie-apache
* ... teste com https://www.ssllabs.com/ssltest/analyze.html?d=yellowtown.org  ver "DNS CAA"

```sh
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt install certbot

certbot --version
# certbot 0.11.1
```
BUGS?

```
certbot --apache
The following error was encountered:
[Errno 13] Permission denied: '/var/log/letsencrypt/letsencrypt.log'
If running as non-root, set --config-dir, --work-dir, and --logs-dir to writeable paths.
peter@yellowtown:~$ sudo certbot --apache
Saving debug log to /var/log/letsencrypt/letsencrypt.log
The requested apache plugin does not appear to be installed


sudo certbot renew --dry-run
Saving debug log to /var/log/letsencrypt/letsencrypt.log

-------------------------------------------------------------------------------
Processing /etc/letsencrypt/renewal/yellowtown.org.conf
-------------------------------------------------------------------------------
Renewal configuration file /etc/letsencrypt/renewal/yellowtown.org.conf produced an unexpected error: 'Namespace' object has no attribute 'apache_enmod'. Skipping.
** DRY RUN: simulating 'certbot renew' close to cert expiry
**          (The test certificates below have not been saved.)

No renewals were attempted.

Additionally, the following renewal configuration files were invalid: 
  /etc/letsencrypt/renewal/yellowtown.org.conf (parsefail)
** DRY RUN: simulating 'certbot renew' close to cert expiry
**          (The test certificates above have not been saved.)
0 renew failure(s), 1 parse failure(s)

```



---

Importante entender a [história do projeto letsencrypt](https://community.letsencrypt.org/t/we-really-need-to-use-letsencrypt-command-better-certbot/24474):

* Quando nasceu o projeto, desenvolveu-se o comando `letsencrypt` 
* Então veio algo mais amplo e com uma comunidade maior, o comando `certbot`, que de fato acabou substituindo o comando `letsencrypt`. É a principal referência hoje.
* Como o `certbot` é amplo, ambicioso e complexo, em paralelo vem sendo mantida uma versão mais simples, o `letsencrypt-cli` 

Hoje (2017) portanto, deve-se adotar o seguinte:
* Descartar qualquer uso do comando `letsencrypt`, está obsoleto.
* Avaliar o que usar, se  `letsencrypt-cli` ou `certbot`. Na dúvida ficar com `certbot`.


------

## Rodando

O dado é publico, pode ser obtido de https://www.ssllabs.com/ssltest/analyze.html?d=yellowtown.org

* Common names: yellowtown.org
* Alternative names: atarica.com.br avalcar.com.br consercar.com.br consultabil.net.br fabrincantes.com nossoestudio.srv.br ofercar.com.br pellegrini.yellowtown.org redemocracia.com.br redemocratizando.com.br senocosseno.com.br senocosseno.net.br senoecosseno.com.br senoecosseno.net.br wiki-do-mei.org wiki.yellowtown.org wpteste.yellowtown.org www.atarica.com.br www.avalcar.com.br www.consercar.com.br www.consultabil.net.br www.fabrincantes.com www.nossoestudio.srv.br www.ofercar.com.br www.redemocracia.com.br www.senocosseno.com.br www.senocosseno.net.br www.senoecosseno.com.br www.senoecosseno.net.br www.wiki-do-mei.org www.yellowtown.org www.zenzemar.com.br yellowtown.org zenzemar.com.br
* Key	RSA 2048 bits
* Signature algorithm	SHA256withRSA
* Issuer: Let's Encrypt Authority X3.  [AIA](http://cert.int-x3.letsencrypt.org/).

Ultima consulta:
* Valid from: Wed, 21 Dec 2016 04:26:00 UTC
* Valid until: Tue, 21 Mar 2017 04:26:00 UTC (expires in 14 days, 23 hours)


