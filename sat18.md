<h1>Gestión de Red Hat Insights</h1>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento de la gestión de Red Hat Insights vía Red Hat Satellite.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Administración de Red Hat Insights en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Requerimientos de clientes para trabajar con Red Hat Insights. (Demostrativo)
<br>- Administración de Red Hat Insights vía Red Hat Satellite . (Demostrativo)
</p>
<p>
<strong>Laboratorios:</strong>
</p>
</p>

## Requerimientos de clientes para trabajar con Red Hat Insights. (Demostrativo) 

Crear o validar que se cuente con un ambiente de ciclo de vida definido para la administración del recurso de cliente Red Hat Enterprise Linux

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1800.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1801.png?raw=true">

Crear una vista de contenido donde se cuenta con todos los repositorios a utilizar por el cliente, en el siguiente ejemplo se preparara una vista de contenido para los clientes Red Hat Enterprise Linux 7, entrando a **Contenido > Content Views**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1803.png?raw=true">

En la lista de recursos de **vistas de contenido** seleccionar **CV_PROD_RHEL7** 

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1804.png?raw=true">

Dentro del recurso darle la opción **Copy Content View** para copiarlo.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1805.png?raw=true">

En la opción de **New Name** ingresar: **CV_PROD_RHEL7_USER_1** y darle click al botón **Create**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1806.png?raw=true">

Validar en la seccion de **Yum Content** que estén 3 repositorios de **Red Hat Enterprise Linux 7 Server**, **Red Hat Insights 3 for RHEL 7 Server**, **Red Hat Satellite Tools 6.10 for RHEL7 Server** y darle click al boton de la parte superior derecha **Publish New Version**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1807.png?raw=true">

En la pagina de **Publish New Version** darle click en **Guardar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1808.png?raw=true">

Validar que la barra de progreso empiece funcionar.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1809.png?raw=true">

Cuando este disponible darle click a la acción de **Promote**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1810.png?raw=true">

Seleccionar el ambiente correspondiente en este caso **Produccion1** y dar click al botón **Promote Version**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1811.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1812.png?raw=true">

Validar que en la seccion de **Environments** este disponible el ambiente **Library y Produccion1**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1813.png?raw=true">

Crear una nueva llave de activación ingresando a **Contenido > Activation Keys**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1814.png?raw=true">

Seleccionar la llave de activación **AK_PROD_RHEL7** y darle **click**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1815.png?raw=true">

En la pantalla de **Details** seleccionar en la parte superior derecha la opción **Copy Activation Key**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1816.png?raw=true">

En la opción de **New Name** ingresar: **AK_PROD_RHEL7_USER_1** y darle click al boton **Create**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1817.png?raw=true">

Verificar que la opción de **Release Version**: indique **7Server**, el ambiente **Produccion1** y el **Content View CV_PROD_RHEL7_USER_1**. 
Nota: En el caso de utilizar otro USER colocarle su valor respectivo.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1818.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1819.png?raw=true">

En la opción de Suscripciones verificar que **Auto-Attach** este en **si**, y seleccionar una suscripción de **Red Hat Cloud Infraestructure, Self-Support**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1820.png?raw=true">

En la opción de **Repository Sets**, verificar que tengamos habilitados los repositorios configurados en el Content View anterior con el estado de Enabled(overridden).

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1821.png?raw=true">

Verificar que nuestra llave de activación se encuentre disponible.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1822.png?raw=true">

Crear un Grupo de host ingresando a la opción **Configurar > Grupo de host**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1823.png?raw=true">

Seleccionar el Grupo de host: **HG_PROD_RHEL7** y seleccionar de Acciones la opción de **Clonar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1824.png?raw=true">

Ingresar el nombre HG_PROD_RHEL7_USER_1, verificar que las opciones indicadas estén seleccionadas.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1825.png?raw=true">

En la opción de **Llaves de Activación** reemplazar por:**AK_PROD_RHEL7_USER_1** y darle click al botón Enviar.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1826.png?raw=true">

Seleccionar la opción de **Host > Register Host**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1827.png?raw=true">

En la pagina de Register host seleccionar:

* Organización: **OpenNova**
* Location: **Lima**
* Grupo de hosts: **HG_PROD_RHEL7_USER_1**
* Sistema Operativo: **RedHat7**
* Capsule Inteligente: **satellite.opennova.pe**

Seleccionar el **check** de insecure y darle click al botón **generar**.

En **Registration command**, copiar el comando generado.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1828.png?raw=true">

Dentro del sistema operativo Red Hat Enterprise Linux 7 copiar la llave generada para proceder al registro, habilitación de ejecución remota y registro en Red Hat Insights.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1829.png?raw=true">

Verificar que el cliente node0X.opennova.pe se encuentre debidamente registrado y subscrito.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1830.png?raw=true">


## Administración de Red Hat Insights vía Red Hat Satellite. (Demostrativo)

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1831.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1832.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1833.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1833-1.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1833-2.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1833-3.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1834.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1835.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1836.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1837.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1838.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1839.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1840.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1841.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1842.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1843.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1844.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1845.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1846.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1847.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1848.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1849.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1850.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1851.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1852.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1853.png?raw=true">


### Laboratorio
1. Con el contenido de ftp://192.168.10.124/ansible/playbook-workshop.yml crear una plantilla que contenga la siguiente información:
**Pista:**
Dentro del Tab Plantilla ingresar:

* Plantilla De Trabajo|Nombre: **Custom SSH Banner User X**
* En el editor: Copiar y pegar el **contenido** del **playbook-workshop.yml**

Dentro del tab Entradas:

* Agregar entrada

Dentro del tab Entradas ingresar:

* Template Input|Name: **banner_var**

Dentro del tab Empleo ingresar:

* Categoría de trabajo: **Ansible Playbook**
* Provider Type: **Ansible**

2. Ejecutar la plantilla ansible en el cliente asignado y verificar que el banner ssh este correctamente configurado.

3. Importar el rol motd_X dentro de Red Hat Satellite, el cual deberá contener una variable con la siguiente información:
**Pista:**
En la seccion de **Ansible Variable Details** ingresar la siguiente información:

* Clave De Busqueda|Clave: **new_var**
* Ansible Role: **motd_X**

En la seccion de Comportamiento predeterminado ingresar la siguiente información:
* Clave De Busqueda|Anular: **darle click a la casilla para activar.**
* Parameter Type: **cadena**
* Valor Predeterminado: **Bienvenido al Workshop Red Hat Satellite! creado por User X**

y darle click al botón **enviar**.

4. Editar el cliente asignado y seleccionar solamente su rol motd_X y ejecutar el rol respectivo.

5. Validar vía ejecución remota y terminal que el archivo /etc/motd contenga el valor de: **Bienvenido al Workshop Red Hat Satellite! creado por User X**