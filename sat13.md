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
# vgs
  VG    #PV #LV #SN Attr   VSize   VFree
  vg_00   1   9   0 wz--n-  88.00g  4.00m
  vg_01   2   3   0 wz--n- 275.99g 20.99g
```





<h3><br><strong>Ejercicio propuesto 01:</strong></h3>
Crear un usuario nuevo llamado UserX para luego realizar un procedimiento de backup full.
Eliminar el UserX
Restaurar el sistema a partir del backup-full realizado en pasos previos
Validar la infraestructura

<br><h3><strong>Ejercicio propuesto 02:(OPCIONAL)</strong></h3>
El desarrollador de la pagina web requiere gestionar el contenido del portal, por ello le pide instalar el siguiente RPM desde el servidor FTP del salón, instalelo con el comando:
<br>`# yum install git-2.18.2-1.el8_1.x86_64`

Por linea de comandos intente hacer un análisis y proponga la actualización de ser necesario

<br><h3><strong>Ejercicio prepuesto 03(OPCIONAL):</strong></h3>
El mismo desarrallador ahora requiere contar con librerías del navegador firefox, por ello le pide instalar el paquete desde el recurso FTP con el comando
<br>`# yum install firefox-68.6.0-1.el8_1.x86_64`

Por interface gráfica intente hacer un análisis y proponga la actualización de ser necesario




<p><br><a href="sat">volver</a></p>