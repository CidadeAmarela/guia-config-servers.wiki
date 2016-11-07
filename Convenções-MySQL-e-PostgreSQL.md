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