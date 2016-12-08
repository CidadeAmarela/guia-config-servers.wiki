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
* servidor SMTP (yellowtown.org NAO "smtp.yellow") 
*  nome de usuário completo: fulano@dominio 
*  senha IMAP.
* conexão SSL
* porta 465

Clique em Adicionar conta.


## Passo 2 - Confirmar o endereço ##
Faça login na conta que você adicionou.
Abra a mensagem de confirmação que você recebeu do Gmail.
Clique no link.

## Passo 3 -  Alterar o endereço "De" ##
Na mensagem, clique na linha "De".
(Se você não vir o campo "De", clique no espaço ao lado do e-mail do destinatário.)

Selecione o endereço de envio.
