<h1>Tareas de Mantenimiento</h1>

<p>
<strong>Meta:</strong>
<br>Realizar operaciones de mantenimiento sobre la plataforma RH Satellite
</p>
<p>
<strong>Objetivos:</strong>
<br>- Respaldar la solucion
</p>
<p>
<strong>Secciones:</strong>
<br>- Respaldo FULL e INCREMENTAL
</p>
<p>
<strong>Laboratorios:</strong>
<br><strong>- Respaldo de la plataforma</strong>
<br><strong>- Restauracion de la plataforma</strong>
<br><strong>- Ampliando discos</strong>
<br><strong>- Recuperar clave de adminisrador</strong>
<br><strong>- Actualizacion de manifiestos</strong>
<br><strong>- Integracion con IDM</strong>
</p>

<strong>Requisitos:</strong>
<br><strong>- Satellite</strong>

<h3><br><strong>## Respaldo y restauracion del sistema Satellite</strong></h3>

Para respaldar el sistema, usamos el comando foreman-maintain backup, por temas de laboratorio usamos el comando de bakcup sin respaldar los datos de pulp, estos datos ocupan mucho espacio, por ello para temas de laboratorio usamos la directiva --skip-pupl-content

<br>`# mkdir /satellite-backup`
<br>`# foreman-maintain backup offline --skip-pulp-content /satellite-backup/`

En caso hagamos un backup full y luego deseamos crear respaldos incrementales sobre ese backup full usamos

<br>`# satellite-maintain backup offline --incremental /satellite-backup/<full_backup>  /satellite-backup`

Podemos crear algunos usuarios o registros en la plataforma de Satellite y ejecutar un respaldo, luego borrar el registro o usuario y ejecutar un restore con
<br>`# satellite-maintain restore -w restore-installer-reset,pulp-migrate /satellite-backup/<full_backup>`

En caso de alertas de error, pueden omitirse ya que los backup y restores son parciales por la directiva --skip-pulp-content, ignore esos errores y recuerde que en un ambiente de produccion el respaldo de pulp si esta presente.

<h3><br><strong>## Ampliando espacios en discos</strong></h3>

Muchas veces, los discos del sistema se quedan sin espacio disponible, en estos casos podemos ampliarlos de forma dinamica en linea ya que usan el sistema LVM, para ellos necesitamos usar el comando fdisk con algun disco lire y particionarlo, en este ejemplo usamos el disco sdb

Primero verificamos el espacio libre en el VG destinado a Satellite
```
# vgs
  VG    #PV #LV #SN Attr   VSize    VFree
  vg_00   1   9   0 wz--n-   88.00g    4.00m
  vg_01   1   3   0 wz--n- <256.00g 1020.00m
```

Usamos el disco SDC libre
```
# fdisk /dev/sdc
Welcome to fdisk (util-linux 2.23.2).

Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.

Device does not contain a recognized partition table
Building a new DOS disklabel with disk identifier 0xd0630079.

Command (m for help): n
Partition type:
   p   primary (0 primary, 0 extended, 4 free)
   e   extended
Select (default p): p
Partition number (1-4, default 1): 1
First sector (2048-41943039, default 2048): 2048
Last sector, +sectors or +size{K,M,G} (2048-41943039, default 41943039): 41943039
Partition 1 of type Linux and of size 20 GiB is set

Command (m for help): w
The partition table has been altered!

Calling ioctl() to re-read partition table.
Syncing disks.
```

Creamos el PV y lo agregamos al VG
```
# pvcreate /dev/sdc1
  Physical volume "/dev/sdc1" successfully created.
# vgextend vg_01 /dev/sdc1
  Volume group "vg_01" successfully extended
```

Verificamos el nuevo espacio disponible en el vg_01
```
# vgs
  VG    #PV #LV #SN Attr   VSize   VFree
  vg_00   1   9   0 wz--n-  88.00g  4.00m
  vg_01   2   3   0 wz--n- 275.99g 20.99g
```

