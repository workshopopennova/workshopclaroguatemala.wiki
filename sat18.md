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

Para revisar la configuración de integración con Red Hat Insights ingresar a Configurar > **Inventory Upload**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1831.png?raw=true">

En la parte superior derecha podrá controlar las opciones de como queremos que se carguen los clientes registrados que tengan el cliente insight-client instalados y configurados. También encontraremos un boton para **Restart** que recargara la información de inventario actual e indicara si el servicio se puede contactar hacia el portal de insights publico.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1832.png?raw=true">

También encontraremos la opción de **Configure Cloud Connector** que es el pre-requisito para poder integrarnos al portal de Insights Publico, este nos permitirá posteriormente poder ejecutar remediaciones sugeridas por Insights.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1833.png?raw=true">

Esta es una salida satisfactoria de la ejecución del **Configure Cloud Connector**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1833-1.png?raw=true">

El cual es un playbook de ansible que esta habilitado en la solución de Red Hat Satellite para facilitar el procedimiento de integración. 
**Nota:** estas opciones son solo para visualizar no ejecutar.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1833-2.png?raw=true">

Una vez configurar el **Cloud Connector** lo podremos visualizar desde el **portal publico de Red Hat Insights** en la seccion de **Sources**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1833-3.png?raw=true">

El siguiente boton de configuración sincroniza el inventario de insight hacia nuestro servidor Satellite. Solo se mostraran recomendaciones en los equipos afectados.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1834.png?raw=true">

Luego podemos ir al panel de Insights desde, **Configurar > Insights**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1835.png?raw=true">

Ahi podremos encontrar opciones de **Sincronización automática**, **Sincronización de recomendaciones** y se visualizara el **Riesgo de la recomendación** y si existe o no **remediación por ansible**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1836.png?raw=true">

También podremos encontrar en la lista nuestro equipo registrado en los pasos anteriores, **ubicar** los equipos de nombre **node0X.opennova.pe**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1837.png?raw=true">

Dentro del portal de **Red Hat Insights publico** darle click a la opción de **Red Hat Enterprise Linux**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1838.png?raw=true">

Nos mostrara un **Dashboard** de las diferentes opciones que podemos manejar y un **estado del uso**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1839.png?raw=true">

Dentro de la opción **Inventory** podremos encontrar los **node0X.opennova.pe** registrados en el paso anterior

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1840.png?raw=true">

Podremos consultar su **Información General**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1841.png?raw=true">

Podremos consultar sus **Advertencias o Avisos**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1842.png?raw=true">

En los cuales encontraremos una que hace mención a **Decreased security: OpenSSH Ciphers and MACs settings**. Dentro de su detalle encontraremos información relevante de configuración y saber si esta sugerencia cuenta o no con un despliegue vía ansible.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1843.png?raw=true">

Podremos consulta sus **Vulnerabilidades**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1844.png?raw=true">

Podremos consulta su **Politica de cumplimiento**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1845.png?raw=true">

Podremos consulta sus **Parches**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1846.png?raw=true">

Luego nos dirigimos al cliente node01.opennova.pe y consultamos las versiones actuales de openssh y la configuracion de su archivo principal, con los siguientes comandos:

```
# yum list installed | grep openssh
# rpm -qa | grep ^openssh
# cat /etc/ssh/sshd_config | grep -e ^Ciphers -e ^MACs
```

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1847.png?raw=true">

Dentro de la pagina **Red Hat Insights** en **Red Hat Satellite** seleccionamos la casilla en **node01.opennova.pe** que indique **Decreased security: OpenSSH Ciphers and MACs settings**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1848.png?raw=true">

En el resumen de la remediación darle click al boton **Remediate**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1849.png?raw=true">

Nos redireccionara a la **pagina de ejecución remota** la cual se configurara de manera **automática**, inspeccionamos los parámetros y le damos **click ** al boton **Enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1850.png?raw=true">

Esperamos hasta que la tarea finalize

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1851.png?raw=true">

Inspeccionamos la salida de la ejecución, y validamos que hay cambios realizados.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1852.png?raw=true">

Luego regresamos al cliente y volvemos a ejecutar los comandos de consulta, en esta oportunidad podremos ver que hay una nueva version de openssh y parámetros configurados en Ciphers y MACs dentro del archivo sshd_config.

```
# yum list installed | grep openssh
# rpm -qa | grep ^openssh
# cat /etc/ssh/sshd_config | grep -e ^Ciphers -e ^MACs
```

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