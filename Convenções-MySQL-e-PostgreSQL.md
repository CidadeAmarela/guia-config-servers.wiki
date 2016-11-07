Convenções a serem adotadas em todos os servidores CidadeAmarela

## Charset e collate

```sql
-- MySQL
CREATE DATABASE nomeDaBase 
 DEFAULT CHARACTER SET utf8 DEFAULT 
 COLLATE latin1_swedish_ci; 

-- PostgreSQL
...
```

Opcionalmente, se justificado, usar `COLLATE utf8_general_ci`... Ver discussão em http://pt.stackoverflow.com/a/72142/4186

... Dicionários `pt-BR`...