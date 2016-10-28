Políticas
=========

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


