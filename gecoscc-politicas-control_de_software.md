Control de software
-------------------

app\_config
-----------

La política **app\_config** permite establecer **configuraciones especiales** para determinadas aplicaciones.

### Asistente

|                                                                                                                                                                                                                                                                                                                                        |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-appconfig.png" class="media" title="gecoscc:politicas:gecoscc-appconfig.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-appconfig.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-package" class="wikilink1" title="gecoscc:politicas:package">package</a>

| Parámetro                     | Descripción                              |
|-------------------------------|------------------------------------------|
| **Adobe Configuración**       | Configuración especial para Adobe.       |
| **Thunderbird Configuración** | Configuración especial para Thunderbird. |
| **Firefox Configuración**     | Configuración especial para Firefox.     |
| **Java Configuración**        | Configuración especial para Java.        |

### Implicaciones de retirar la política

Se deja de vigilar que la configuración especial para cierta aplicación sea la indicada en la política.

auto\_updates
-------------

La política **auto\_updates** configura las **actualizaciones automáticas** del sistema para ciertas fechas o cuando se produzcan ciertas condiciones como inicio del sistema y apagado, inicio de la sesión y apagado, etc.

### Asistente

|                                                                                                                                                                                                                                                                                                                                              |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-autoupdates.png" class="media" title="gecoscc:politicas:gecoscc-autoupdates.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-autoupdates.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-package" class="wikilink1" title="gecoscc:politicas:package">package</a> y <a href="./gecoscc-politicas-software_sources" class="wikilink1" title="gecoscc:politicas:software_sources">software_sources</a>

Existen tres opciones para configurar cuándo en el que se harán las actualizaciones. Puede usar solo una de ellas o varias a la vez.

| Parámetro  | Descripción                                                           |
|------------|-----------------------------------------------------------------------|
| **Month**  | Número del mes o asterisco (`*`) para todos.                          |
| **Day**    | Número del día del mes o asterisco (`*`) para todos.                  |
| **Minute** | Número del minuto o asterisco (`*`) para todos.                       |
| **Hour**   | Número de la hora (en formato 24 horas) o asterisco (`*`) para todas. |

| Parámetro            | Descripción                                       |
|----------------------|---------------------------------------------------|
| **On start update?** | Establece si se actualiza al arrancar el sistema. |
| **On stop update?**  | Establece si se actualiza al apagar el sistema.   |

| Parámetro  | Descripción                 |
|------------|-----------------------------|
| **Day**    | Día de la semana.           |
| **Minute** | Minutos.                    |
| **Hour**   | Hora (en formato 24 horas). |

### Implicaciones de retirar la política

Se dejan de ejecutar las actualizaciones automáticas bajo las condiciones indicadas en la política.

package
-------

La política **package** permite instalar o desinstalar **paquetes** de software. Puede controlar el catálogo de aplicaciones disponible con la política <a href="./gecoscc-politicas-software_sources" class="wikilink1" title="gecoscc:politicas:software_sources">software_sources</a>.

### Asistente

|                                                                                                                                                                                                                                                                                                                                  |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-package.png" class="media" title="gecoscc:politicas:gecoscc-package.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-package.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-app_config" class="wikilink1" title="gecoscc:politicas:app_config">app_config</a>, <a href="./gecoscc-politicas-auto_updates" class="wikilink1" title="gecoscc:politicas:auto_updates">auto_updates</a> y <a href="./gecoscc-politicas-software_sources" class="wikilink1" title="gecoscc:politicas:software_sources">software_sources</a>

| Parámetro                   | Descripción                                     |
|-----------------------------|-------------------------------------------------|
| **Package list to remove**  | Lista de los nombres de paquetes a desinstalar. |
| **Package list to install** | Lista de los nombres de paquetes a instalar.    |

### Implicaciones de retirar la política

Se deja de vigilar que los paquetes indicados en la política estén instalados o desinstalados.

software\_sources
-----------------

La política **software\_sources** permite añadir o eliminar **repositorios de software**. Esto sirve para controlar el catálogo de aplicaciones disponibles para instalación.

Los repositorios que GECOS trae por defecto son:

|     |                                                                                                                                                                          |                   |                                     |
|-----|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------|-------------------------------------|
| deb | <a href="http://v2.gecos.guadalinex.org/ubuntu/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/ubuntu/">http://v2.gecos.guadalinex.org/ubuntu/</a> | precise           | main restricted universe multiverse |
| deb | <a href="http://v2.gecos.guadalinex.org/ubuntu/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/ubuntu/">http://v2.gecos.guadalinex.org/ubuntu/</a> | precise-updates   | main restricted universe multiverse |
| deb | <a href="http://v2.gecos.guadalinex.org/ubuntu/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/ubuntu/">http://v2.gecos.guadalinex.org/ubuntu/</a> | precise-security  | main restricted universe multiverse |
| deb | <a href="http://v2.gecos.guadalinex.org/ubuntu/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/ubuntu/">http://v2.gecos.guadalinex.org/ubuntu/</a> | precise-backports | main restricted universe multiverse |
| deb | <a href="http://v2.gecos.guadalinex.org/min/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/min/">http://v2.gecos.guadalinex.org/min/</a>          | maya              | main upstream import backport       |
| deb | <a href="http://v2.gecos.guadalinex.org/gecos/" class="uri" class="urlextern" title="http://v2.gecos.guadalinex.org/gecos/">http://v2.gecos.guadalinex.org/gecos/</a>    | v2                | main                                |

### Asistente

|                                                                                                                                                                                                                                                                                                                                                          |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| <a href="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-softwaresources.png" class="media" title="gecoscc:politicas:gecoscc-softwaresources.png"><img src="https://github.com/guadalinex-archive/guadalinex-v9/wiki/media/gecoscc/politicas/gecoscc-softwaresources.png" class="mediaright" width="600" /></a> |

### Parámetros

Políticas relacionadas: <a href="./gecoscc-politicas-auto_updates" class="wikilink1" title="gecoscc:politicas:auto_updates">auto_updates</a> y <a href="./gecoscc-politicas-package" class="wikilink1" title="gecoscc:politicas:package">package</a>

| Parámetro           | Descripción                                                                                                                                                                                                                                                                      |
|---------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Server key**      | Clave del servidor.                                                                                                                                                                                                                                                              |
| **Uri**             | Dirección de acceso al repositorio.                                                                                                                                                                                                                                              |
| **Components**      | Categorías en las que está organizado el repositorio: `main` (software soportado oficialmente), `restricted` (software soportado pero que no tiene una licencia completamente libre), `universe` (software mantenido por la comunidad), `multiverse` (software que no es libre). |
| **Repository key**  | El servidor de claves.                                                                                                                                                                                                                                                           |
| **Sources**         | Establece si añadir los fuentes de código también.                                                                                                                                                                                                                               |
| **Distribution**    | Nombre de la distribución.                                                                                                                                                                                                                                                       |
| **Repository name** | Nombre del repositorio.                                                                                                                                                                                                                                                          |

### Implicaciones de retirar la política

Se deja de vigilar que los repositorios de software indicados en la política estén añadidos o eliminados según en cada caso.


