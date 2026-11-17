# Java

## Open JDK

- https://openjdk.java.net/

```bash
### yum
$ su -c "yum install java-1.8.0-openjdk-devel"

### apt
$ sudo apt-get install openjdk-8-jdk
```

## Oracle Java


- https://www.oracle.com/java/technologies/downloads/

```bash
### rpm 
$ sudo rpm -ivh jdk-11.0*

### apt
$ sudo dpkg -i jdk*
```

## `update-alternatives` 

```bash
$ sudo update-alternatives --install /usr/bin/java java /usr/lib/jvm/jdk-11/bin/java 2
$ sudo update-alternatives --install /usr/bin/javac java /usr/lib/jvm/jdk-11/bin/javac 2
$ sudo update-alternatives --config java -- option 2
```

$ sudo update-alternatives --install /usr/bin/java java jdk-17.0.2 20


## `JAVA_HOME` em `~/.bash_profile`

```bash
export JAVA_HOME=/usr/lib/jvm/jdk-17.0.16-oracle-x64
export PATH=$JAVA_HOME/bin:$PATH
```

# PowerShell

## Instalação

```bash
## Obter Chave pública da Microsoft
$ sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc

## Criar repositório local da Microsoft
$ curl https://packages.microsoft.com/config/rhel/7/prod.repo | sudo tee /etc/yum.repos.d/microsoft.repo

## Atualizar metadados dos repositórios
$ sudo dnf makecache

##Instalar
$ sudo dnf install powershell

## Icon
$ sudo cp ~/Developer/github/learning.wiki/arquivos/powershell.svg /opt/microsoft/powershell/
```

## `powershell.desktop`

```bash
[Desktop Entry]
Name=PowerShell
Comment=Abrir o PowerShell no Fedora
Exec=pwsh
Icon=/opt/microsoft/powershell/powershell.svg
Terminal=true
Type=Application
Categories=Development;Utility;
```

```bash
$ sudo vim /usr/share/applications/powershell.desktop
$ sudo cp /usr/share/applications/powershell.desktop ~/Desktop
$ sudo chmod +x ~/Desktop/powershell.desktop
```

# remmina

## Instalação

```bash
$ sudo dnf install remmina remmina-plugins-rdp
```

## `remmina.desktop`

```
[Desktop Entry]
Version=1.0
Name=Remmina
GenericName=Cliente de Área de Trabalho Remota
Comment=Conectar a desktops remotos via RDP, VNC, SSH e mais
Exec=remmina
Icon=org.remmina.Remmina
Terminal=false
Type=Application
Categories=Network;RemoteAccess;
StartupNotify=true
```


# VSCode

```bash
## Obter Chave pública da Microsoft
$ sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc

## Criar repositório local da Microsoft
$ sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'

## Update cache and install
$ yum check-update
$ sudo yum install code
```

# Extensions
- Oracle
- markdownlint
- PlantUML
- Fabric Studio
- Power Bi Studio


# PyCharm

**Download**

- https://www.jetbrains.com/pycharm/download/#section=linux

**Install**
```
$ sudo tar -xvzf pycharm-community-2021.3.2.tar.gz -C /opt
```

**pycharm.desktop**
```bash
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


# Eclipse IDE for Java Developers

**Download(packages)**

- https://www.eclipse.org/downloads/packages/

**Install**
```bash
$ sudo tar -xzvf eclipse-java-2021-12-R-linux-gtk-x86_64.tar.gz -C /opt/
$ sudo mv /opt/eclipse /opt/eclipse-java
```
**Linking the Eclipse executable**
```bash
$ sudo ln -sf /opt/eclipse-java/eclipse /usr/bin/eclipse-java
```
**eclipse-java.desktop**
```bash (root)
$ cat << EOF > /usr/share/applications/eclipse-java.desktop
[Desktop Entry]
Encoding=UTF-8
Name=Eclipse IDE Java
Comment=Eclipse IDE for Java Developers
Exec=/usr/bin/eclipse-java
Icon=/opt/eclipse-java/icon.xpm
Categories=Application;Development;Java;IDE
Type=Application
Terminal=0
EOF
```


# Eclipse IDE for C++ Developers

**Download(packages)**

- https://www.eclipse.org/downloads/packages/

**Install**
```bash
$ sudo tar -xzvf eclipse-cpp-2021-12-R-linux-gtk-x86_64.tar.gz -C /opt/
$ sudo mv /opt/eclipse /opt/eclipse-cpp
```
**Linking the Eclipse executable**
```bash
$ sudo ln -sf /opt/eclipse-cpp/eclipse /usr/bin/eclipse-cpp
```
**eclipse-cpp.desktop**
```bash

$ sudo cp ~/Developer/github/learning.wiki/arquivos/eclipse-c++.png /opt/eclipse-cpp/

$ cat << EOF > /usr/share/applications/eclipse-cpp.desktop
[Desktop Entry]
Encoding=UTF-8
Name=Eclipse c++
Comment=Eclipse IDE for c++ Developers
Exec=/usr/bin/eclipse-cpp
Icon=/opt/eclipse-cpp/eclipse-c++.png
Categories=Application;Development;Java;IDE
Type=Application
Terminal=0
EOF
```

# c++

**MySQL Connector**
```bash
$ sudo apt install libmsqlcppconn-dev
```

