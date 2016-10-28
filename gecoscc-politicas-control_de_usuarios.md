Control de usuarios
-------------------

cert
----

La política **cert** permite instalar, configurar o eliminar certificados.

### Asistente

|                                                                                                                                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/placeholder5.png" class="media" title="placeholder5.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/placeholder5.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-network" class="wikilink1" title="gecoscc:politicas:network">network</a> y <a href="./gecoscc-politicas-web_browser" class="wikilink1" title="gecoscc:politicas:web_browser">web_browser</a>

| Parámetro  | Descripción   |
|------------|---------------|
| Parámetro1 | Descripción1. |
| Parámetro2 | Descripción2. |
| Parámetro3 | Descripción3. |

### Implicaciones de retirar la política

Se deja de vigilar que los certificados indicados estén configurados.

Desktop\_Background
-------------------

La política **Desktop\_Background** permite establecer una imagen como **fondo de escritorio**.

### Asistente

|                                                                                                                                                                                                                                                                                                                                           |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-background.png" class="media" title="gecoscc:politicas:gecoscc-background.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-background.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-screensaver" class="wikilink1" title="gecoscc:politicas:screensaver">screensaver</a>

| Parámetro        | Descripción                                             |
|------------------|---------------------------------------------------------|
| **Desktop File** | Ruta del fichero que se usará como fondo de escritorio. |

### Implicaciones de retirar la política

Se deja de vigilar que el fondo de escritorio sea el que se indicó en la política, aunque no se retira.

desktop\_control\_panel
-----------------------

La política **desktop\_control\_panel** permite añadir o eliminar **microaplicaciones al panel de control**.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                       |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-desktopcontrol.png" class="media" title="gecoscc:politicas:gecoscc-desktopcontrol.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-desktopcontrol.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-desktop_menu" class="wikilink1" title="gecoscc:politicas:desktop_menu">desktop_menu</a>

| Parámetro         | Descripción                                                                                            |
|-------------------|--------------------------------------------------------------------------------------------------------|
| **Desktop Files** | Nombres de los ficheros de tipo `.desktop` (sin incluir dicha extensión) a añadir al panel de control. |

Puede añadir todos los que desee.

### Implicaciones de retirar la política

Se deja de vigilar que las microaplicaciones indicadas en la política estén añadidas o eliminadas al panel de control según el caso.

Desktop\_Menu
-------------

La política **Desktop\_Menu** permite modificar las entradas del **menú de aplicaciones**.

### Asistente

|                                                                                                                                                                                                                                                                                                                                              |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-desktopmenu.png" class="media" title="gecoscc:politicas:gecoscc-desktopmenu.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-desktopmenu.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-desktop_control_panel" class="wikilink1" title="gecoscc:politicas:desktop_control_panel">desktop_control_panel</a> y <a href="./gecoscc-politicas-user_launchers" class="wikilink1" title="gecoscc:politicas:user_launchers">user_launchers</a>

| Parámetro         | Descripción                                                                                                |
|-------------------|------------------------------------------------------------------------------------------------------------|
| **Desktop Files** | Nombres de los ficheros de tipo `.desktop` (sin incluir dicha extensión) a añadir al menú de aplicaciones. |

Puede añadir todos los que desee.

### Implicaciones de retirar la política

Se deja de vigilar que el menú de aplicaciones tenga las entradas indicadas en la política.

file\_browser
-------------

La política **file\_browser** permite configurar el **navegador de archivos**. Puede definir el número de clics para abrir archivos, el comportamiento de la papelera y la vista de ficheros entre otros.

### Asistente

|                                                                                                                                                                                                                                                                                                                                              |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-filebrowser.png" class="media" title="gecoscc:politicas:gecoscc-filebrowser.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-filebrowser.png" class="mediaright" width="600" /></a> |

### Parámetros

