Certificados em ordem, mesmo que navegador diga o contrário (redireciona para IP), ver todos sob yellow: https://www.ssllabs.com/ssltest/analyze.html?d=yellowtown.org

---

Importante entender a [história do projeto letsencrypt](https://community.letsencrypt.org/t/we-really-need-to-use-letsencrypt-command-better-certbot/24474):

* Quando nasceu o projeto, desenvolveu-se o comando `letsencrypt` 
* Então veio algo mais amplo e com uma comunidade maior, o comando `certbot`, que de fato acabou substituindo o comando `letsencrypt`. É a principal referência hoje.
* Como o `certbot` é amplo, ambicioso e complexo, em paralelo vem sendo mantida uma versão mais simples, o `letsencrypt-cli` 

Hoje (2017) portanto, deve-se adotar o seguinte:
* Descartar qualquer uso do comando `letsencrypt`, está obsoleto.
* Avaliar o que usar, se  `letsencrypt-cli` ou `certbot`. Na dúvida ficar com `certbot`.



