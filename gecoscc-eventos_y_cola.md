Eventos y cola
==============

GECOS Centro de Control mantiene un registro de **eventos y cola** visible en la parte inferior izquierda de la interfaz. Podrá ver las políticas, los elementos a los que afectan y su estado.

Dispone de dos botones, uno para actualizar el progreso y otro para ampliar la zona a pantalla completa. Si pulsa en este último, podrá observar el registro con todos sus campos y una serie de filtros que le ayudarán a conocer de un vistazo el estado de la red.

Los **filtros** permiten separar las entradas del registro en las siguientes categorías:

-   **Todas las tareas**: todas juntas.

-   **Tareas en proceso**: aquellas que todavía no se han aplicado.

-   **Tareas terminadas**: las que han acabado satisfactoriamente.

-   **Errores en tareas**: útil para saber cuáles no han podido aplicarse y el error devuelto.

Los **campos** disponibles en cada filtro son:

-   **Emiter node**: <a href="./gecoscc-elementos" class="wikilink1" title="gecoscc:elementos">elemento</a> al que se le ha asignado la política.

-   **Administrator**: nombre de usuario del <a href="./gecoscc-administradores" class="wikilink1" title="gecoscc:administradores">administrador</a> que ha asignado la política.

-   **Computer/User**: puesto de trabajo o usuario afectado por la política.

-   **Policy**: la <a href="./gecoscc-politicas" class="wikilink1" title="gecoscc:politicas">política</a> asignada.

-   **Trace**: fecha y hora de la última actividad de esta tarea.

Colores e iconos
----------------

Se emplean **colores e iconos** para que sea fácilmente diferenciable el estado de cada tarea:

| Color               | Significado                                        |
|---------------------|----------------------------------------------------|
| **Verde**           | La tarea ha terminado con éxito.                   |
| **Blanco/Amarillo** | La tarea se encuentra siendo enviada o en proceso. |
| **Rojo**            | Ha habido un error al aplicar la tarea.            |

| Icono     | Significado                                             |
|-----------|---------------------------------------------------------|
| **Reloj** | La tarea ha sido encolada pero aún no ha sido aplicada. |
| **Tick**  | La tarea ha sido aplicada.                              |
| **Aspa**  | La tarea no ha podido ser aplicada por un error.        |

Particularidades
----------------

Para entender el funcionamiento de la zona de eventos y cola, conviene conocer las siguientes **particularidades**:

-   Si se asigna una política a una unidad organizativa que no contiene puestos ni usuarios a los que se le pueda aplicar, la política no aparecerá.

-   Cuando una política se aplica a una unidad organizativa, grupo, etc, aparecerán varias líneas, una por cada puesto o usuario afectado.

-   Todos los administradores pueden ver el listado de eventos y tareas del resto de unidades organizativas aunque no tengan privilegios sobre ellas.


