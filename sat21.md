<h1>Ejercicio de final de taller</h1>

<strong>Ejercicio propuesto</strong>

1. Instalar Red Hat Satellite utilizando el procedimiento INSTALACIÓN OFFLINE
- Utilizar el procedimiento indicado en la explicación.
- Una vez finalizada la instalación logearse con el usuario: admin password: redhat
- Post-instalación instalar el paquete bind-utils
- <a href="sat02">Apoyese en esta documentacion</a>
2. Configurar el cliente hammer
- Configurar hammer para que utilice sesiones :use_sessions:
- Logearse al satellite por la herramienta hammer utilizando hammer auth login basic
- Setear el timeout de sesión a 30 minutos
- Validar por hammer los servicios principales
- Utilizar satellite-maintain service para listar, ver el estado y reiniciar los servicios de satellite.
- Configurar un mensaje de inicio de sesión que diga la frase: "Red Hat Satellite Claro"
- Cambiar la contraseña del usuario admin por los 2 métodos: Con el uso de clave autogeneradas luego cambiarlo por la GUI y luego cambiarla indicando el password exacto que debe tener.
- <a href="sat02">Apoyese en esta documentacion</a>

3. Organizaciones y Ubicaciones
- Crear una Organización con los siguiente datos:
  - Nombre: Aplicaciones
  - Label: apps

- Crear una Ubicación con los siguiente datos:
  - Nombre: Panama
  - Descripción: Sede Principal

- Asociar la Ubicación Panamá a la Organización Aplicaciones

- Crear una Organización con los siguiente datos:
  - Nombre: Cajeros
  - Label: caj
  - Descripción: 'Servidores de la Organización Cajeros'

- Crear una Ubicación con los siguiente datos:
  - Nombre: Lima
  - Descripción: Sede Sucursal

- Asociar la Ubicación Lima a la Organización Cajeros

- <a href="sat05">Apoyese en esta documentacion</a>

4. Usuarios, grupos y roles

- Crear una usuario con los siguiente datos:
  - Login: appsuser
  - Nombre: Administrador
  - Apellido: Aplicaciones
  - Correo: appsuser@redhat.com
  - Autorizado por: INTERNAL
  - Contraseña: redhat
  - Verificar: redhat
  - Habilitar al usuario como Administrador de Satellite.


- Crear una grupo de usuarios con los siguiente datos:
  - Nombre: apps_admins
  - Asociar el usuario appsuser al grupo apps_admins
  - Marcar al grupo como administrador


-  Crear un rol con los siguiente datos:
  - Nombre: Application Admins
  - Ubicacion y Organizacion: Default Location, Default Organization
  - Aplicar el filtro de access_dashboard
  - Asociar el rol al usuario appsuser

- Crear una usuario con los siguiente datos:
  - Login: dbasuser
  - Nombre: Administrador
  - Apellido: Base de Datos
  - Correo: dbasuser@redhat.com
  - Autorizado por: INTERNAL
  - Contraseña: redhat
  - Verificar: redhat
  - Habilitar al usuario como Administrador de Satellite.


- Crear una grupo de usuarios con los siguiente datos:
  - Nombre: dbas_admins
  - Asociar el usuario dbasuser al grupo dbas_admins
  - Marcar al grupo como administrador

- Crear un rol con los siguiente datos:
  - Nombre: Database Admins
  - Ubicacion y Organizacion: Default Location, Default Organization
  - Aplicar el filtro de access_dashboard
  - Asociar el rol al usuario dbasuser 

- <a href="sat06">Apoyese en esta documentacion</a>

5. Repositorios

- Importe los manifiestos new_aplicaciones y new_cajeros disponibles para las organizaciones Aplicaciones y Cajeros
- Active los repositorios basicos de RHEL8 para la organizacion Aplicaciones
- Sincronice los repositorios de la organizacion Aplicaciones
- Active los repositorios basicos de RHEL7 para la organizacion Cajeros
- Sincronice los repositorios de la organizacion Cajeros
- <a href="sat601">Apoyese en esta documentacion</a>

6. Gestion de ciclo de vida - Organizacion Aplicaciones

- Cree un nuevo entorno de ciclo de vida que contengo lo siguiente: APP-DesarrolloX, APP-CertificacionX, APP-ProduccionX. Donde X es reemplazado por el numero de estación de cada asistente.

- Cree una vista de contenido llamado APP-BaseX, con los repositorios basicos de RHEL8. Una vez publicado promuévalo a los ambientes APP-DesarrolloX, APP-CertificacionX y APP-ProduccionX.

- Genere una llave de activación para realizar un registro del clienteX en RHEL8 de su laboratorio en su ambiente de produccion.

7. Gestion de ciclo de vida - Organizacion Cajeros

- Cree un nuevo entorno de ciclo de vida que contengo lo siguiente: CAJ-DesarrolloX, CAJ-CertificacionX, CAJ-ProduccionX. Donde X es reemplazado por el numero de estación de cada asistente.

- Cree una vista de contenido llamado CAJ-BaseX, con los repositorios basicos de RHEL7. Una vez publicado promuévalo a los ambientes CAJ-DesarrolloX, CAJ-CertificacionX y CAJ-ProduccionX.

- Genere una llave de activación para realizar un registro del nodeX en RHEL7 de su laboratorio en su ambiente de produccion.



    Con el contenido de ftp://192.168.10.124/ansible/playbook-workshop.yml crear una plantilla que contenga la siguiente información: Pista: Dentro del Tab Plantilla ingresar:

    Plantilla De Trabajo|Nombre: Custom SSH Banner User X
    En el editor: Copiar y pegar el contenido del playbook-workshop.yml

Dentro del tab Entradas:

    Agregar entrada

Dentro del tab Entradas ingresar:

    Template Input|Name: banner_var

Dentro del tab Empleo ingresar:

    Categoría de trabajo: Ansible Playbook
    Provider Type: Ansible

    Ejecutar la plantilla ansible en el cliente asignado y verificar que el banner ssh este correctamente configurado.

    Importar el rol motd_X dentro de Red Hat Satellite, el cual deberá contener una variable con la siguiente información: Pista: En la seccion de Ansible Variable Details ingresar la siguiente información:

    Clave De Busqueda|Clave: new_var
    Ansible Role: motd_X

En la seccion de Comportamiento predeterminado ingresar la siguiente información:

    Clave De Busqueda|Anular: darle click a la casilla para activar.
    Parameter Type: cadena
    Valor Predeterminado: Bienvenido al Workshop Red Hat Satellite! creado por User X

y darle click al botón enviar.

    Editar el cliente asignado y seleccionar solamente su rol motd_X y ejecutar el rol respectivo.

    Validar vía ejecución remota y terminal que el archivo /etc/motd contenga el valor de: Bienvenido al Workshop Red Hat Satellite! creado por User X








