<h1>Gestión de ejecución remota con ansible vía Red Hat Satellite</h1>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento de la gestión de ejecución remota con ansible vía Red Hat Satellite.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Identificación y administración de opciones de ejecución remota con ansible en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Ejecución de comandos remotos vía ansible playbooks. (Demostrativo)
<br>- Ejecución de comandos remotos vía ansible roles. (Demostrativo)
<br>- Laboratorio: Ejecución de tareas remotas con ansible playbooks y ansible roles
</p>
<p>
<strong>Laboratorios:</strong>
</p>
</p>

## Ejecución de comandos remotos vía ansible playbooks. (Demostrativo) 

Descargar en el servidor cliente la siguiente plantilla de ansible playbook
```
# wget ftp://192.168.10.124/ansible/playbook-workshop.yml
```
Inspeccionar y discutir el contenido de la plantilla.

Para generar una plantilla de ansible playbook en Red Hat Satellite ir a **Hosts > Job templates**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1035.png?raw=true">

Luego seleccionar la opción de **Nueva plantilla de trabajo**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1036.png?raw=true">

Dentro del Tab Plantilla ingresar:

* Plantilla De Trabajo|Nombre: **Custom SSH Banner**
* En el editor: Copiar y pegar el **contenido** del **playbook-workshop.yml**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1037.png?raw=true">

Dentro del tab Entradas:

* Agregar entrada

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1038.png?raw=true">

Dentro del tab Entradas ingresar:

* Template Input|Name: **banner_var**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1039.png?raw=true">

Dentro del tab Empleo ingresar:

* Categoría de trabajo: **Ansible Playbook**
* Provider Type: **Ansible**

y darle **click** al botón **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1040.png?raw=true">

Seleccionar dentro de **Host > Todo los hosts** el cliente correspondiente y darle click al **nombre**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1041.png?raw=true">

Seleccionar la opción de **Programar trabajo remoto**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1042.png?raw=true">

En la opción de Programación de tareas remotas dentro de la siguiente casilla seleccionaremos:

* Categoría de trabajo: **Ansible Playbook**
* Plantilla de trabajo: **Custom SSH Banner**
* banner_var: **My custom ssh banner from Satellite!**

y dale click al botón **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1043.png?raw=true">

Observar que la tarea haya finalizado de forma correcta con **100% Éxito**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1044.png?raw=true">

En la parte inferior sobre el nombre del cliente darle **click** al nombre en **host** para verlos detalles

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1045.png?raw=true">

Volvemos a la opción de Programación de tareas remotas dentro de la siguiente casilla seleccionaremos:

* Categoría de trabajo: **Ansible Commands**
* Plantilla de trabajo: **Run Command - Ansible Default**
* command: **cat /etc/issue**

y darle **click** al botón **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1046.png?raw=true">

Observar que la tarea haya finalizado de forma correcta con **100% Éxito**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1047.png?raw=true">

En la parte inferior sobre el nombre del cliente darle **click** al nombre en **host** para verlos detalles

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1048.png?raw=true">

Simular un logeo y validar que podamos visualizar el banner correspondiente en el cliente ejecutando:
```
# ssh root@client01
# cat /etc/issue
My custom ssh banner from Satellite!
# cat /etc/ssh/sshd_config | grep Banner
Banner /etc/issue
```
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1049.png?raw=true">

## Ejecución de comandos remotos vía ansible roles. (Demostrativo)

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1050.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1051.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1052.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1053.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1054.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1055.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1056.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1057.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1058.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1059.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1060.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1061.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1062.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1063.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1064.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1065.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1066.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1067.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1068.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1069.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1070.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1071.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1072.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1073.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1074.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1075.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1076.png?raw=true">

### Laboratorio