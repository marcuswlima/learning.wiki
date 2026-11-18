# SQLcl

## Download

- https://www.oracle.com/tools/downloads/sqlcl-downloads.html

## /etc/profile.d/sqlcl.sh (Environment)

```bash
$ sudo vim /etc/profile.d/sqlcl.sh
```

```bash
#!/bin/bash
export SQLCL_HOME=/opt/sqlcl
export LIB_DIR=$SQLCL_HOME/lib
export CLASSPATH=$LIB_DIR/*
export MAIN_CLASS=oracle.dbtools.raptor.scriptrunner.cmdline.SqlCli
export SQLPATH=
```


## Install

```bash
## Download
$ cd ~/Downloads
$ wget https://download.oracle.com/otn_software/java/sqldeveloper/sqlcl-latest.zip

## Instalação
$ sudo unzip ~/Downloads/sqlcl-latest.zip -d /opt

## Icon
$ sudo cp ~/Developer/github/learning.wiki/arquivos/sqlcl.jpg /opt/sqlcl/

## Privileges
sudo chmod -R a+rX /opt/sqlcl
```

## /usr/local/bin/sql (wrapper)

```bash
## Criando arquivo
sudo vim /usr/local/bin/sql
```

```bash
#!/bin/bash
/opt/sqlcl/bin/sql $*
```

```bash
## Privilegio de execução
sudo chmod a+x /usr/local/bin/sql
```

## sqlcl.desktop

```bash
## Criar arquivo
$ sudo vim /usr/share/applications/sqlcl.desktop 
```

```TXT
[Desktop Entry]
Name=Oracle SQLcl
Exec=/usr/local/bin/sqlcl /nolog
Terminal=true
Icon=/opt/sqlcl/sqlcl.jpg
Type=Application
```

```bash
## Posicionar arquivo do Desktop
$ sudo cp /usr/share/applications/sqlcl.desktop ~/Desktop
## Privilégios de execução
$ sudo chmod +x ~/Desktop/sqlcl.desktop
```

## conexões

```

CONNMGR add -folder dw
CONNMGR add -folder dw/producao
CONNMGR add -folder dw/homologacao
CONNMGR add -folder dw/desenv
CONNMGR add -folder transacional
CONNMGR add -folder transacional/producao
CONNMGR add -folder transacional/desenv


CONNMGR import Developer/TJPA/marcuswilliam/OracleSQLDeveloper/connections.json
CONNMGR import connections.json



CONNMGR move -CONN "dw-db-dsv dw apoio" dw/desenv
CONNMGR move -CONN "dw-db-dsv dw dimensional" dw/desenv
CONNMGR move -CONN "dw-db-dsv dw etltje" dw/desenv
CONNMGR move -CONN "dw-db-dsv dw libra" dw/desenv
CONNMGR move -CONN "dw-db-dsv dw mentoRH" dw/desenv
CONNMGR move -CONN "dw-db-dsv dw promag" dw/desenv

CONNMGR move -CONN "dw-db-hm dw dimensional" dw/homologacao
CONNMGR move -CONN "dw-db-hml dw etltje" dw/homologacao

CONNMGR move -CONN "dw-scan dw apoio" dw/producao
CONNMGR move -CONN "dw-scan dw etltje" dw/producao
CONNMGR move -CONN "dw-scan dw seplan_powerbi" dw/producao
CONNMGR move -CONN "orabidata" dw/producao

CONNMGR move -CONN "tjedb-db-dsv tjedbdg SP - Libra - ArrJud" transacional/desenv
CONNMGR move -CONN "beta sap2g arrecadacao - ArrExtra" transacional/desenv

CONNMGR move -CONN "tjpa-scan etltje pdba-ArrExtra" transacional/producao
CONNMGR move -CONN "thema-scan thema etltjpa" transacional/producao
CONNMGR move -CONN "tjedb-scan libra etltje" transacional/producao
CONNMGR move -CONN "tjpa-scan etltje pdba-ArrExtra" transacional/producao
```


# DataModeler

1. Requeriments
    - JDK11

1. Download
    - https://www.oracle.com/tools/downloads/sql-data-modeler-downloads.html

