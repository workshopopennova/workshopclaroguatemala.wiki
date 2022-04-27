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

### **Tabla de direcciones MAC**

|Sistema 01|MAC-ADDRESS|Sistema 02|MAC-ADDRESS|
| --- | --- | --- | --- |
|deploy101|00:50:56:82:a4:1a|deploy201|00:50:56:82:57:f5|
|deploy102|00:50:56:82:bb:80|deploy202|00:50:56:82:66:68|
|deploy103|00:50:56:82:86:13|deploy203|00:50:56:82:8e:85|
|deploy104|00:50:56:82:ce:19|deploy204|00:50:56:82:48:a3|
|deploy105|00:50:56:82:3c:42|deploy205|00:50:56:82:03:d5|
|deploy106|00:50:56:82:be:1d|deploy206|00:50:56:82:e8:26|
|deploy107|00:50:56:82:7f:ff|deploy207|00:50:56:82:22:0b|
|deploy108|00:50:56:82:ea:4a|deploy208|00:50:56:82:75:7e|
|deploy109|00:50:56:82:59:38|deploy209|00:50:56:82:c4:f9|
|deploy110|00:50:56:82:04:26|deploy210|00:50:56:82:f5:05|
|deploy111|00:50:56:82:83:2f|deploy211|00:50:56:82:0f:8f|
|deploy112|00:50:56:82:ed:ee|deploy212|00:50:56:82:02:e1|
|deploy113|00:50:56:82:85:ee|deploy213|00:50:56:82:5e:5f|
|deploy114|00:50:56:82:95:aa|deploy214|00:50:56:82:0a:51|
|deploy115|00:50:56:82:a8:40|deploy215|00:50:56:82:38:e5|




## Aprovisionamiento por Red Hat Satellite. (Teoria)
El aprovisionamiento es un proceso que comienza con una máquina física o virtual y finaliza con un sistema operativo completamente configurado y listo para usar. Con Red Hat Satellite, puede definir y automatizar el aprovisionamiento detallado para una gran cantidad de hosts.

Hay muchos métodos de aprovisionamiento. Por ejemplo, puede usar el Capsule integrado de Satellite Server o un Capsule Server externo para aprovisionar hosts bare metal utilizando métodos basados ​​en PXE y no basados ​​en PXE. También puede aprovisionar instancias en la nube de proveedores específicos a través de sus API. Estos métodos de aprovisionamiento son parte del ciclo de vida de la aplicación Red Hat Satellite para crear, administrar y actualizar hosts.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2760.png?raw=true">


## Creacion de recursos para aprovisionamiento - 1ra parte. (Demostrativo)

Para el despliegue de sistemas operativos via Red Hat Satellite se deben habilitar la funcion de provisioning ademas de parametros de instalacion de recursos de red, por ejemplo se presenta un ejemplo de parametros

```
# satellite-installer \
--foreman-proxy-dhcp true \
--foreman-proxy-dhcp-managed true \
--foreman-proxy-dhcp-gateway "192.168.20.123" \
--foreman-proxy-dhcp-interface "ens224" \
--foreman-proxy-dhcp-nameservers "192.168.20.123" \
--foreman-proxy-dhcp-range "192.168.20.10 192.168.20.110" \
--foreman-proxy-dhcp-server "192.168.20.123" \
--foreman-proxy-dns true \
--foreman-proxy-dns-managed true \
--foreman-proxy-dns-forwarders "192.168.10.120" \
--foreman-proxy-dns-reverse "20.168.192.in-addr.arpa" \
--foreman-proxy-dns-server "192.168.20.123" \
--foreman-proxy-dns-zone "opennovalabs.pe" \
--foreman-proxy-tftp true \
--foreman-proxy-tftp-managed true
```

Ademas de la habilitacion de las opciones de instalacion de Satellite, se requiere la activacion y sincronizacion de repositorios RPMs y Kickstarts de algun sistema operativo, por ejemplo aqui estan los repositorio de RHEL 8.5
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2761.png?raw=true">

