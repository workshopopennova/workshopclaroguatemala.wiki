<h1>Gestión de Aprovisionamiento</h1>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat100.png?raw=true"></p>
<p>
<strong>Meta:</strong>
<br>- Entendimiento de la gestión de políticas de seguridad Openscap vía Red Hat Satellite.
</p>
<p>
<strong>Objetivos:</strong>
<br>- Identificación y administración de cumplimiento de políticas Openscap en Red Hat Satellite (Demostración)
</p>
<p>
<strong>Secciones:</strong>
<br>- Gestión de políticas de seguridad completas Openscap en Red Hat Satellite. (Demostrativo)
<br>- Gestión de políticas personalizadas Openscap en Red Hat Satellite. (Demostrativo)
</p>
<p>
<strong>Laboratorios:</strong>
</p>
</p>

## Aprovisionamiento por Red Hat Satellite. (Teoria)
El aprovisionamiento es un proceso que comienza con una máquina física o virtual y finaliza con un sistema operativo completamente configurado y listo para usar. Con Red Hat Satellite, puede definir y automatizar el aprovisionamiento detallado para una gran cantidad de hosts.

Hay muchos métodos de aprovisionamiento. Por ejemplo, puede usar el Capsule integrado de Satellite Server o un Capsule Server externo para aprovisionar hosts bare metal utilizando métodos basados ​​en PXE y no basados ​​en PXE. También puede aprovisionar instancias en la nube de proveedores específicos a través de sus API. Estos métodos de aprovisionamiento son parte del ciclo de vida de la aplicación Red Hat Satellite para crear, administrar y actualizar hosts.


Para ver las políticas cargadas ir a **Hosts > SCAP contents**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1900.png?raw=true">

Podrá visualizar **políticas de seguridad** en contenido **scap** para **Red Hat Enterprise Linux 6,7 y 8**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1901.png?raw=true">

Para configurar políticas de seguridad ir a **Hosts > Policies**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1902.png?raw=true">

En la pagina de **Políticas de cumplimiento** darle **click** a **Nueva politica**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1903.png?raw=true">

En **Opciones de implementacion**, seleccionar **Ansible** y darle **siguiente**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1904.png?raw=true">

En Atributos de politicas ingresar:

* Name: **OpenSCAP-Policy01**
* Description: **Politica de seguridad RHEL7**

darle **click** al boton **siguiente**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1905.png?raw=true">

En **SCAP Content**, seleccionar:

* Contenido de SCAP: **Red Hat rhel7 default content**
* Perfil XCCDF: **CIS Red Hat Enterprise Linux 7 Benchmark for level 2 - Server**
* Personalizando archivo: **Dejar por defecto** en Elegir archivo de personalizacion.

darle **click** al boton **siguiente**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1906.png?raw=true">

En **Schedule**, seleccionar:

* Period: **Weekly**
* Weekday: **Friday**

darle **click** al boton **siguiente**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1907.png?raw=true">

En **Locations**, seleccionar: **Lima**

darle **click** al boton **siguiente**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1908.png?raw=true">

En **Organizations**, seleccionar: **OpenNova**

darle **click** al boton **siguiente**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1909.png?raw=true">

En **Grupo de host**, seleccionar: **HG_PROD_RHEL7_USER_1**

darle **click** al boton **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1912.png?raw=true">

Visualizar que tengamos la politica de cumplimiento configurada como se indica.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1913.png?raw=true">

Validar que en content host tengamos registrado el cliente **node0X.opennova.pe** como se indica.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1914.png?raw=true">

Ir a **Configurar > Grupo de hosts**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1915.png?raw=true">

Seleccionar y dar click al Grupo de host: **HG_PROD_RHEL7_USER_1**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1916.png?raw=true">

Validar que la opción de **OpenSCAP Capsule** indique: **satellite.opennova.pe**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1917.png?raw=true">

Validar que el **Ansible Roles**: **theforeman.foreman_scap_content** este en la columna de **Assigned Ansible Roles**

darle **click** al boton **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1918.png?raw=true">

