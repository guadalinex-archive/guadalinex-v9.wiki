Políticas
=========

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


