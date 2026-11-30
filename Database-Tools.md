# SQLcl

## Requires
- [Java 11](Developer-tools#oracle-java) or above


## Download

```bash
## Download
cd ~/Downloads
wget https://download.oracle.com/otn_software/java/sqldeveloper/sqlcl-latest.zip
```


## Install

```bash
## Instalação
sudo unzip ~/Downloads/sqlcl-latest.zip -d /opt

## Ícone
sudo cp ~/Developer/github/learning.wiki/arquivos/sqlcl.jpg /opt/sqlcl/

## Privilégios
sudo chmod -R a+rX /opt/sqlcl
```

## `/etc/profile.d/sqlcl.sh` (environment)

### Criar arquivo
```bash
sudo vim /etc/profile.d/sqlcl.sh
```

### Conteúdo
```bash
#!/bin/bash
export SQLCL_HOME=/opt/sqlcl
export LIB_DIR=$SQLCL_HOME/lib
export CLASSPATH=$LIB_DIR/*
export MAIN_CLASS=oracle.dbtools.raptor.scriptrunner.cmdline.SqlCli
export SQLPATH=
```

### Tornar Executável
```bash
sudo chmod +x /etc/profile.d/sqlcl.sh
```

### Efetivar
```bash
source /etc/profile.d/sqlcl.sh
```


## `/usr/local/bin/sql` (wrapper)

### Criar arquivo
```bash
## Criando arquivo
sudo vim /usr/local/bin/sql
```

### Conteúdo
```bash
#!/bin/bash
/opt/sqlcl/bin/sql "$@"
```

### Tornar Executável
```bash
sudo chmod a+x /usr/local/bin/sql
```

## `sqlcl.desktop`

```bash
## Criar arquivo
sudo vim /usr/share/applications/sqlcl.desktop
```

```ini
[Desktop Entry]
Name=Oracle SQLcl
Exec=/usr/local/bin/sql /nolog
Terminal=true
Icon=/opt/sqlcl/sqlcl.jpg
Type=Application
```

```bash
## Posicionar arquivo no Desktop
cp /usr/share/applications/sqlcl.desktop ~/Desktop
## Privilégios de execução
chmod +x ~/Desktop/sqlcl.desktop
```

## Conexões

```text
CONNMGR add -folder dw
CONNMGR add -folder dw/producao
CONNMGR add -folder dw/homologacao
CONNMGR add -folder dw/desenv
CONNMGR add -folder transacional
CONNMGR add -folder transacional/producao
CONNMGR add -folder transacional/desenv

CONNMGR import $M_TJPA_MARCUS/OracleSQLDeveloper/connections.json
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
```

# DataModeler

1. Requirements
    - JDK 11

1. Download
    - https://www.oracle.com/tools/downloads/sql-data-modeler-downloads.html

1. Install .rpm

    ```bash
    sudo rpm -Uvh datamodeler-21.4.1*
    ```

1. Install .deb

    ```bash
    sudo apt-get update
    sudo apt-get upgrade
    sudo apt-get install alien  # para traduzir pacote .rpm -> .deb
    sudo alien datamodeler*
    sudo dpkg -i datamodeler*.deb
    ```

# SQLDeveloper

1. Requirements
    - JDK 11

1. Download
    - https://www.oracle.com/tools/downloads/sqldev-downloads.html

1. Install from RPM

    ```bash
    sudo rpm -Uvh sqldeveloper-21.4.1*
    ```

1. Install from other platforms

    ```bash
    sudo unzip sqldeveloper-* -d /opt
    sudo ln -sf /opt/sqldeveloper/sqldeveloper.sh /usr/local/bin/sqldeveloper
    ```

1. Novo conteúdo para `/opt/sqldeveloper/sqldeveloper.sh`

    ```bash
    #!/bin/bash
    /opt/sqldeveloper/sqldeveloper/bin/sqldeveloper "$@"
    ```

1. `sqldeveloper.desktop`

    ```bash
    sudo tee /usr/share/applications/sqldeveloper.desktop > /dev/null << 'EOF'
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

1. Desmarcar `Show on startup`

# Oracle Data Integrator 11gR1 (11.1.1.9.0)

1. Requirements
    - [Java SE Development Kit 7u21](https://www.oracle.com/java/technologies/javase/javase7-archive-downloads.html)

1. Download
    - https://www.oracle.com/middleware/technologies/data-integrator-downloads.html

    Serão baixados os arquivos:
    - `ofm_odi_generic_11.1.1.9.0_disk1_1of2.zip` (2.0 GB)
    - `ofm_odi_generic_11.1.1.9.0_disk1_2of2.zip` (1.2 GB)

1. Instalação

    ```bash
    unzip ofm_odi_generic_11.1.1.9.0_disk1_1of2.zip
    unzip ofm_odi_generic_11.1.1.9.0_disk1_2of2.zip
    cd Disk1
    ./runInstaller -jreLoc /usr/lib/jvm/jdk1.7.0_21 -ignoreSysPrereqs
    ```

# MySQL Workbench

1. Download
    - https://dev.mysql.com/downloads/workbench/

1. Install .rpm

    ```bash
    sudo yum install mysql-workbench-community*
    ```

1. Install .deb

    ```bash
    sudo dpkg -i mysql-workbench-community*
    ```

# Pentaho

1. Requirements - OpenJDK 8
    - [Open JDK](Developer-tools#open-jdk)

1. Download
    - https://sourceforge.net/projects/pentaho/
      - Pentaho Server (`pentaho-server-ce-*`)
      - Pentaho Data Integration (`pdi-ce-*`)
      - Pentaho Report Designer (`prd-ce-*`)
      - Pentaho Schema Workbench (`psw-ce-*`)

1. Instalação

    ```bash
    ## variáveis de ambiente
    sudo tee /etc/profile.d/pentaho.sh > /dev/null << 'EOF'
    export PENTAHO_HOME=/opt/pentaho-9.3
    export PENTAHO_JAVA_HOME=$JAVA_HOME
    EOF
    source /etc/profile.d/pentaho.sh

    ## descompactar módulos
    sudo mkdir -p $PENTAHO_HOME
    sudo unzip pentaho-server-ce-* -d $PENTAHO_HOME
    sudo unzip pdi-ce-* -d $PENTAHO_HOME
    sudo unzip prd-ce-* -d $PENTAHO_HOME
    sudo unzip psw-ce-* -d $PENTAHO_HOME
    ```

1. Configurando memória
    - `Xms` - memória mínima
    - `Xmx` - memória máxima

    | Módulo | Arquivo | Linha |
    | --- | --- | :---: |
    | Server | `$PENTAHO_HOME/pentaho-server/start-pentaho.sh` | 51 |
    | Data Integration | `$PENTAHO_HOME/data-integration/spoon.sh` | 250 |
    | Report Designer | `$PENTAHO_HOME/report-designer/report-designer.sh` | 30 e 32 |
    | Schema Workbench | `$PENTAHO_HOME/schema-workbench/workbench.sh` | 62 |

1. Pastas de drivers

    | Módulo | Pasta |
    | --- | --- |
    | Server | `$PENTAHO_HOME/pentaho-server/tomcat/lib` |
    | Data Integration | `$PENTAHO_HOME/data-integration/lib` |
    | Report Designer | `$PENTAHO_HOME/report-designer/lib/jdbc` |
    | Schema Workbench | `$PENTAHO_HOME/schema-workbench/drivers` |

1. Manutenções
    - `data-integration/spoon.sh`
      - linha 60: `BASEDIR=$PENTAHO_HOME/data-integration`
      - linha 43: `export SWT_GTK3=1`
    - `data-integration/set-pentaho-env.sh`
      - linha 80: `_PENTAHO_JAVA="$_PENTAHO_JAVA_HOME`

1. Launcher

    ```bash
    sudo ln -sf /opt/pentaho-9.3/data-integration/spoon.sh /usr/local/bin/spoon

    sudo tee /usr/share/applications/spoon.desktop > /dev/null << 'EOF'
    [Desktop Entry]
    Name=Pentaho Data Integration
    Comment=Pentaho Data Integration
    GenericName=ETL Tool
    Exec=/usr/local/bin/spoon
    Icon=/opt/pentaho-9.3/data-integration/spoon.png
    Type=Application
    StartupNotify=true
    Categories=Utility;Development;
    EOF
    ```

# Hadoop

1. Configurando hostname
    - `/etc/hostname`
    - `/etc/hosts`

1. Requirements - OpenJDK 11
    - [Open JDK](Developer-tools#open-jdk)

1. Usuário
    1. Criar usuário

        ```bash
        sudo useradd <user> -m -s /bin/bash
        sudo passwd <user>
        ```

    1. Utilizar o usuário em ambiente X

1. Download
    - https://hadoop.apache.org/releases.html
    - Binary download

1. Arquivo `~/.bashrc`

    ```bash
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

1. Instalação

    ```bash
    tar -xzvf ~/Downloads/hadoop-3.3.5.tar.gz -C ~
    ```

1. Configurando `Java` em `~/hadoop-3.3.5/etc/hadoop/hadoop-env.sh`

    ```bash
    # linha 54
    export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64/
    # linha 90
    export HADOOP_OPTS="$HADOOP_OPTS -XX:-PrintWarnings -Djava.library.path=${HADOOP_COMMON_LIB_NATIVE_DIR}"
    ```

1. Configurando `ssh`

    ```bash
    ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
    cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
    chmod 0600 ~/.ssh/authorized_keys
    ```
