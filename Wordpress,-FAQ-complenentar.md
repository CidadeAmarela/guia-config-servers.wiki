A maior parte das instruções se baseia no uso do admin, dos plugins ou do wp-cli. Damos preferência ao wp-cli.

## Como contornar falhas do backup?

Quando puxamos de um dominio antigo para outro, novo, o plugin de backup avisa que o backup de banco de dados requer transferência e portanto vai falhar... se clicamos em continuar, o wp-admin deixa de funcionar.

Para contornar o problema usar receita final completa de [codex.wordpress.org/Changing_The_Site_URL](https://codex.wordpress.org/Changing_The_Site_URL#wp-cli), ou seja
* `wp option update home 'http://example.com'` 
* `wp option update siteurl 'http://example.com'` 
* `wp search-replace 'example.dev' 'example.com' --skip-columns=guid`

## Como configurar email do site?
Ver [Email-IMAP-da-CidadeAmarela-no-Gmail](https://github.com/CidadeAmarela/guia-config-servers/wiki/Email-IMAP-da-CidadeAmarela-no-Gmail).