En la pagina de **Grupo de hosts**, seleccionar en las acciones de **HG_PROD_RHEL7_USER_1** la opción de **Run all Ansible roles**, el cual configurara el cliente con la politica creada para luego poder ejecutar revisiones de cumplimiento.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1919.png?raw=true">

Validar que la tarea Run Ansible roles finalice de manera Exitosa

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1920.png?raw=true">

Revisar la salida de la tarea y validar que hay tareas en estado ok y changed.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1921.png?raw=true">

Dentro del sistema operativo cliente node0X.opennova.pe, validar los siguientes comandos:

```
# yum repolist
# cat /etc/cron.d/foreman_scap_client_cron
# cat /etc/foreman_scap_client/config.yaml
```

Verificar que tengamos cargada la politica con id 1 como indica la imagen.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1922.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1923.png?raw=true">

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1924.png?raw=true">

Ir a **Hosts > Todos los hosts**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1925.png?raw=true">

Seleccionar **node0X.opennova.pe** dándole click sobre el **nombre**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1926.png?raw=true">

Seleccionar **Programar trabajo remoto**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1927.png?raw=true">

En las opciones de trabajo remoto seleccionar:

* Categoría de trabajo: **OpenSCAP**
* Plantilla de trabajo: **Run OpenSCAP scans**

darle **click** al boton **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1928.png?raw=true">

Validar que la tarea **Run scan for all OpenSCAP policies on host** termine de manera **Exitosa**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1929.png?raw=true">

**Validar que el Estado de la salida final sea el código 0**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1930.png?raw=true">

Para revisar el informe generado ir a **Hosts > Informes**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1931.png?raw=true">

Seleccionamos el equipo **node0X.opennova.pe** y darle **click** en **Informe completo**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1932.png?raw=true">

Revisar el informe de cumplimiento OpenScap

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1933.PNG?raw=true">

Revisar la seccion de **Compliance and Scoring** donde indica que hay **127 passed** y **129 failed**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1934.png?raw=true">

Visualizar algunas secciones en **estado fail**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1935.png?raw=true">

Visualizar algunas secciones en **estado pass**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1936.png?raw=true">


Inspeccionar la tarea de **Install AIDE**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1937.png?raw=true">

Dentro del contenido de **Install AIDE**, revisar las **opciones de corrección manual**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1938.png?raw=true">

Revisar las opciones de **corrección vía ansible**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1939.png?raw=true">

Procedemos a importar una plantilla ansible de remediación del perfil creado, ir a **Hosts > Job templates**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1940.png?raw=true">

En la pagina de Plantillas de trabajo darle click al boton **Importar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1941.png?raw=true">

Seleccionar la plantilla a importar y darle click al boton **enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1942.png?raw=true">

Validar que tengamos la plantilla de trabajo **rhel7-playbook-cis**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1943.png?raw=true">

Ir a la pagina de ejecución remota y seleccionar:

* Categoría de trabajo: Ansible Playbook
* Plantilla de trabajo: rhel7-playbook-cis

y darle **click** al boton **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1944.png?raw=true">

Validar que la tarea rhel7-playbook-cis haya terminado de forma Exitosa.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1945.png?raw=true">

Inspeccionar la salida del playbook para visualizar la cantidad de cambios de tipo OK, CHANGED y SKIPPED

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1946.png?raw=true">

Generar un nuevo reporte de cumplimiento en la pagina de ejecución remota seleccionando:

* Categoría de trabajo: OpenSCAP
* Plantilla de trabajo: Run OpenSCAP scans

y darle **click** al boton **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1947.png?raw=true">

Validar que la tarea finalice de manera Exitosa.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1948.PNG?raw=true">

En la pagina de **Informes de cumplimiento** verificar que aparece un **nuevo informe** y darle **click** a **Informe Completo**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1949.png?raw=true">

Visualizar que es el perfil: **CIS Red Hat Enterprise Linux 7 Benchamark for level 2 - Server**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1950.png?raw=true">

En la seccion de Compliance and Scoring verificar que hay **241 configuraciones en estado passed** y **15 en failed**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1951.png?raw=true">

