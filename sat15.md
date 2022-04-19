<h1>Gestión de ejecución remota vía Red Hat Satellite</h1>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento de la gestión de ejecución remota vía Red Hat Satellite.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Identificación y administración de opciones de ejecución remota en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Pre-requisitos para utilizar ejecución remota en Red Hat Satellite. (Demostrativo)
<br>- Ejecución de comandos remotos vía comandos SSH. (Demostrativo)
<br>- Ejecución de comandos remotos vía comandos Ansible . (Demostrativo)
<br>- Ejecución de comandos remotos utilizando bash shell scripting. (Demostrativo)
<br>- Laboratorio: Crear repositorio personalizado con llave de contenido personalizada y plan de sincronizacion programado de canal base.
</p>
<p>
<strong>Laboratorios:</strong>
</p>
</p>

### Pre-requisitos para utilizar ejecución remota en Red Hat Satellite. (Demostrativo) 
Para poder utilizar el procedimiento de ejecución remota debemos haber creado un Host Group el cual nos permita utilizar tanto el Lifecycle, Content View, Activation Key, respectivos para poder hacer el registro vía script web por la opción de Host > Register Host.

Es recomendable utilizar el procedimiento de Registro de cliente utilizando el script web autogenerado por la opción Host > Register Host, ya que este a su vez internamente copia las llaves ssh del servidor satellite hacia los clientes, asi mismo realiza el procedimiento de registro en el portal de Insight y habilita el cliente insight-client.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1000.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1001.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1002.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1003.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1004.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1005.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1006.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1007.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1008.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1009.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1010.png?raw=true">

**NOTA: En el caso de utilizar otro procedimiento de registro de clientes considerar copiar las llaves ssh del servidor satellite hacia los clientes como indica la siguiente linea.**
```
[root@satellite ~]# ssh-copy-id -i ~foreman-proxy/.ssh/id_rsa_foreman_proxy.pub root@client01
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/usr/share/foreman-proxy/.ssh/id_rsa_foreman_proxy.pub"
The authenticity of host 'client01 (192.168.0.191)' can't be established.
ECDSA key fingerprint is SHA256:ofx/QmfXcWBaH9a9/7FxYP9ga7eerw0DzTLFso+IR9A.
ECDSA key fingerprint is MD5:17:47:6d:4f:39:ae:f9:30:10:76:6f:86:3c:1d:e3:1d.
Are you sure you want to continue connecting (yes/no)? yes
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
My custom ssh banner from Satellite!
root@client01's password:

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'root@client01'"
and check to make sure that only the key(s) you wanted were added.
```

### Ejecución de comandos remotos vía comandos SSH. (Demostrativo)

Para ir a las opciones de ejecución remota podemos utilizar la opción de **Hosts > Todos los hosts**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1011.png?raw=true">

Luego seleccionar el cliente respectivo y darle click sobre el **Nombre**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1012.png?raw=true">

Luego seleccionar la opción de **Programar trabajo remoto**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1013.png?raw=true">

Dentro de la siguiente casilla seleccionaremos:

* Categoría de trabajo: **Commands**
* Plantilla de trabajo: **Run Command - SSH Default**
* command: **df -h**

Darle click a botón **enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1014.png?raw=true">

Observar que la tarea haya finalizado de forma correcta con **100% Éxito**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1015.png?raw=true">

En la parte inferior sobre el nombre del cliente darle **click** al nombre en **host** para verlos detalles

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1016.png?raw=true">

Observar la salida correcta de la tarea ejecutada remotamente.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1017.png?raw=true">

Volvemos nuevamente a la opción de Programación de tareas remotas dentro de la siguiente casilla seleccionaremos:

* Categoría de trabajo: **Packages**
* Plantilla de trabajo: **Package Action - SSH Default**
* action: **install**
* package: **zsh**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1017-1.png?raw=true">

Observar que la tarea haya finalizado de forma correcta con **100% Éxito**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1017-2.png?raw=true">