Verificamos el espacio disponible en los LVM
```
# df -h
Filesystem                                    Size  Used Avail Use% Mounted on
devtmpfs                                      5.8G     0  5.8G   0% /dev
tmpfs                                         5.8G   28K  5.8G   1% /dev/shm
tmpfs                                         5.8G  9.1M  5.8G   1% /run
tmpfs                                         5.8G     0  5.8G   0% /sys/fs/cgroup
/dev/mapper/vg_00-root                         30G  5.0G   25G  17% /
/dev/mapper/vg_00-home                        5.0G   33M  5.0G   1% /home
/dev/mapper/vg_00-opt                          10G  3.5G  6.6G  35% /opt
/dev/mapper/vg_00-var                          10G  5.1G  5.0G  51% /var
/dev/mapper/vg_00-tmp                         5.0G   35M  5.0G   1% /tmp
/dev/mapper/vg_00-var_tmp                     5.0G   33M  5.0G   1% /var/tmp
/dev/mapper/vg_01-var_lib_qpidd               5.0G   33M  5.0G   1% /var/lib/qpidd
/dev/sda1                                    1014M  160M  855M  16% /boot
/dev/mapper/vg_01-var_opt_rh_rh_postgresql12   20G  1.4G   19G   7% /var/opt/rh/rh-postgresql12
/dev/mapper/vg_01-var_lib_pulp                230G  3.9G  227G   2% /var/lib/pulp
/dev/mapper/vg_00-var_log                      10G   49M   10G   1% /var/log
/dev/mapper/vg_00-var_log_audit               5.0G   37M  5.0G   1% /var/log/audit
tmpfs                                         1.2G     0  1.2G   0% /run/user/0

# lvs
  LV                         VG    Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  home                       vg_00 -wi-ao----   5.00g                               
  opt                        vg_00 -wi-ao----  10.00g                               
  root                       vg_00 -wi-ao----  30.00g                               
  swap                       vg_00 -wi-ao----   8.00g                               
  tmp                        vg_00 -wi-ao----   5.00g                               
  var                        vg_00 -wi-ao----  10.00g                               
  var_log                    vg_00 -wi-ao----  10.00g                               
  var_log_audit              vg_00 -wi-ao----   5.00g                               
  var_tmp                    vg_00 -wi-ao----   5.00g                               
  var_lib_pulp               vg_01 -wi-ao---- 230.00g                               
  var_lib_qpidd              vg_01 -wi-ao----   5.00g                               
  var_opt_rh_rh_postgresql12 vg_01 -wi-ao----  20.00g                               
```

Ampliamos en 10G adicional la particion /var/lib/pulp
```
# lvresize -L +10G /dev/vg_01/var_lib_pulp
  Size of logical volume vg_01/var_lib_pulp changed from 230.00 GiB (58880 extents) to 240.00 GiB (61440 extents).
  Logical volume vg_01/var_lib_pulp successfully resized.

# xfs_growfs /dev/vg_01/var_lib_pulp
meta-data=/dev/mapper/vg_01-var_lib_pulp isize=512    agcount=4, agsize=15073280 blks
         =                       sectsz=512   attr=2, projid32bit=1
         =                       crc=1        finobt=0 spinodes=0
data     =                       bsize=4096   blocks=60293120, imaxpct=25
         =                       sunit=0      swidth=0 blks
naming   =version 2              bsize=4096   ascii-ci=0 ftype=1
log      =internal               bsize=4096   blocks=29440, version=2
         =                       sectsz=512   sunit=0 blks, lazy-count=1
realtime =none                   extsz=4096   blocks=0, rtextents=0
data blocks changed from 60293120 to 62914560
```

Vovemos a verificar los nuevos espacios disponibles
```
# df -h
Filesystem                                    Size  Used Avail Use% Mounted on
devtmpfs                                      5.8G     0  5.8G   0% /dev
tmpfs                                         5.8G   28K  5.8G   1% /dev/shm
tmpfs                                         5.8G  9.1M  5.8G   1% /run
tmpfs                                         5.8G     0  5.8G   0% /sys/fs/cgroup
/dev/mapper/vg_00-root                         30G  5.0G   25G  17% /
/dev/mapper/vg_00-home                        5.0G   33M  5.0G   1% /home
/dev/mapper/vg_00-opt                          10G  3.5G  6.6G  35% /opt
/dev/mapper/vg_00-var                          10G  5.1G  5.0G  51% /var
/dev/mapper/vg_00-tmp                         5.0G   35M  5.0G   1% /tmp
/dev/mapper/vg_00-var_tmp                     5.0G   33M  5.0G   1% /var/tmp
/dev/mapper/vg_01-var_lib_qpidd               5.0G   33M  5.0G   1% /var/lib/qpidd
/dev/sda1                                    1014M  160M  855M  16% /boot
/dev/mapper/vg_01-var_opt_rh_rh_postgresql12   20G  1.4G   19G   7% /var/opt/rh/rh-postgresql12
/dev/mapper/vg_01-var_lib_pulp                240G  3.9G  237G   2% /var/lib/pulp
/dev/mapper/vg_00-var_log                      10G   49M   10G   1% /var/log
/dev/mapper/vg_00-var_log_audit               5.0G   45M  5.0G   1% /var/log/audit
tmpfs                                         1.2G     0  1.2G   0% /run/user/0

# lvs
  LV                         VG    Attr       LSize   Pool Origin Data%  Meta%  Move Log Cpy%Sync Convert
  home                       vg_00 -wi-ao----   5.00g                               
  opt                        vg_00 -wi-ao----  10.00g                               
  root                       vg_00 -wi-ao----  30.00g                               
  swap                       vg_00 -wi-ao----   8.00g                               
  tmp                        vg_00 -wi-ao----   5.00g                               
  var                        vg_00 -wi-ao----  10.00g                               
  var_log                    vg_00 -wi-ao----  10.00g                               
  var_log_audit              vg_00 -wi-ao----   5.00g                               
  var_tmp                    vg_00 -wi-ao----   5.00g                               
  var_lib_pulp               vg_01 -wi-ao---- 240.00g                               
  var_lib_qpidd              vg_01 -wi-ao----   5.00g                               
  var_opt_rh_rh_postgresql12 vg_01 -wi-ao----  20.00g                               
```