Inspeccionar las configuraciones con **estado fail** y discutir en la sesión.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1952.png?raw=true">

Revisar otras tareas en **estado pass** y discutir en la sesión.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1953.png?raw=true">

## Gestión de políticas personalizadas Openscap en Red Hat Satellite. (Demostrativo)

Para cargar políticas personalizadas ir a **Hosts > Tailoring Files**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1954.png?raw=true">

En la pagina de **Archivos de personalización** darle click en **Nuevo archivo de personalización**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1955.png?raw=true">

En la opción de Carga del archivo seleccionar la politica customizada en este caso **ssg-rhel7-ds-tailoring-custom-on-01**

Y darle **click** al boton **Enviar**

Esto lo podrá descargar vía:

```
# wget ftp://192.168.10.124/openscap/ssg-rhel7-ds-tailoring-custom-on.xml
```

Si no esta disponible el comando wget utilizar:

```
# curl -O ftp://192.168.10.124/openscap/ssg-rhel7-ds-tailoring-custom-on.xml
```

Esto puede renombrarlo a ssg-rhel7-ds-tailoring-custom-on-0X.xml o utilizarlo directamente.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1956.png?raw=true">

Validar que la politica personalizada de cumplimiento se haya creado de manera satisfactoria.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1957.PNG?raw=true">

En la pagina de **Políticas de cumplimiento** en **Hosts > Policies**, darle click en **Nueva politica de cumplimiento**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1958.png?raw=true">

En **Opciones de implementacion** seleccionar **Ansible** y darle **siguiente**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1959.png?raw=true">

En **Atributos de politica** ingresar el Name: **OpenSCAP-Custom-Policy01** darle **siguiente**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1960.png?raw=true">

En las **SCAP Content** ingresar:

* Contenido de SCAP: **Red Hat rhel7 default content**
* Perfil XCCDF: **CIS Red Hat Enterprise Linux 7 Benchmark for level 2 server**
* Contenido de SCAP: **ssg-rhel7-ds-tailoring-custom-on-01**
* Contenido de SCAP: **Por default** CIS Red Hat Enterprise Linux 7 Benchmark for level 2 server

darle click al boton **siguiente*

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1961.png?raw=true">

En **Locations** seleccionar **Lima** y darle **siguiente**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1962.PNG?raw=true">

En **Organizations** seleccionar **OpenNova** y darle **siguiente**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1963.png?raw=true">

En **Hostgroups** seleccionar: **HG_PROD_RHEL7_USER_1** y darle click en **Enviar**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1964.png?raw=true">

Verificar que la politica se haya creado de manera satisfactoria y seleccionar la politica **OpenSCAP-Policy01** para **quitarle** el grupo **HG_PROD_RHEL7_USER_1**, cada cliente solo debe estar linkeado a una politica de cumplimiento.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1965.png?raw=true">

Quitar el HostGroup: **HG_PROD_RHEL7_USER_1** de la politica **OpenSCAP-Policy01** que se creo en la seccion anterior y darle click a **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1967.png?raw=true">

En la pagina de Grupo de host **CONFIGURAR > GRUPO DE HOSTS** volver a correr **Run all Ansible roles** en el host group **HG_PROD_RHEL7_USER_1**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1969.png?raw=true">

Verificar que la tarea **Run Ansible roles** verificar haya finalizado de forma **Exitosa**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1970.png?raw=true">

Revisar la salida para identificar que se han realizado cambios.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1971.png?raw=true">

Para probar la politica personalizada necesitamos desinstalar el componente de AIDE, en la pagina de ejecución de tareas remotas ejecutar lo siguiente:

* Categoría de trabajo: **Ansible Playbook**
* Plantilla de trabajo: **Uninstall aide**

darle **click** al boton **Enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1972.png?raw=true">

Validar que la tarea Uninstall aide se haya ejecutado de forma Exitosa.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1973.png?raw=true">

Validar la salida de la tarea para visualizar cambios.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1974.png?raw=true">

Dentro del sistema operativo cliente **node0X.opennova.pe** verificar que se ha agregado otra politica con código 2 que hace referencia al perfil personalizado