1. Install .rpm
    ```
    $ sudo rpm -Uvh datamodeler-21.4.1*
    ```
1. Install .deb

    ```
    $ sudo apt-get update 
    $ sudo apt-get upgrade
    $ sudo apt-get install alien  # para traduzir pacote .rpm -> .deb
    $ sudo alien datamodeler*
    $ sudo dpkg -i datamodeler*
    ```


# SQLDeveloper

1. Requirements
    - JDK 11

1. Download
    - https://www.oracle.com/tools/downloads/sqldev-downloads.html

1. Install from RPM  
    ```
    $sudo rpm -Uvh sqldeveloper-21.4.1*
    ```


1. Install from Others Plataforms

    ```
    $ sudo unzip sqldeveloper-* -d /opt
    $ sudo ln -sf /opt/sqldeveloper/sqldeveloper.sh /usr/local/bin/sqldeveloper
    ```

1. Novo conteúdo para `/opt/sqldeveloper/sqldeveloper.sh`
    ```
    #!/bin/bash
    /opt/sqldeveloper/sqldeveloper/bin/sqldeveloper $*
    ```

1. sqldeveloper.desktop
    ```
    # cat << EOF > /usr/share/applications/sqldeveloper.desktop
    [Desktop Entry]
    Name=Oracle SQL Developer
    Comment=SQL Developer from Oracle
    GenericName=SQL Tool
    Exec=/usr/local/bin/sqldeveloper
    Icon=/opt/sqldeveloper/icon.png
    Type=Application
    StartupNotify=true
    Categories=Utility;Oracle;Development;SQL;
    EOF
    ```
1. Uncheck `Show on startup`

# Oracle Data Integrator 11gR1 (11.1.1.9.0)


