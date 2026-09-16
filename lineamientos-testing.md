# Enfoque / Estrategia de pruebas

La estrategia de pruebas, que se fundamenta en el riesgo y las prioridades, se implementará de manera incremental, junto con la realización de los distintos sprints del proyecto. Las pruebas se realizarán a medida que las Historias de Usuario sean entregadas por el equipo de desarrollo primero comprobando que cumplan con sus criterios de aceptación y después con su integración a funcionalidades que ya han sido desarrolladas.

El enfoque general será el siguiente:

- Las pruebas se diseñarán a partir de las Historias de Usuario, criterios de aceptación y reglas de negocio.
- Cada funcionalidad será validada mediante escenarios positivos y negativos.
- Se dará mayor profundidad de prueba a las funcionalidades consideradas críticas para la operación del sistema.
- Las Historias de Usuario clasificadas como Must Have tendrán mayor prioridad y cobertura.
- Las Historias de Usuario Should Have serán validadas principalmente en sus flujos funcionales y reglas relevantes.
- Las funcionalidades Could Have serán probadas de acuerdo con la disponibilidad de tiempo y el avance del proyecto.
- Los defectos encontrados serán registrados, clasificados y comunicados al equipo de desarrollo para su corrección.
- Una vez corregido un defecto, QA realizará una nueva validación para comprobar su solución.
- A partir de los siguientes sprints se ejecutarán pruebas de regresión sobre funcionalidades ya aprobadas.
- Al finalizar el desarrollo se realizará una regresión general de los principales flujos del sistema.
- Se realizarán pruebas de aceptación con usuarios representativos cuando la disponibilidad de estos lo permita.

La estrategia se orientará principalmente a pruebas manuales, debido al contexto académico y al tamaño del proyecto. Sin embargo, podrán utilizarse herramientas de apoyo para validaciones técnicas cuando sean necesarias, además de herramientas de automatización si se cuenta con la disponibilidad suficiente para emplearlas.

# Proceso de reporte / resolución de defectos

Si en algún punto de las pruebas se encuentra un defecto que pueda afectar la calidad del software, se seguirán los siguientes pasos: 

## Creación del issue

En la siguiente imagen se muestra el botón para crear el nuevo issue, y la plantilla asginada a los QA para llenar los respectivos campos.


<img width="1000" alt="image" src="https://github.com/user-attachments/assets/dd4a1762-061b-4440-a8f5-af934b9c1110" />

Una vez en la plantilla, se llenan los datos correspondientes.

<img width="906" height="812" alt="image" src="https://github.com/user-attachments/assets/9f928fd0-6087-4967-93c0-28f4eead72dd" />

Entre ellos:

- Título del issue.
- Código de la Historia de usuario que se vio afectada.
- Descripción del issue (agregar attachments si lo ven necesario).
- Severidad / Impacto (clasifiquen el impacto del hallazgo según la escala establecida).
- El entorno de pruebas donde se encontró el issue, sea `main` o `develop`.
- Pasos para replicar el issue (agregar attachments si lo ven necesario).
- Resultado Esperado vs. Resultado Obtenido (agregar attachments si lo ven necesario).
- Datos de Prueba y Evidencias (opcional).
- Seleccionar la checkbox: **Se confirmó que la incidencia se replica de manera consistente.**

Por último, se asigna el issue al desarrollador que hizo la funcionalidad:

<img width="625" height="155" alt="image" src="https://github.com/user-attachments/assets/2f319b71-6cae-4109-976e-4648cd588719" />

## Proceso del desarrollador para arreglar el issue

Una vez asignado, el desarrollador le llegará una notificación con el issue, como se observa en la siguiente imagen:

<img width="1086" alt="image" src="https://github.com/user-attachments/assets/33b40591-f0ad-4c9e-9460-abcfa008526b" />

De forma obligatoria el desarrollador seguirá los lineamientos del branching strategy: branches que sean para `fixes` se nombrarán como: `fix/<ID_del_issue>`.

Con lo anterior, el desarrollador crea la branch en su local, corrige el defecto, hace el `push` al repositorio desde su branch, y hace el respectivo Pull Request a `develop`. Una vez hecho esto, el desarrollador tendrá que seleccionar la opción de linkear el Pull Request con el issue asignado.

<img width="1837" alt="image" src="https://github.com/user-attachments/assets/b90c3ab6-d869-432b-9b9d-6fb8ff77ff77" />

**Se usó cualquier Pull Request de ejemplo, ignorar el contenido de este.**

<img width="402" height="379" alt="image" src="https://github.com/user-attachments/assets/c1288a72-88a0-4831-8e27-449bb807d1f1" />

Una vez linkeado, el desarrollador puede dejar un comentario en el issue diciendo que ya se resolvió, como se observa en la primera imagen de la siguiente sección.

## Proceso de testing y decisión

El QA ve que el desarrollador linkeó un Pull Request con el issue, y tiene que esperar a que este sea aprobado por el Líder Técnico.


<img width="937" height="551" alt="image" src="https://github.com/user-attachments/assets/dfa116d7-5040-4fbb-897f-8b00e60e5993" />

Una vez aprobado (Merged), se repetirá el proceso de testing, donde se pueden dar los siguientes escenarios:

- Si el defecto ya no está presente, el QA puede dejar un comentario de retroalimentación, y cerrar el issue.
- Si el defecto persiste, el QA hace la retroalimentación con la evidencia, pasos, resultados esperados vs. resultados obtenidos, y no cierra el issue.
- Si se detecta un nuevo defecto, se crea un `sub-issue`, es decir, un issue hijo vinculado a su issue padre, para darle seguimiento de forma independiente, como se puede ver en la siguiente imagen:

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/288b2110-6941-4889-8bb4-c37d7b5c67c4" />

Con todo lo anterior, el proceso se repite hasta que no hayan defectos presentes en el software.




 



















