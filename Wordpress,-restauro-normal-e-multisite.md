Ver também [[Step 5 wordpress multisite]] com o "GUIA DE INSTALAÇÃO DO WORDPRESS" e o "WORDPRESS MULTISITE".

## BACKUP DE ARQUIVOS DO WORDPRESS

1. No site WordPress (ex. "www.dominio") acessar `/wp-admin` (ex. "www.dominio/wp-admin")

2. Instalar plugin “UpdraftPlus”

3. No botão `UpdraftPlus -> Estado Atual -> Backup Agora` marcar:

  * Inclui o banco de dados no backup

  * Inclui quaisquer arquivos no backup (...)<br/>As suas configurações salvas também afetam o que vai para o backup - p.ex. arquivos excluídos.

     * Plugins
     * Temas
     * Uploads
     * Quaisquer outros diretórios encontrados dentro do wp-content

4. No botão `UpdraftPlus -> Backups Existentes (1)`

5. Campo Dados do backup (clique para baixar), escolha: Banco de dados, Plugins, Themes, Uploads, Others.

 * Baixar para o seu computador: salva no desktop
 * Apagar do seu servidor: remove arquivo de backup do servidor

## RESTAURO DE ARQUIVOS DE BACKUP DO WORDPRESS

1. No site WordPress (ex. "www.dominio") acessar `/wp-admin` (ex. "www.dominio/wp-admin")

2. Instalar plugin “UpdraftPlus”

3. No botão `UpdraftPlus -> Estado Atual -> Restaurar`:

  *  Mais tarefas: Carregar (upload) os arquivos do backup: selecione arquivos

4. Ou no botão `UpdraftPlus -> Backups Existentes` 

5. Campo *Ações*, escolha: Restaurar 

