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

