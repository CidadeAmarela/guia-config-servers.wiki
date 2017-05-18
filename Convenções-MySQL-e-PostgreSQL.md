Convenções a serem adotadas em todos os servidores CidadeAmarela

## Charset e collate
Obrigatoriamente *charset UTF-8*. Quanto à sensibilidade a maiúsculas e ordenação (indiferente ou não a acentos), preferir não-sensibilidade, como no [padrão suíço](http://collation-charts.org/mysql60/mysql604.utf8_swedish_ci.html). Em casos onde o pt-BR é configurável, a convenção pode variar conforme a tradição de uso nos projetos legados (no PostgreSQL já adotava-se `pt-BR`).

```sql
-- MySQL
-- (não sensível a acentos latinos ou maísculas/minúsculas)
CREATE DATABASE nomeDaBase 
 DEFAULT CHARACTER SET utf8 DEFAULT 
 COLLATE utf8_swedish_ci;  

-- PostgreSQL
-- (segue padrão pt-BR e permite  controle da sensibilidade em separado)
CREATE DATABASE nomeDaBase
WITH OWNER = postgres
        ENCODING = 'UTF8'
        TABLESPACE = pg_default
        LC_COLLATE = 'pt_BR.UTF-8'
        LC_CTYPE = 'pt_BR.UTF-8'
    CONNECTION LIMIT = -1
   TEMPLATE template0;
```

No MySQL, opcionalmente quando justificado, usar [`COLLATE utf8_general_ci`](http://collation-charts.org/mysql60/mysql604.utf8_general_ci.ipa.html) (não corresponde e joga todos os acentos pro final), ver [discussão](http://pt.stackoverflow.com/a/72142/4186). 

... Dicionários `pt-BR`...

## Uso de configuração default

Para evitar problemas nos testes e instalações básicas, manter a convenção do usuário `postgres` com senha `postgres`. Para que essa convenção funcione nas conexões básicas, como `psql -U postgres -W` digitando-se a senha, ou usando `PGPASSWORD=postgres psql -U postgres`, é preciso:

1. [Garantir que o usuário e base *postgres*  existam](http://stackoverflow.com/a/10861320). <br/>Procedimento usual no linux, conferir com `su - postgres` se existe usuário *postgres* com senha *postgres*. Procedimento usual no *psql* da base *template1*, `ALTER USER postgres WITH PASSWORD 'postgres'`.

2. Garantir que o servidor esteja [configurado para autentir por MD5](http://stackoverflow.com/a/18664239)<br/>`sudo nano /etc/postgresql/9.X/main/pg_hba.conf`  mudando "local all postgres peer" para "local all postgres md5".