```
# cat /etc/cron.d/foreman_scap_client_cron
# cat /etc/foreman_scap_client/config.yaml
```

Para este ejercicio ejecutar desde el cliente lo siguiente:
```
# /usr/bin/foreman_scap_client ds 2 2>&1 | logger -t foreman_scap_client
```

Este ultimo comando lo puede copiar y pegar de la salida de:

```
cat /etc/cron.d/foreman_scap_client_cron
```

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1975.png?raw=true">

Verificar en la pagina de Informes de cumplimiento que se haya generado un nuevo informe con **2 leidos** **2 Errores** y darle click en **Informe completo**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1976.png?raw=true">

Verificar que el informe de evaluación haya cargado de forma satisfactoria.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1977.png?raw=true">

En la seccion de **Compliance and Scoring** validar que tengamos **2 passed** y **2 failed**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1978.png?raw=true">

Desplegar las opciones de configuración para identificar las tareas en failed.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1979.png?raw=true">

En la pagina de plantillas de trabajo **Importar** el archivo **install_aide.erb** y darle **click** click al boton **Enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1980.png?raw=true">

Visualizar que la plantilla: **Install AIDE** este cargada de forma satisfactoria.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1981.png?raw=true">

En la pagina de plantillas de trabajo **Importar** el archivo **build_and_test_aide_database.erb** y darle **click** click al boton **Enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1982.png?raw=true">

Visualizar que la plantilla: **Build and Test Aide Database** este cargada de forma satisfactoria.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1983.png?raw=true">

**Clonar** el recurso importado **Install Aide**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1984.png?raw=true">

Cambiar el **nombre** por: **Install Aide User 01** y darle **click** al boton **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1985.png?raw=true">

**Clonar** el recurso importado **Build and Test Aide Database**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1986.png?raw=true">

Cambiar el **nombre** por: **Build and Test Aide Database User 01** y darle **click** al boton **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1987.png?raw=true">

En la pagina de ejecución remota seleccionar:

* Categoría de trabajo: **Ansible Playbook**
* Plantilla de trabajo: **Install Aide User 01**

darle **click** al boton **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1988.png?raw=true">

Validar que la tarea haya finalizado de forma **Exitosa**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1989.png?raw=true">

Revisar la salida de la tarea para verificar cambios.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1990.png?raw=true">

En la pagina de ejecución remota seleccionar:

* Categoría de trabajo: **Ansible Playbook**
* Plantilla de trabajo: **Build and Test Aide Database User 01**

darle **click** al boton **enviar**.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1991.png?raw=true">

Validar que la tarea haya finalizado de forma **Exitosa**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1992.png?raw=true">

Revisar la salida de la tarea para verificar cambios.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1993.png?raw=true">

Dentro del sistema operativo cliente **node0X.opennova.pe** ejecutar una nueva revisión de cumplimiento

Para este ejercicio ejecutar desde el cliente lo siguiente:
```
# /usr/bin/foreman_scap_client ds 2 2>&1 | logger -t foreman_scap_client
```

Este ultimo comando lo puede copiar y pegar de la salida de:

```
cat /etc/cron.d/foreman_scap_client_cron
```

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1994.png?raw=true">

Verificar en la pagina de Informes de cumplimiento que se haya generado un nuevo informe con **4 leidos** **0 Errores** y darle click en **Informe completo**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1995.png?raw=true">

Verificar que el **reporte de evaluación Openscap** cargue de manera satisfactoria.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1996.png?raw=true">

En la seccion de **Compliance and Scoring** validar que hay **4 passed al 100%**

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1997.png?raw=true">

Desplegar las tareas y verificar que todas estén en estado passed.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/sat1998.png?raw=true">

### Laboratorio
#### 1. Con la información de la primera seccion crear un Politica de cumplimiento completa de nombre: **OpenSCAP-Policy0X**

Pista:

En **Opciones de implementacion** seleccionar **Ansible**

En **Atributos de politica** ingresar el Name: **OpenSCAP-Policy0X**

