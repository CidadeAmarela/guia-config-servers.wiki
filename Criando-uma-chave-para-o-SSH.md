Para reforçar a segurança do SSH é necessário criar uma chave. A forma mais simples é descrita [neste tutorial Digitalocean](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys) (ou [mais superficialmente neste](https://help.github.com/articles/generating-an-ssh-key/)), que pode ser resumida nos seguintes passos:

 1. verificar se existe chave: <br/>`$ ls -al ~/.ssh`

 2. gerar chave no diretório `/home/user/.ssh/id_rsa`,  <br/>`$ ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`

 3. copiar a chave pública para o servidor: <br/>`$ cat ~/.ssh/id_rsa.pub | ssh username@remote_host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"`

 4. editar ssh config.: <br/>`$ sudo nano /etc/ssh/sshd_config` e responder na interface,
  - PermitRootLogin no
  - PasswordAuthentication no
  - AllowUsers user1 user2

 5. `$ sudo service sshd restart`

-----
## BUGS e slucoes

 1. Permission denied (publickey) no passo-3  .. 
 2. ..

A solução para o bug1 foi `sudo nano /etc/ssh/sshd_config`  e alterar as linhas 
```
PermitRootLogin yes
PasswordAuthentication yes
```