<h3><br><strong>## Resetear clave de admin</strong></h3>
En caso de perder la clave de administrador, podemos formzar un cambio con el siguiente procedimiento:

<br><strong># foreman-rake permissions:reset</strong>

Esto generara una clave de admin provisional para el acceso al sistema y cambiarla a una clave deseada por el administrador
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2812.png?raw=true"></p>

<h3><br><strong>## Actualizacion de manifiesto</strong></h3>
Si ingresa a la seccion de CONTENIDO > SUSCRIPCIONES podra ver que las suscripciones se encuentran vencidas
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2813.png?raw=true"></p>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2814.png?raw=true"></p>

Debera descargar de la ruta ftp://192.168.10.124/manifiestos/ el nuevo manifiesto NEW_DEFAULT y lo importamos a la plataforma
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2815.png?raw=true"></p>

Seleccionamos el nuevo manifiesto
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2816.png?raw=true"></p>

El manifiesto debera importarse
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2817.png?raw=true"></p>

En caso de obtener algun error al importar el nuevo manifiesto, puede forzar el borrado del manifiesto antiguo con el comando
```
# hammer subscription delete-manifest --organization Aplicaciones
[...........................................................................] [100%]
# hammer subscription delete-manifest --organization Cajeros
[...........................................................................] [100%]
# hammer subscription delete-manifest --organization 'Default Organization'
[...........................................................................] [100%]
```

Vovemos a intentar la recarga del nuevo manifiesto y validamos la nueva fecha de vencimiento
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2818.png?raw=true"></p>


<h3><br><strong>## Integracion de Satellite con IDM</strong></h3>
Para integrar el servidor Satellite con la solucion de identidades de Red Hat, el instructor debera habilitar una llave de registro con el nombre de su servidor, solicitar a su instructor una clave de 1 uso

### **Registro**
| IDM |
| --- | 
|  Host name: server01.opennova.pe|
|  Random password: 3Cz9t6H4HFXtnbfBjr7GFkM|
|  Host name: server02.opennova.pe|
|  Random password: 1Ttp3RWBOboOtaNbPcD5phY|
|  Host name: server03.opennova.pe|
|  Random password: 6MtKke9T2Zl1VrzgEiMxBKn|
|  Host name: server04.opennova.pe|
|  Random password: 0HzQ3Ufz8u41evirl7Le8ky|
|  Host name: server05.opennova.pe|
|  Random password: 8ZcPGA0KMzmsRiDZF91MGUf|
|  Host name: server06.opennova.pe|
|  Random password: 2Wgs04LXNbbAIKUhT9jBmlz|
|  Host name: server07.opennova.pe|
|  Random password: 4VxfKAkTrCdhAZfo2FPZbQS|
|  Host name: server08.opennova.pe|
|  Random password: 8XrEzw0YuNrybGudJuAeEon|
|  Host name: server09.opennova.pe|
|  Random password: 2IyBqB3sSTNJgFNOZ2yCplZ|
|  Host name: server10.opennova.pe|
|  Random password: 6Emw1xskR4I4QlSSypPvZsa|
|  Host name: server11.opennova.pe|
|  Random password: 5QrMvmMRGY1w0QmqDLYWh6w|
|  Host name: server12.opennova.pe|
|  Random password: 7MaECCOuFHPuNHwDZt1AEYA|
|  Host name: server13.opennova.pe|
|  Random password: 9Ti7jweCDFqXXlx0FhZAN6V|
|  Host name: server14.opennova.pe|
|  Random password: 7EfjosXVSTD2lI7Mdk83St3|
|  Host name: server15.opennova.pe|
|  Random password: 1YvUbKcxY3TBgQcDyiSoTei|


