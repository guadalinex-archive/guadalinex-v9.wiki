Políticas
=========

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