En la parte inferior sobre el nombre del cliente darle **click** al nombre en **host** para verlos detalles

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1017-3.png?raw=true">

### Ejecución de comandos remotos vía comandos Ansible. (Demostrativo)

Volvemos nuevamente a la opción de Programación de tareas remotas dentro de la siguiente casilla seleccionaremos:

* Categoría de trabajo: **Ansible Commands**
* Plantilla de trabajo: **Run Command - Ansible Default**
* command: **lsblk -f**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1018.png?raw=true">

Observar que la tarea haya finalizado de forma correcta con **100% Éxito**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1019.png?raw=true">

En la parte inferior sobre el nombre del cliente darle **click** al nombre en **host** para verlos detalles

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1020.png?raw=true">

Volvemos nuevamente a la opción de Programación de tareas remotas dentro de la siguiente casilla seleccionaremos:

* Categoría de trabajo: **Ansible Packages**
* Plantilla de trabajo: **Package Action - Ansible Default**
* state: **present**
* name: **net-tools, bind-utils, sos, tree, vim**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1021.png?raw=true">

Observar que la tarea haya finalizado de forma correcta con **100% Éxito**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1022.png?raw=true">

Volvemos nuevamente a la opción de Programación de tareas remotas dentro de la siguiente casilla seleccionaremos:

* Categoría de trabajo: **Ansible Commands**
* Plantilla de trabajo: **Run Command - Ansible Default**
* command: **rpm -qa | grep -e net-tools -e bind-utils -e sos -e tree -e vim**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1023.png?raw=true">

Observar que la tarea haya finalizado de forma correcta con **100% Éxito**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1024.png?raw=true">

En la parte inferior sobre el nombre del cliente darle **click** al nombre en **host** para verlos detalles

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1025.png?raw=true">

### Ejecución de comandos remotos utilizando bash shell scripting. (Demostrativo)

Ir a las opciones de **job templates** utilizar la opción de **Hosts > Job templates**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1026.png?raw=true">

Dentro de la pagina **Plantillas de trabajo** seleccionar **Nueva plantilla de trabajo**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1027.png?raw=true">

En el tab **Plantilla** colocar la siguiente información:

* Plantilla de trabajo|Nombre: **Backup etc directory**

Descargar el siguiente script [ftp://192.168.10.124/bash/backup.sh](ftp://192.168.10.124/bash/backup.sh) a su estación cliente e inspeccionar.

* Dentro del **editor** colocar el contenido del **script backup.sh**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1028.png?raw=true">

En el tab **Empleo** seleccionar:

* Categoría de trabajo: Commands
* Provider Type: SSH

y darle click al botón **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1029.png?raw=true">

Volvemos nuevamente a la opción de Programación de tareas remotas dentro de la siguiente casilla seleccionaremos:

* Categoría de trabajo: **Commands**
* Plantilla de trabajo: **Backup etc directory**

y darle click al botón **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1030.png?raw=true">

Observar que la tarea haya finalizado de forma correcta con **100% Éxito**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1031.png?raw=true">

En la parte inferior sobre el nombre del cliente darle **click** al nombre en **host** para verlos detalles

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1032.png?raw=true">

Clonar la plantilla de trabajo **Backup etc directory**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1033.png?raw=true">

En la opción de Plantilla de Trabajo| Nombre indicar Backup etc directory User 1 luego darle click al botón enviar, con esto ya tenemos una copia de una plantilla de trabajo. 

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1034.png?raw=true">

Verificamos que se haya creado correctamente el **clon**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1034-1.png?raw=true">

Volvemos nuevamente a la opción de Programación de tareas remotas dentro de la siguiente casilla seleccionaremos:

* Categoría de trabajo: **Commands**
* Plantilla de trabajo: **Backup etc directory User 1**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1034-2.png?raw=true">

Observar que la tarea haya finalizado de forma correcta con **100% Éxito**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1034-3.png?raw=true">

En la parte inferior sobre el nombre del cliente darle **click** al nombre en **host** para verlos detalles

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1034-4.png?raw=true">

### Laboratorio