En el servidor Satellite, instalar el cliente idm
```
# satellite-maintain packages install ipa-client
Running preparation steps required to run the next scenarios
================================================================================
Check if tooling for package locking is installed:                    [OK]
--------------------------------------------------------------------------------


Running install packages in unlocked session
================================================================================
Confirm installer run is allowed:

WARNING: This script runs satellite-installer after the yum execution
to ensure the Satellite is in a consistent state.
As a result some of your services may be restarted.

Do you want to proceed?, [y(yes), q(quit)] y

Transaction Summary
================================================================================
Install  1 Package (+79 Dependent packages)

Total download size: 23 M
Installed size: 76 M
Is this ok [y/d/N]: y

```

Registrar el cliente idm con el siguiente comando, reemplazando la contraseña por la clave compartida por el instructor
```
# ipa-client-install --password <CLAVE> --server=idm.opennova.pe --domain=opennova.pe --mkhomedir --no-ntp
Autodiscovery of servers for failover cannot work with this configuration.
If you proceed with the installation, services will be configured to always access the discovered server for all operations and will not fail over to other servers in case of failure.
Proceed with fixed values and no DNS discovery? [no]: yes
Client hostname: server02.opennova.pe
Realm: OPENNOVA.PE
DNS Domain: opennova.pe
IPA Server: idm.opennova.pe
BaseDN: dc=opennova,dc=pe

Continue to configure the system with these values? [no]: yes
Skipping synchronizing time with NTP server.
Do you want to download the CA cert from http://idm.opennova.pe/ipa/config/ca.crt ?
(this is INSECURE) [no]: yes

Client configuration complete.
The ipa-client-install command was successful
```

Con el serverX registrado, procedemos a configurar satellite para integrarse al IDM

```
satellite-installer --foreman-ipa-authentication=true
```

Reiniciar los servicios de Satellite
```
satellite-maintain service restart
```

Reingresar al servidor satellite con el usuario admin y en la seccion de usuarios, crear un usuario satellite del tipo EXTERNAL, no es necesario ingresar una constraseña porque el IDM las gestiona.

<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2807.png?raw=true"></p>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2808.png?raw=true"></p>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2809.png?raw=true"></p>

Puede editar el usuario para que sea administrador de la plataforma.
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2810.png?raw=true"></p>

Inicie sesion con el usuario satellite y la clave <strong>RedHat123$</strong>
<p align="left"><img src="https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/sat/2811.png?raw=true"></p>

En caso de tener problemas con la autenticacion, validar que la hora del serverX sea correcta, en caso de no estar sincronizado forzarlo con el comando:
```
# chronyd -q 'server 192.168.10.120 iburst'
```

<h3><br><strong>## Laboratorio de la unidad</strong></h3>
<br><strong>Backup/Restore</strong>
<br>Cree un usuario userX en su plataforma Satellite
<br>Realice un respaldo full de su plataforma en la ruta /backup-satellite
<br>Realice un respaldo incremental usando el backup-full del paso anterior
<br>Borre el usuario userX
<br>Restaure la plataforma y verifique que el usuario userX fue restaurado
<br>
<br><strong>Ampliacion de discos</strong>
<br>Usando el disco SDC en blanco en su sistema operativo, amplie el volumen /var/lib/pulp en 10GB adicionales
<br>
<br><strong>Reset password</strong>
<br>Asumiendo que desconoce la clave de admin, realice el procedimiento de cambio de clave
<br>
<br><strong>Actualizacion de manifiesto</strong>
<br>Verifique la vigencia del manifiesto de la organizacion default
<br>Actualice el manifiesto a uno nuevo proporcionado por el instructor en la ruta ftp://192.168.10.124/manifiestos
<br>
<br><strong>Integracion con IDM</strong>
<br>Integre su plataforma satellite con el servidor idm
<br>Cree el usuario satellite del tipo proveedor externo
<br>Aplique el rol de administrador al usuario satellite
<br>La contraseña del usuario satellite es <strong>RedHat123$</strong>
<br>En caso no poder registrar el sistema con la clave proporcionada por el instructor, solicite una nueva






<strong>Laboratorios:</strong>
<br><strong>- Respaldo de la plataforma</strong>
<br><strong>- Restauracion de la plataforma</strong>
<br><strong>- Ampliando discos</strong>
<br><strong>- Recuperar clave de adminisrador</strong>
<br><strong>- Actualizacion de manifiestos</strong>
<br><strong>- Integracion con IDM</strong>
</p>

<p><br><a href="sat">volver</a></p>