# Java SE Development Kit 11.0.14

## Download

- https://www.oracle.com/java/technologies/downloads/#java11

## Instalação

```
### rpm 
$ sudo rpm -ivh jdk-11.0.14*

### apt
$ sudo dpkg -i jdk-11.0*

```
## Configuração

Adicionar ao arquivo `/etc/profile` a linha export `JAVA_HOME=/usr/lib/jvm/jdk-11/`


# DataModeler

## Requirements
- JDK 11

## Download
- Download SQL Developer Data Modeler [aqui](https://www.oracle.com/tools/downloads/sql-data-modeler-downloads.html)


## Install .rpm
```
$ sudo rpm -Uvh datamodeler-21.4.1*
```
## Install .deb

```
$ sudo apt-get update 
$ apt-get upgrade
$ sudo apt-get install alien  # para traduzir pacote .rpm -> .deb
$ sudo alien datamodeler*
$ sudo dpkg -i datamodeler*
```


# MySQL

## Downloading

- https://dev.mysql.com/downloads/

## APT Repository

- https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/


## Yum Repository

- https://dev.mysql.com/doc/refman/8.0/en/linux-installation-yum-repo.html

## Administração
```
### gerar a senha
$ sudo grep 'temporary password' /var/log/mysqld.log

### Acessando
$ mysql -uroot --password 
mysql> ALTER USER 'root'@'localhost' IDENTIFIED BY 'M$ql1974';
$ mysql -uroot --password M$ql1974

### Star/status/stop
$ systemctl start mysqld
$ systemctl status mysqld
$ systemctl stop mysqld

### Star/status/stop
$ mysql -f -v -u root --password=M$ql1974 < script.sql > _script.log
```


# MySQL Workbench


# OracleXe