1. Requirements
    - [Java SE Development Kit 7u21](https://www.oracle.com/java/technologies/javase/javase7-archive-downloads.html)

1. Download
    - https://www.oracle.com/middleware/technologies/data-integrator-downloads.html

	Serão baixados os arquivos  
	- ofm_odi_generic_11.1.1.9.0_disk1_1of2.zip (2.0Gb)
	- ofm_odi_generic_11.1.1.9.0_disk1_2of2.zip (1.2Gb)


1. Instalação

    ```
    $ unzip ofm_odi_generic_11.1.1.9.0_disk1_1of2.zip
    $ unzip ofm_odi_generic_11.1.1.9.0_disk1_2of2.zip
    $ cd Disk1
    $ ./runInstaller -jreLoc /usr/lib/jvm/jdk1.7.0_21 -ignoreSysPrereqs 
    ```
# MySQL Workbench

1. Download
    - https://dev.mysql.com/downloads/workbench/

1. Install .rpm
    ```
    $ sudo yum install mysql-workbench-community*
    ```

1. Install .deb
    ```
    $ sudo dpkg -i  mysql-workbench-community*
    ```

# Pentaho

1. Requirements - OpenJDK 8
    - https://github.com/marcuswlima/learning/wiki/Developer-tools#open-jdk

1. Download

    - https://sourceforge.net/projects/pentaho/
      - Pentaho Server (pentaho-server-ce-*)
      - Pentaho Data Integrator (pdi-ce-*)
      - Pentaho Reporter Designer (prd-rd-*)
      - Pentaho Schema Workbench (psw-sw-*)


1. Instalation

    ```
    export PENTAHO_HOME=/opt/pentaho-9.3  >> /etc/profile
    export PENTAHO_JAVA_HOME=$JAVA_HOME   >> /etc/profile

    # mkdir $PENTAHO_HOME
    # unzip pentaho-server-ce-* -d $PENTAHO_HOME
    # unzip pdi-ce-* -d $PENTAHO_HOME
    # unzip prd-ce-* -d $PENTAHO_HOME
    # unzip psw-ce-* -d $PENTAHO_HOME
    ```

1. Configuring Memory
    - Xms - Memória mínima
    - Xmx - Memória máxima

    | Module | File  | Line
    | -- |    ---    |  :---:    |  
    | Server | $PENTAHO_HOME/pentaho-server/start-pentaho.sh|51
    | Data Integrator | $PENTAHO_HOME/data-integration/spoon.sh|250
    | Reporter Designer | $PENTAHO_HOME/report-designer/report-designer.sh|30 e 32
    | Schema Workbench | PENTAHO_HOME/schema-workbench/workbench.sh|62

1. Drivers Folders
 
    | Module | Folder  | 
    | -- |    ---    |  
    | Server | $PENTAHO_HOME/pentaho-server/tomcat/lib|
    | Data Integrator | $PENTAHO_HOME/data-integration/lib|
    | Reporter Designer | $PENTAHO_HOME/report-designer/lib/jdbc|
    | Schema Workbench | PENTAHO_HOME/schema-workbench/drivers|


1. Manutenções

    - data-integration/spoon.sh   
      - 60, BASEDIR=$PENTAHO_HOME/data-integration
      - 43, export SWT_GTK3=1

    - data-integration/set-pentaho-env.sh   
      - 80, _PENTAHO_JAVA="$_PENTAHO_JAVA_HOME

1. Launcher

    ```
    $ sudo ln -sf /opt/pentaho-9.3/data-integration/spoon.sh /usr/local/bin/spoon

    # cat << EOF > /usr/share/applications/spoon.desktop
    [Desktop Entry]
    Name=Pentaho Data Integration
    Comment=Pentaho Data Integration
    GenericName=SQL Tool
    Exec=/usr/local/bin/spoon
    Icon=/opt/pentaho-9.3/data-integration/spoon.png
    Type=Application
    StartupNotify=true
    Categories=Utility;Oracle;Development;SQL;
    EOF

    ```
# Haddop

1. Configuring hostname
    - `/etc/hostname`
    - `/etc/hosts`
1. Requirements - OpenJDK 11

    - https://github.com/marcuswlima/learning/wiki/Developer-tools#open-jdk

1. User
    1. Criar usuário
        ```
        # useradd <user> -m -s /bin/bash
        # passwd <user>
        ```
    1. Utilizar usuário em ambiente X

1. Download

    - https://hadoop.apache.org/releases.html
    - Binary download

1. Arquivo `~/.bashrc`
    ```
    export HDFS_NAMENODE_USER="${USER}" 
    export HADOOP_HOME="${HOME}/hadoop-3.3.5"
    export HADOOP_COMMON_HOME="${HADOOP_HOME}"
    export HADOOP_HDFS_HOME="${HADOOP_HOME}"
    export HADOOP_MAPRED_HOME="${HADOOP_HOME}"
    export HADOOP_YARN_HOME="${HADOOP_HOME}"
    export HADOOP_CONF_DIR="${HADOOP_HOME}/etc/hadoop"
    export HADOOP_COMMON_LIB_NATIVE_DIR="${HADOOP_HOME}/lib/native"
    export HADOOP_OPTS="$HADOOP_OPTS -XX:-PrintWarnings -Djava.library.path=${HADOOP_COMMON_LIB_NATIVE_DIR}"
    export LD_LIBRARY_PATH="${HADOOP_COMMON_LIB_NATIVE_DIR}"
    export JAVA_HOME="/usr/lib/jvm/java-11-openjdk-amd64/"
    export HDFS_DATANODE_USER="${HDFS_NAMENODE_USER}"
    export HDFS_SECONDARYNAMENODE_USER="${HDFS_NAMENODE_USER}"
    export YARN_RESOURCEMANAGER_USER="${HDFS_NAMENODE_USER}"
    export YARN_NODEMANAGER_USER="${HDFS_NAMENODE_USER}"
    export PATH="$PATH:${HADOOP_HOME}/sbin:${HADOOP_HOME}/bin:${JAVA_HOME}/bin"
    ```
    
1. Instalation
    ```
    # tar –xzvf ~/Downloads/hadoop-3.3.5.tar.gz -C ~
    ```
1. Configuring `Java`
    ```
    ~/hadoop-3.3.5/etc/hadoop/hadoop-env.sh 
    (line 54) export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64/
    (line 90) export HADOOP_OPTS="$HADOOP_OPTS -XX:-PrintWarnings -Djava.library.path=${HADOOP_COMMON_LIB_NATIVE_DIR}"
    ```

1. Configuring `ssh`
    ```
    ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
    cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
    chmod 0600 ~/.ssh/authorized_keys
    ```