| Parámetro                        | Descripción                                                                                     |
|----------------------------------|-------------------------------------------------------------------------------------------------|
| **Click policy**                 | Número de clics para realizar una acción, puede ser único o doble clic.                         |
| **Confirm trash?**               | Establece si se pide confirmación a la hora de vaciar la papelera.                              |
| **Show hidden files?**           | Establece si se muestran los ficheros ocultos.                                                  |
| **Show search icon on toolbar?** | Establece si se muestra el botón para búsquedas en la interfaz.                                 |
| **Folder viewer**                | Determina la vista de los ficheros y directorios, puede ser: vista de iconos, lista o compacta. |

### Implicaciones de retirar la política

Se deja de vigilar que la configuración del navegador de archivos sean los indicados en la política.

folder\_sharing
---------------

La política **folder\_sharing** establece si un usuario puede o no **compartir recursos** en red.

### Asistente

|                                                                                                                                                                                                                                                                                                                                  |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-sharing.png" class="media" title="gecoscc:politicas:gecoscc-sharing.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-sharing.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-user_shared_folders" class="wikilink1" title="gecoscc:politicas:user_shared_folders">user_shared_folders</a> y <a href="./gecoscc-politicas-user_mount" class="wikilink1" title="gecoscc:politicas:user_mount">user_mount</a>

| Parámetro      | Descripción                                                        |
|----------------|--------------------------------------------------------------------|
| **Can share?** | Casilla para marcar si el usuario puede compartir recursos en red. |

### Implicaciones de retirar la política

Se deja de vigilar que el usuario pueda o no compartir recursos en red.

folder\_sync
------------

La política **folder\_sync** permite **sincronizar** los contenidos locales de un usuario con una unidad en red.

### Asistente

|                                                                                                                                                                                                                                                                                                                                           |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-foldersync.png" class="media" title="gecoscc:politicas:gecoscc-foldersync.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-foldersync.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-local_file" class="wikilink1" title="gecoscc:politicas:local_file">local_file</a>

| Parámetro         | Descripción                                                  |
|-------------------|--------------------------------------------------------------|
| **Remote folder** | La carpeta destino donde sincronizar los contenidos locales. |

### Implicaciones de retirar la política

Se deja de vigilar que los contenidos del usuario y la unidad en red estén sincronizados.

screensaver
-----------

La política **screensaver** permite **establecer un salvapantallas**, el retardo y si hay bloqueo con contraseña.

### Asistente

|                                                                                                                                                                                                                                                                                                                                              |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-screensaver.png" class="media" title="gecoscc:politicas:gecoscc-screensaver.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-screensaver.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-desktop_background" class="wikilink1" title="gecoscc:politicas:desktop_background">desktop_background</a>

| Parámetro         | Descripción                                                                             |
|-------------------|-----------------------------------------------------------------------------------------|
| **Idle Enable?**  | Casilla para establecer si el salvapantallas aparece tras cierto tiempo de inactividad. |
| **Idle Delay**    | Tiempo de inactividad que debe transcurrir para que aparezca el salvapantallas.         |
| **Lock Enabled?** | Casilla para establecer si se bloquea la pantalla.                                      |
| **Lock Delay**    | Tiempo que debe transcurrir para bloquear la pantalla.                                  |

### Implicaciones de retirar la política

Se deja de vigilar que el salvapantallas y su configuración sean los indicados en la política.

shutdown\_options
-----------------

La política **shutdown\_options** permite establecer las acciones disponibles al intentar **apagar** el puesto de trabajo.

### Asistente

|                                                                                                                                                                                                                                                                                                                                     |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-shutdown.png" class="media" title="gecoscc:politicas:gecoscc-shutdown.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-shutdown.png" class="mediaright" width="600" /></a> |

### Parámetros

| Parámetro   | Descripción                                                                                       |
|-------------|---------------------------------------------------------------------------------------------------|
| **Options** | Establece la opción u opciones a mostrar en el menú de apagado: apagado, reinicio, cerrar sesión. |

### Implicaciones de retirar la política

Se deja de vigilar que las opciones de apagado indicadas en la política se muestran en el menú de apagado.

Autostart\_applications
-----------------------

La política **Autostart\_applications** permite añadir **aplicaciones al inicio**.

### Asistente

