# MySQL

**Using MySQL APT Repository**

1. Download **MySQL APT repository**
   - https://dev.mysql.com/downloads/repo/apt/
1. Adding the **MySQL APT Repository**
   - `$  sudo dpkg -i mysql-apt-config_w.x.y-z_all.deb`
1. Fixing local key
   - `sudo apt-key export 3A798D29 | sudo gpg --dearmour -o /etc/apt/trusted.gpg.d/mysql-key.gpg`
1. Update system package information
   - `$ sudo apt-get update`
1. Installing MySQL
   - `$ sudo apt-get install mysql-community-server`
1. Adminstration
   - `$ sudo systemctl [status|start|stop] mysql`
1. Running scripts
   - `$ sudo mysql -v --force < script.sql > script.log`

- https://dev.mysql.com/doc/mysql-apt-repo-quick-guide/en/

**Using MySQL Yum Repository**

1. Download **MySQL Yum repository**
   - https://dev.mysql.com/downloads/repo/yum/
1. Adding the MySQL Yum Repository
   - `$ sudo yum install mysql80-community-release-x-y.noarch.rpm`
1. Update system package information
   - `$ sudo yum update`
1. Installing
   - `$ sudo yum install mysql-community-server`
1. Starting service
   - `$ sudo systemctl start mysqld`
1. Reveal root password
   - `$ sudo grep 'temporary password' /var/log/mysqld.log`
1. Configuring MySQL before the first use
   - `S sudo mysql_secure_installation`
1. Adminstration
   - `$ sudo systemctl [status|start|stop] mysqld`

- https://dev.mysql.com/doc/refman/8.0/en/linux-installation-yum-repo.html

**MySQL Connectors**

- https://www.mysql.com/products/connector/

**Administração**

```
$ sudo mysql -u root -p //login com usuario root 
$ sudo mysql -f -v -u root --password=M$ql1974 < script.sql > _script.log // aplicando um script
```

**Links Interessantes**

- https://linuxhint.com/change-mysql-root-password-ubuntu/

# Oracle19c

- https://oracle-base.com/articles/19c/oracle-db-19c-installation-on-fedora-44


# OracleXe

**Download**

- https://www.oracle.com/br/database/technologies/xe-downloads.html

**Install .rpm**

- https://docs.oracle.com/en/database/oracle/oracle-database/21/xeinl/installing-oracle-database-xe.html#GUID-728E4F0A-DBD1-43B1-9837-C6A460432733  


**Install .deb**

```
$ sudo apt-get update 
$ sudo apt-get upgrade
$ sudo apt-get install alien  # para traduzir pacote .rpm -> .deb
$ sudo alien oracle-data-xe*
$ sudo dpkg -i oracle-data-xe*
```

# PostgreSQL

## Red Hat family

**Download**

- https://www.postgresql.org/download/linux/redhat/

**Red Hat family**  
```
# postgresql-setup --initdb  
# systemctl enable postgresql.service  
# systemctl start postgresql.service  
$ sudo -i -u postgres  
$ psql

postgres=# create database dvdrental;
postgres=# \c dvdrental
postgres=# create table a(a integer)

```
