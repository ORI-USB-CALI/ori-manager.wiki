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

1. Crear el Issue:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dd4a1762-061b-4440-a8f5-af934b9c1110" />

En la imagen se muestra el botón para crear el nuevo issue, y la plantilla asginada a los QA para llenar los respectivos campos.







<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/933cc24d-ebb3-47dc-8c3b-c072200cfa94" />