|                                                                                                                                                                                                                                                                                                                                        |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-autostart.png" class="media" title="gecoscc:politicas:gecoscc-autostart.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-autostart.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-scripts_launch" class="wikilink1" title="gecoscc:politicas:scripts_launch">scripts_launch</a>

| Parámetro    | Descripción                                                                                                              |
|--------------|--------------------------------------------------------------------------------------------------------------------------|
| **Desktops** | Nombres de los ficheros de tipo `.desktop` (sin incluir dicha extensión) de las aplicaciones a lanzar durante el inicio. |

Puede incluir todas las que desee.

### Implicaciones de retirar la política

Se deja de lanzar al inicio las aplicaciones indicadas en la política.

User\_Launchers
---------------

La política **User\_Launchers** permite establecer **lanzadores de aplicaciones** en el escritorio.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                    |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-userlaunchers.png" class="media" title="gecoscc:politicas:gecoscc-userlaunchers.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-userlaunchers.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-desktop_control_panel" class="wikilink1" title="gecoscc:politicas:desktop_control_panel">desktop_control_panel</a> y <a href="./gecoscc-politicas-desktop_menu" class="wikilink1" title="gecoscc:politicas:desktop_menu">desktop_menu</a>

| Parámetro     | Descripción                                                                                                              |
|---------------|--------------------------------------------------------------------------------------------------------------------------|
| **Launchers** | Nombres de los ficheros de tipo `.desktop` (sin incluir dicha extensión) de las aplicaciones a colocar en el escritorio. |

Puede añadir tantos como desee.

### Implicaciones de retirar la política

Se deja de vigilar que los lanzadores indicados en la política estén en el escritorio pero no se eliminan.

user\_mount
-----------

La política **user\_mount** permite establecer si un usuario puede o no acceder a **unidades de almacenamiento externas**.

### Asistente

|                                                                                                                                                                                                                                                                                                                                        |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-usermount.png" class="media" title="gecoscc:politicas:gecoscc-usermount.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-usermount.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-folder_sharing" class="wikilink1" title="gecoscc:politicas:folder_sharing">folder_sharing</a>

| Parámetro      | Descripción                                                                              |
|----------------|------------------------------------------------------------------------------------------|
| **Can Mount?** | Casilla que establece si el usuario puede acceder a unidades de almacenamiento externas. |

### Implicaciones de retirar la política

Se deja de vigilar si el usuario puede acceder o no a unidades de almacenamiento externas.

user\_shared\_folders
---------------------

La política **user\_shared\_folders** permite mostrar atajos a los **recursos compartidos** de la red.

### Asistente

|                                                                                                                                                                                                                                                                                                                                                    |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-sharedfolders.png" class="media" title="gecoscc:politicas:gecoscc-sharedfolders.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-sharedfolders.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-folder_sharing" class="wikilink1" title="gecoscc:politicas:folder_sharing">folder_sharing</a>

| Parámetro | Descripción                                         |
|-----------|-----------------------------------------------------|
| **Name**  | Nombre del atajo al recurso.                        |
| **Uri**   | Dirección donde el recurso se encuentra disponible. |

Puede añadir tantos como desee.

### Implicaciones de retirar la política

Se deja de vigilar que los atajos a los recursos compartidos indicados en la política estén presentes.

web\_browser
------------

La política **web\_browser** permite definir favoritos, página de inicio, plugins, certificados y diversas opciones de **configuración del navegador**.

### Asistente

|                                                                                                                                                                                                                                                                   |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/placeholder5.png" class="media" title="placeholder5.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/placeholder5.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-cert" class="wikilink1" title="gecoscc:politicas:cert">cert</a> y <a href="./gecoscc-politicas-network" class="wikilink1" title="gecoscc:politicas:network">network</a>

| Parámetro  | Descripción   |
|------------|---------------|
| Parámetro1 | Descripción1. |
| Parámetro2 | Descripción2. |
| Parámetro3 | Descripción3. |

### Implicaciones de retirar la política

Se deja de vigilar que la configuración del navegador indicada en la política siga presente.