Luego creamos un entorno destinado al despliegue de sistemas para el alumno X
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2762.png?raw=true">
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2763.png?raw=true">

Nombramos el ENV con el nombre Deploy-User-<strong>X</strong>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2764.png?raw=true">

Ahora creamos un CV destinado a los despliegues
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2765.png?raw=true">
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2766.png?raw=true">

Nombramos el CV como CV_Deploy_User_<strong>X</strong>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2767.png?raw=true">

Nos aseguramos que se encuentren habilitados los repositorios de

<br>Red Hat Enterprise Linux 8 for x86_64 - AppStream Kickstart 8.5
<br>Red Hat Enterprise Linux 8 for x86_64 - AppStream RPMs 8
<br>Red Hat Enterprise Linux 8 for x86_64 - BaseOS Kickstart 8.5
<br>Red Hat Enterprise Linux 8 for x86_64 - BaseOS RPMs 8
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2768.png?raw=true">

Con los repositorio habilitados, publicamos una nueva version del CV
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2769.png?raw=true">
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2770.png?raw=true">

Promobbemos el CV a nuestro ENV
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2771.png?raw=true">
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2772.png?raw=true">

Con el ENV y el CV creado podemos realizar un despliegue customizado de un sistema operativo RHEL8.5

## Despliegue de sistemas operativos RHEL - Metodo manual. (Demostrativo)

Para iniciar el despliegue de un sistema RHEL de forma manual, necesitamos un parametro unico que servira para la creacion del perfil e imagen de aprovisionamiento, en este ejemplo usaremos la MAC-ADDRESS de una VM disponible

Para iniciar el despliegue, usaremos la VM deploy1X, para acceder a esta VM primero debemos agregar en el sistema cliente donde se ejecuta la VPN el nombre <strong>vcenter.opennova.pe</strong> asociado a la ip <strong>192.168.0.122</strong> donde ingresaremos:

<br>https://vcenter.opennova.pe/
<br>Cliente HTML
<br>Usuario: vmware@vsphere.local
<br>Contraseña: RedHat123$

En la vista de VMs y Templates, tendra acceso a la carpeta OPENNOVA > WORKSHOP CLARO > DEPLOY donde encontrara las VMs destinadas al capitulo, ubique sus VMs designadas (deploy1X y deploy2X), ud tendra los permisos de enceder apagar y revertir en el snapshop/instantanea VACIO, permisos suficientes para el desarrollo.
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2773.png?raw=true">

Para crear el depligue, vamos a HOST > CREAR HOST
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2774.png?raw=true">

Ingresamos el nombre de nuestro sistema deploy1X referenciando los datos en la imagen y el ENV y CV propio
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2775.png?raw=true">
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2776.png?raw=true">

En la seccion de sistema operativo seleccionamos RHEL 8.5 de 64 bits con la opcion de contenido sincronizado
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2777.png?raw=true">

Mantenemos la tabla de particiones Kickstar Default, ingresamos una clave de root y guardamos
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2778.png?raw=true">

En la seccion de Intefaces editamos la interface disponible
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2779.png?raw=true">

Ingresamos los datos de red de nuestro sistema donde la IP recomendada es 192.168.20.<strong>100+X</strong> donde el dato mas importante es la MAC-ADDRESS de la VM que fue destinada a este despliegue
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2780.png?raw=true">

Enviamos la instalacion
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2781.png?raw=true">

En caso de ingresar los datos correctamente su host se creara, en caso contrario el sistema indicara que datos corregir
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2782.png?raw=true">

En la cosola de vmware con los datos proporcionados, encendemos nuestro sistema virtual deploy100+X y en las acciones, encendemos el equipo
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2783.png?raw=true">

Podemos monitorear la instalacion con la consola de vmware
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2784.png?raw=true">

<strong>NOTA</strong>
Podria tener el siguiente error
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2757.png?raw=true">

