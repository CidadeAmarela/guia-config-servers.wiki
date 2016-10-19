criar usuário postfix no mysql:
Mysql -u root -p
CREATE USER 'postfix'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON * . * TO 'postfix'@'localhost';
FLUSH PRIVILEGES;

criar BD postfix no mysql:
CREATE DATABASE postfix DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;



