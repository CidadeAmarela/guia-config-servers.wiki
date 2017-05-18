Passo-a-passo:

## PASSO ZERO com o suporte CidadeAmarela ##
Dados técnicos para o suporte lembrar:

 1. Cadastro do dominio na DigitalOcean com confirmação do DNS ... 
 2. LETs faz confirmar http e https do dominio 
 3. Adicionar dominio e contas (alias ou nao) no Postfixadmin

### Decisão do usuário
1. Redirecionamento para GMail (alias externo)

   1.1.  Simular dono do email

2. IMAP no agente de email (Thunderbird, Outlook, etc.)
3. IMAP no GMail

## Passo 1 - na interface Web do Gmail ##
Abrir na Web o Gmail com  um endereço de e-mail que você possui. Abra o Gmail no computador.
No canto superior direito, clique em Configurações Configurações.

Clique na guia Contas e importação ou Contas.

Na seção "Enviar e-mail como", clique em Adicionar outro endereço de e-mail que você possui.
Digite seu nome e o endereço com o qual pretende enviar mensagens.
Clique em Próxima etapa.

* antes Habilitar IMAP
* servidor SMTP (`dominio` NAO "smtp.yellow") 
*  nome de usuário completo: fulano@dominio 
*  senha IMAP.
* conexão SSL
* porta 465

Clique em Adicionar conta.


## Passo 2 - Confirmar o endereço ##
Faça login na conta que você adicionou. Abra a mensagem de confirmação que você recebeu do Gmail. Preencher o formulário anterior com o código, por fim clique no link.

## Passo 3 -  Alterar o endereço "De" ##
Na mensagem, clique na linha "De".
(Se você não vir o campo "De", clique no espaço ao lado do e-mail do destinatário.)

Selecione o endereço de envio.

# No Thunderbird ou Outlook 

Lembrar que

* IMAP: é o protolo preferido, mesmo existindo a possibilidade de POP3, use IMAP.

* SMTP: apesar de ser "transfer protocol", nestas aplicações é utilizado apenas como protocolo de saída (para o envio das mensagens).

* SSL/TSL: são opções da camada de segurança, e fizemos opção por SSL, o que significa que o domínio já está rodando com HTTPS, como prova de que a camada foi instalada no dominio.  Nos protocolos IMAP e SMTP a camada de segunrança é SSL com porta 465.

Links para tuturais que podem talvez ajudar:

* Thunderbird v45.5.1: [tutorial Mozilla] (https://support.mozilla.org/pt-BR/kb/configuracao-manual-da-conta)
* preferences
* account settings
* account acitons
* add mail account
* email address: 
* senha:
* IMPA(remote folders)
* done

* confirm security exception (porta: 143 (servidor IMAP) e porta: 587 (servidor SMTP))<br/>PS: porta 143 para o servidor IMAP, porta 587 do servidor SMTP.


* ok

* Outlook 2016 no Windows: [tutorial Tecmundo](https://www.tecmundo.com.br/office-2016/88091-configurando-conta-email-outlook-2016.htm), [tutorial One](https://www.one.com/pt/suporte/guias/configuracao-do-microsoft-outolook-2016)... 
* Outlook 2015 Windows: [tecmundo](http://www.techtudo.com.br/dicas-e-tutoriais/noticia/2015/01/como-adicionar-uma-conta-no-outlook.html), ...
* Outlook antigo: ... [outlook 2007](https://www.tecmundo.com.br/office/2121-outlook-use-o-protocolo-imap-para-receber-e-mail-do-gmail-no-cliente-da-microsoft.htm).

* Outlook 2016 no Mac: [direto do support.office.com](https://support.office.com/pt-br/article/Configura%C3%A7%C3%B5es-b%C3%A1sicas-de-conta-IMAP-no-Outlook-2016-para-Mac-cde6ae75-2f3e-4ed4-a97c-b86e8e8e22f2)