En ese caso enviar el boton de ALT+CONTROL+DELETE
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2758.png?raw=true">

Si en caso el error persista, retornar en el snapshot VACIO y enviar el boton ALT+CONTROL+DELETE
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2759.png?raw=true">

Una vez finalizado la instalacion, conectese a su equipo clientX y desde el ejecute el comando SSH para conectarse a su equipo deployX+100

Con su sesion SSH a deployX+100 use los siguientes comandos para analizar el sistema

```
# cat /etc/redhat-release
# df -h
# rpm -qa | grep kernel
# sysctl -p
# cat /root/anaconda-ks.cfg
```
## Despliegue de sistemas operativos RHEL customizado- Metodo manual. (Demostrativo)

<strong>Que es un Kickstart?</strong>

Un archivo kickstart es un archivo de texto simple que contiene información de configuración para una instalación de Red Hat Enterprise Linux. El sistema lee esta información de configuración en el momento del arranque y lleva a cabo el proceso de instalación sin más información por su parte.

<strong>Elementos basicos de un kickstart</strong>

<br>Idioma.
<br>Metodo de instalacion.
<br>Especificación del dispositivo (si se necesita un dispositivo para realizar la instalación)
<br>Configuración del teclado.
<br>La palabra clave de actualización.
<br>Configuración del cargador de arranque.

<strong>Donde se registra un kickstart</strong>

El proceso de instalación de Red Hat Enterprise Linux escribe automáticamente un archivo Kickstart que contiene la configuración del sistema instalado. Este archivo siempre se guarda como /root/anaconda-ks. cfg

```
# cat /root/anaconda-ks.cfg
```

En el servidor Satellite, vamos a la seccion de HOST > TABLAS DE PARTICIONES
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2785.png?raw=true">

Buscamos la plantilla Kickstart default y la clonamos
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2786.png?raw=true">

Nombramos la plantilla como Kickstart default <strong>User X</strong>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2787.png?raw=true">

Enviamos la plantilla nueva a la ubicacion Lima y organizacion OpenNova
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2788.png?raw=true">
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2789.png?raw=true">

Reingresamos a la plantilla y reemplazamos las lineas

```
zerombr
clearpart --all --initlabel
autopart <%= host_param('autopart_options') %>
```

Por las lineas siguientes y guardar los cambios
```
%packages
@^minimal-environment
kexec-tools
vim
net-tools
zip
unzip
kernel-devel
kernel-headers
%end


ignoredisk --only-use=sda
# Partition clearing information
clearpart --none --initlabel
# Disk partitioning information
part pv.116 --fstype="lvmpv" --ondisk=sda --size=18440
part /boot --fstype="xfs" --ondisk=sda --size=1024
volgroup rhel --pesize=4096 pv.116
logvol /opt --fstype="xfs" --size=5120 --name=opt --vgname=rhel
logvol / --fstype="xfs" --size=6144 --name=root --vgname=rhel
logvol /var --fstype="xfs" --size=5120 --name=var --vgname=rhel
logvol swap --fstype="swap" --size=2047 --name=swap --vgname=rhel

%post 
echo "net.ipv4.ip_forward = 1" >> /etc/sysctl.conf
%end
```

Discuta con el instructor el cambio en la plantilla

Por ultimo, debera modificar las propiedades del sistema RHEL 8.5 para ser desplegado por esa plantilla. ingresar a HOST > SISTEMA OPERATIVO
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2790.png?raw=true">

Editamos el sistema RHEL 8.5 y en tablas de particiones agregamos el Kickstart default User X
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2791.png?raw=true">

Con estos cambios podemos desplegar el sistema deploy200+X pero haciendo el siguiente cambio para que la tabla de particiones sea customizada
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2792.png?raw=true">

Recuerde asociar el depliegue con la IP 192.168.20.200+X y referenciar la MAC-ADDRESS de su VM. Podria tener los mismo errores del primer despliegue, al finalizar el despliegue valide su sistema usando los siguientes comandos

