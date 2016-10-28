Políticas
=========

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