En las **SCAP Content** ingresar:
* Contenido de SCAP: **Red Hat rhel7 default content**
* Perfil XCCDF: **CIS Red Hat Enterprise Linux 7 Benchmark for level 2 - Server**
* Personalizando archivo: **Dejar por defecto** en Elegir archivo de personalizacion.

En **Locations** seleccionar **Lima**

En **Organizations** seleccionar **OpenNova**

En **Hostgroups** seleccionar: **HG_PROD_RHEL7_USER_X**


#### 2. Con el Hostgroup configurado: **HG_PROD_RHEL7_USER_X** correr **Run Ansible Roles** para configurar su **cliente node0X.opennova.pe**

#### 3. Verifique en su cliente que la politica de cumplimiento se ha configurado correctamente y ejecute la tarea remota para generar el informe.

Pista:
En tareas remotas ejecutar:
* Categoría de trabajo: OpenSCAP
* Plantilla de trabajo: Run OpenSCAP scans

#### 4. Visualice el informe de cumplimiento y remédielo con el playbook rhel7-playbook-cis. 

Pista:
* Categoría de trabajo: Ansible Playbook
* Plantilla de trabajo: rhel7-playbook-cis

#### 5. Vuelva a Ejecutar la tarea remota para generar un nuevo reporte de cumplimiento y verifique que la cantidad de tareas fallidas han disminuido.

Pista:
En tareas remotas ejecutar:
* Categoría de trabajo: OpenSCAP
* Plantilla de trabajo: Run OpenSCAP scans

#### 6. Con la información de la segunda seccion crear un Politica de cumplimiento personalizada  de nombre: **OpenSCAP-Custom-Policy01** , podra encontrar la politica en:

```
# curl -O ftp://192.168.10.124/openscap/ssg-rhel7-ds-tailoring-custom-on.xml
```
Pista

En **Opciones de implementacion** seleccionar **Ansible**

En **Atributos de politica** ingresar el Name: **OpenSCAP-Custom-Policy01** 

En las **SCAP Content** ingresar:

* Contenido de SCAP: **Red Hat rhel7 default content**
* Perfil XCCDF: **CIS Red Hat Enterprise Linux 7 Benchmark for level 2 server**
* Contenido de SCAP: **ssg-rhel7-ds-tailoring-custom-on-01**
* Contenido de SCAP: **Por default** CIS Red Hat Enterprise Linux 7 Benchmark for level 2 server

En **Locations** seleccionar **Lima** y darle **siguiente**

En **Organizations** seleccionar **OpenNova** y darle **siguiente**

En **Hostgroups** seleccionar: **HG_PROD_RHEL7_USER_X** y darle click en **Enviar**

**NOTA: No olvidar retirar de la primera politica OpenSCAP-Policy0X el HG_PROD_RHEL7_USER_1 antes de proseguir**

#### 7. Con el Hostgroup configurado: **HG_PROD_RHEL7_USER_X** correr **Run Ansible Roles** para configurar su **cliente node0X.opennova.pe**

#### 8. Antes de proceder desinstale aide del cliente node0X.opennova.pe utilice el playbook Uninstall Aide.

#### 9. Verifique en su cliente que la politica de cumplimiento se ha configurado correctamente y ejecute la tarea remota para generar el informe, en este caso la ejecucion la hara manualmente desde el servidor.

Pista

Para este ejercicio ejecutar desde el cliente lo siguiente:
```
# /usr/bin/foreman_scap_client ds 2 2>&1 | logger -t foreman_scap_client
```

Este ultimo comando lo puede copiar y pegar de la salida de:

```
cat /etc/cron.d/foreman_scap_client_cron
```

#### 10. Revise el informe de cumplimiento generado y valide que hay 2 tareas leidas y 2 en fail.

#### 11. Remedie las tareas fallidas utilizando los playbooks: **Install Aide** y **Build and Test Database Aide**, para esta operación deberá clonar cada playbook y renombrarlo por Install Aide User 0X y Build and Test Database Aide User 0X respectivamente.

#### 12. Finalmente vuelva a ejecutar desde el servidor cliente node0X.opennova.pe una nueva revisión de cumplimiento en este caso todas las tareas deberán estar en passed al 100%.