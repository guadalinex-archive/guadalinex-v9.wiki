Políticas
=========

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


