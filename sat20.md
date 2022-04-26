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

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2760.png?raw=true">


## Creacion de recursos para aprovisionamiento. (Demostrativo)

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
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images
/sat/2768.png?raw=true">

Con los repositorio habilitados, publicamos una nueva version del CV
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images
/sat/2769.png?raw=true">
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images
/sat/2770.png?raw=true">









