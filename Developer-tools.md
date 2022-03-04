# Java SE Development Kit 11.0.14

**Download**

- https://www.oracle.com/java/technologies/downloads/#java11

**Instalação**

```
### rpm 
$ sudo rpm -ivh jdk-11.0*

export JAVA_HOME=/usr/java/jdk-11.0.14/ >> /etc/profile

### apt
$ sudo dpkg -i jdk-11.0*
$ sudo ln -s /usr/lib/jvm/jdk-11/bin/java /usr/bin/java
$ sudo ln -s /usr/lib/jvm/jdk-11/bin/javac /usr/bin/javac

export JAVA_HOME=/usr/lib/jvm/jdk-11 >> /etc/profile

```

# VSCode

```
## Adding repository
$ sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
$ sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'

## Update cache and install
$ yum check-update
$ sudo yum install code
```

# PyCharm

**Download**

- https://www.jetbrains.com/pycharm/download/#section=linux

**Install**
```
$ sudo tar -xvzf pycharm-community-2021.3.2.tar.gz -C /opt
```

**pycharm.desktop**
```
# cat << EOF > /usr/share/applications/pycharm.desktop
  [Desktop Entry]
  Name=PyCharm
  Comment=PyCharm 2121.3.2 (Community Edition)
  GenericName=Python Tool
  Exec=/usr/local/bin/pycharm
  Icon=/opt/pycharm-community-2021.3.2/bin/pycharm.png
  Type=Application
  StartupNotify=true
EOF

$ sudo ln -sf /opt/pycharm-community-2021.3.2/bin/pycharm.sh /usr/local/bin/pycharm

```