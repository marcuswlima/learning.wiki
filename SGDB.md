# MySQL

## Usando o MySQL APT Repository

- Guia: https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/

1. Download do **MySQL APT repository**
   - https://dev.mysql.com/downloads/repo/apt/
1. Adicionar o **MySQL APT Repository**
   - `sudo dpkg -i mysql-apt-config_w.x.y-z_all.deb`
1. Corrigir a chave local
   - `sudo apt-key export 3A798D29 | sudo gpg --dearmour -o /etc/apt/trusted.gpg.d/mysql-key.gpg`
1. Atualizar informações dos pacotes
   - `sudo apt-get update`
1. Instalar o MySQL
   - `sudo apt-get install mysql-community-server`
1. Administração
   - `sudo systemctl [status|start|stop] mysql`
1. Executar scripts
   - `sudo mysql -v --force < script.sql > script.log`

## Usando o MySQL Yum Repository

- Guia: https://dev.mysql.com/doc/refman/8.0/en/linux-installation-yum-repo.html

1. Download do **MySQL Yum repository**
   - https://dev.mysql.com/downloads/repo/yum/
1. Adicionar o MySQL Yum Repository
   - `sudo yum install mysql80-community-release-x-y.noarch.rpm`
1. Atualizar informações dos pacotes
   - `sudo yum update`
1. Instalar
   - `sudo yum install mysql-community-server`
1. Iniciar o serviço
   - `sudo systemctl start mysqld`
1. Revelar a senha temporária do root
   - `sudo grep 'temporary password' /var/log/mysqld.log`
1. Configurar o MySQL antes do primeiro uso
   - `sudo mysql_secure_installation`
1. Administração
   - `sudo systemctl [status|start|stop] mysqld`

## MySQL Connectors

- https://www.mysql.com/products/connector/

## Administração

```bash
## login com usuário root (a senha é solicitada)
sudo mysql -u root -p

## aplicando um script
sudo mysql -f -v -u root -p < script.sql > _script.log
```

## Links interessantes

- https://linuxhint.com/change-mysql-root-password-ubuntu/

# Oracle19c

- https://oracle-base.com/articles/19c/oracle-db-19c-installation-on-fedora-44

# OracleXe

**Download**

- https://www.oracle.com/br/database/technologies/xe-downloads.html

**Install .rpm**

- https://docs.oracle.com/en/database/oracle/oracle-database/21/xeinl/installing-oracle-database-xe.html#GUID-728E4F0A-DBD1-43B1-9837-C6A460432733

**Install .deb**

```bash
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install alien  # para traduzir pacote .rpm -> .deb
sudo alien oracle-database-xe*
sudo dpkg -i oracle-database-xe*.deb
```

# PostgreSQL

## Red Hat family

**Download**

- https://www.postgresql.org/download/linux/redhat/

**Configuração inicial**

```bash
sudo postgresql-setup --initdb
sudo systemctl enable postgresql.service
sudo systemctl start postgresql.service
sudo -i -u postgres
psql
```

```sql
create database dvdrental;
\c dvdrental
create table a(a integer);
```
