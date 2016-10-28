Control de puestos
------------------

local\_admin\_users
-------------------

La política **local\_admin\_users** da **privilegios de administrador** a los usuarios indicados.

### Asistente

|                                                                                                                                                                                                                                                                                                                                              |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-localadmins.png" class="media" title="gecoscc:politicas:gecoscc-localadmins.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-localadmins.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-local_groups" class="wikilink1" title="gecoscc:politicas:local_groups">local_groups</a> y <a href="./gecoscc-politicas-local_users" class="wikilink1" title="gecoscc:politicas:local_users">local_users</a>

| Parámetro                                   | Descripción                                                       |
|---------------------------------------------|-------------------------------------------------------------------|
| **Local users to grant admins permissions** | Lista de usuarios a los que asignarles permisos de administrador. |

### Implicaciones de retirar la política

Se deja de vigilar que los usuarios indicados tengan privilegios de administrador.

Local\_files
------------

La política **Local\_files** hace **operaciones con ficheros** locales, como copiar o borrar. Los ficheros se copian desde una URL y puede elegir el propietario y los permisos que tendrá entre otras opciones. A la hora de borrar, puede escoger si hacer una copia de seguridad antes.

### Asistente

|                                                                                                                                                                                                                                                                                                                                           |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-localfiles.png" class="media" title="gecoscc:politicas:gecoscc-localfiles.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-localfiles.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-folder_sync" class="wikilink1" title="gecoscc:politicas:folder_sync">folder_sync</a>

Opción de **copiar fichero**.

| Parámetro            | Descripción                                         |
|----------------------|-----------------------------------------------------|
| **Group**            | Grupo al que pertenecerá el fichero.                |
| **Url File**         | Dirección donde se encuentra el fichero.            |
| **Path Destination** | Ruta de destino donde copiar el fichero.            |
| **User**             | Usuario al que pertenencerá el fichero.             |
| **Overwrite?**       | Establece si se reescribe en caso de que ya exista. |
| **Mode**             | Permisos del fichero.                               |

Opción de **borrar fichero**.

| Parámetro          | Descripción                                                    |
|--------------------|----------------------------------------------------------------|
| **Create backup?** | Crea una copia de seguridad del fichero en `/var/chef/backup`. |
| **File**           | Fichero a borrar.                                              |

Puede copiar y/o borrar todos los ficheros que desee.

### Implicaciones de retirar la política

Se deja de vigilar que el fichero indicado en la política ha sido copiado o borrado según el caso.

Local\_groups
-------------

La política **Local\_groups** permite hacer operaciones con **grupos locales** como agregar usuarios. Esta política no crea grupos, ya deben existir de antemano. Si quiere convertir a un usuario en administrador, utilice la política <a href="./gecoscc-politicas-local_admin_users" class="wikilink1" title="gecoscc:politicas:local_admin_users">local_admin_users</a>.

### Asistente

|                                                                                                                                                                                                                                                                                                                               |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-groups.png" class="media" title="gecoscc:politicas:gecoscc-groups.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-groups.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-local_admin_users" class="wikilink1" title="gecoscc:politicas:local_admin_users">local_admin_users</a> y <a href="./gecoscc-politicas-local_users" class="wikilink1" title="gecoscc:politicas:local_users">local_users</a>

| Parámetro | Descripción                                               |
|-----------|-----------------------------------------------------------|
| **Group** | Nombre del grupo.                                         |
| **Users** | Lista de usuarios que se quiere que pertenezcan al grupo. |

Puede añadir tantos como desee.

### Implicaciones de retirar la política

Se deja de vigilar que los usuarios indicados formen parte del grupo en cuestión.

local\_users
------------

La política **local\_users** permite hacer operaciones con **usuarios locales**, como crear, modificar o eliminar usuarios.

### Asistente

|                                                                                                                                                                                                                                                                                                                                           |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-localusers.png" class="media" title="gecoscc:politicas:gecoscc-localusers.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-localusers.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-local_admin_users" class="wikilink1" title="gecoscc:politicas:local_admin_users">local_admin_users</a> y <a href="./gecoscc-politicas-local_groups" class="wikilink1" title="gecoscc:politicas:local_groups">local_groups</a>

| Parámetro    | Descripción                                                         |
|--------------|---------------------------------------------------------------------|
| **Action**   | La acción a realizar sobre el usuario: crear, modificar o eliminar. |
| **Password** | La contraseña del usuario.                                          |
| **User**     | El nombre del usuario.                                              |
| **Groups**   | Los grupos a los que debe pertenecer.                               |

### Implicaciones de retirar la política

Se deja de vigilar que los usuarios indicados en la política estén creados, modificados o eliminados, según el caso.

power\_management
-----------------

La política **power\_management** permite establecer la **frecuencia** de la CPU en distintos modos y/o el apagado automático a cierta hora.

### Asistente

|                                                                                                                                                                                                                                                                                                                            |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-power.png" class="media" title="gecoscc:politicas:gecoscc-power.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-power.png" class="mediaright" width="600" /></a> |

### Parámetros

| Parámetro                  | Descripción                                                                                                                                                                                                                                                                                                                 |
|----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **CPU frequency governor** | Los modos de frecuencia de CPU que admite son: `userspace` (frecuencia configurada manualmente por el usuario), `powersave` (funciona a la velocidad mínima), `conservative` (parecido a `ondemand` pero con cambios más suaves), `ondemand` (en función de la carga del sistema) y `performance` (a la máxima frecuencia). |
| **Hour**                   | Hora (en formato 24 horas) a la que apagar automáticamente el equipo.                                                                                                                                                                                                                                                       |
| **Minute**                 | Minutos.                                                                                                                                                                                                                                                                                                                    |

### Implicaciones de retirar la política

Se deja de vigilar que la frecuencia de la CPU sea la indicada en la política y/o que el equipo de apague automáticamente a cierta hora.

Scripts\_Launcher
-----------------

La política **Scripts\_Launcher** establece el **lanzamiento de scripts** durante el arranque o apagado del sistema.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                          |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-scriptslauncher.png" class="media" title="gecoscc:politicas:gecoscc-scriptslauncher.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-scriptslauncher.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-user_apps_autostart" class="wikilink1" title="gecoscc:politicas:user_apps_autostart">user_apps_autostart</a>

| Parámetro                          | Descripción                                       |
|------------------------------------|---------------------------------------------------|
| **Script list to run on startup**  | Scripts a lanzar durante el arranque del sistema. |
| **Script list to run on shutdown** | Scripts a lanzar durante el apagado del sistema.  |

Puede incluir todos los que desee.

### Implicaciones de retirar la política

Se retira el lanzamiento de los scripts indicados.

Date/Time\_Manager
------------------

La política **Date/Time\_Manager** permite **sincronizar la fecha y hora** con un servidor de tiempo NTP. Es importante que todos los puestos de trabajo tengan la fecha y hora correctas para que las demás acciones se realicen en el momento adecuado.

### Asistente

|                                                                                                                                                                                                                                                                                                                      |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-ntp.png" class="media" title="gecoscc:politicas:gecoscc-ntp.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-ntp.png" class="mediaright" width="600" /></a> |

### Parámetros

| Parámetro  | Descripción                              |
|------------|------------------------------------------|
| **Server** | La dirección del servidor de tiempo NTP. |

### Implicaciones de retirar la política

Se deja de vigilar que la fecha y hora estén sincronizadas con un servidor de tiempo NTP.


