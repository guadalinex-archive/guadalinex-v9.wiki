Políticas
=========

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