```
# cat /etc/redhat-release
# df -h
# rpm -qa | grep kernel
# sysctl -p
# cat /root/anaconda-ks.cfg
```

Compare el sistema deploy100+X con el sistema deploy200+X

## Creacion de recursos para aprovisionamiento - 2da parte. (Demostrativo)

Otro forma de aprivionar sistemas es a traves de HOST-GROUPS, para ello ingresamos a la seccion CONFIGURAR - GRUPOS DE HOST
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2793.png?raw=true">
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2794.png?raw=true">

Resitramos el Host-Group con el nombre HG_DEPLOY_USER_X que apunte a los recursos creados previamente
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2795.png?raw=true">

Registramos los parametros de red para que apunten al dominio opennovalabs.pe
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2796.png?raw=true">

Los parametros de sistema operativo deberan apuntar al RHEL 8.5 y la tabla de particiones custom
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2797.png?raw=true">

Seleccionamos la ubicacion Lima
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2798.png?raw=true">

Seleccionamos la organizacion OpenNova y guardamos los cambios
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2799.png?raw=true">

## Despliegue de sistemas operativos RHEL - Discovered Hosts. (Demostrativo)

Con el HG creado, recuperamos un sistema anteior borrando el equipo deploy100+X en la seccion de HOSTS
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2800.png?raw=true">

Revertimos el snapshot de la virtual a VACIO
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2801.png?raw=true">

Encendemos la virtual y seleccionamos la opcion de arranque FOREMAN DISCOVERY IMAGE
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2802.png?raw=true">

Esperamos que el sistema arranque de forma exitosa en modo discovery
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2803.png?raw=true">

En cuanto el sistema termine de iniciar en modo discovery, ir a HOST > DISCOVERED HOSTS y buscar nuestro sistema, recordar que el sistema se autonombrara como mac-<MAC-ADDRESS DE LA VM>, seleccionarlo y aprovisionar
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2804.png?raw=true">
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2805.png?raw=true">

Seleccionamos el HG creado en pasos previos y monitoreamos el despliegue
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2806.png?raw=true">

El sistema debera auto-aprovisionarse con los datos del HG aunque su hostname e IP estara asociado a paramtros dinamicos, use la consola de vmware para setear los datos de red y hostname.

En caso de presentarse errores de despiegue, recordar usar los botones ALT+CTRL+DEL y REVERTIR-SNAPSHOT

# Laboratorio de la Unidad
<br><strong>Despliegue el sistema deploy100+X con los siguientes requerimientos</strong>
<br>Cree el Lifecycle environment Deploy-User-X
<br>Cree el CV environment CV_Deploy_User_X
<br>Registre en el CV los repositorios necesarios para el despliegue del sistema RHEL 8.5
<br>Cree una tabla de particiones similar al ejemplo presentado al instructor con el nombre Kickstar default User X
<br>Apoyandose en la MAC-ADDRESS de su equipo deploy100+X envie la instalacion customizada
<br>El sistema debera tener la IP 192.168.20.100+X
<br>

<br><strong>Despliegue el sistema deploy200+X con los siguientes requerimientos</strong>
<br>Cree un HG HG_DEPLOY_USER_X que agrupe todos los recursos necesarios para una instalacion a traves de la opcion de FOREMAN DISCOVERY
<br>Despliegue el sistema deploy 200+X con la opciones de FOREMAN DISCOVERY

<br><strong>Cuando termine de desplegar los equipos, registrelos en su HG del ambienete de produccion creado en sesiones anteriores</strong>

<br><strong>Use los recursos de vmware deploy100+X y deploy200+X</strong>
<br>https://vcenter.opennova.pe/
<br>Cliente HTML
<br>Usuario: vmware@vsphere.local
<br>Contraseña: RedHat123$




<p><br><a href="sat">volver</a></p>

