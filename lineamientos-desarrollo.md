# Objetivo

Esta sección define los lineamientos técnicos y de colaboración que deben seguir los integrantes del equipo de desarrollo de **ORI Manager** durante el ciclo de desarrollo del proyecto.

El objetivo es establecer una forma de trabajo común que permita:

- Mantener un historial de cambios claro y trazable.
- Reducir errores derivados de flujos de Git inconsistentes.
- Estandarizar la creación y gestión de ramas.
- Mantener convenciones uniformes para los commits.
- Definir el proceso obligatorio de revisión mediante Pull Requests.
- Establecer criterios claros para la revisión de código y validación por QA.
- Garantizar que los cambios integrados cumplan los criterios mínimos de calidad antes de llegar a `develop` o `main`.
- Evitar operaciones destructivas o modificaciones directas sobre ramas protegidas.

Estos lineamientos aplican a todos los desarrolladores que contribuyan al repositorio de ORI Manager.

Cualquier excepción al flujo definido debe ser previamente acordada con el **Líder Técnico**.

## Contenido

- [Estrategia de ramas](#git-branching-strategy)
- [Convenciones de commits](#commit-conventions)
- [Política de Pull Requests](#pull-request-policy)
- [Proceso de revisión por QA](#proceso-de-revisión-por-qa)
- [Requisitos de entrega](#requisitos-de-entrega)

---

# Git Branching Strategy

ORI Manager utiliza un flujo de trabajo basado en ramas con dos ramas permanentes y protegidas: `main` y `develop`.

El objetivo de esta estrategia es mantener aislado el trabajo en desarrollo, permitir su validación antes de llegar a producción y conservar un historial de Git claro y trazable.

## Ramas principales

### `main`

Representa el estado actualmente liberado en **Producción**.

Características:

- Debe contener únicamente código previamente validado.
- No se permiten commits ni push directos.
- Los cambios llegan mediante Pull Request.
- Los releases se realizan desde `develop`.
- Los Pull Requests de `develop` hacia `main` se integran mediante **Create a merge commit**.
- Su despliegue a Producción se realiza de forma controlada.

### `develop`

Es la rama principal de integración del equipo y representa el estado desplegado en **Staging**.

Características:

- Es la base para crear las ramas de trabajo.
- Recibe los cambios desarrollados por el equipo mediante Pull Request.
- No se permiten commits ni push directos.
- Todo cambio debe pasar por los checks y revisiones configurados en GitHub.
- Los Pull Requests provenientes de ramas de trabajo se integran normalmente mediante **Squash and merge**.

## Ramas de trabajo

Todas las ramas de trabajo se crean a partir de `develop` y regresan a `develop` mediante Pull Request.

Se utilizan los siguientes prefijos:

### `feature/`

Para implementar nuevas funcionalidades asociadas a una historia de usuario, tarea funcional o capacidad nueva.

Ejemplos:

```text
feature/registrar-solicitud-convenio
feature/busqueda-aliados
```

---

# Commit Conventions

ORI Manager utiliza la convención **Conventional Commits** para mantener un historial de cambios claro, consistente y fácil de interpretar.

Todos los commits realizados en las ramas de trabajo deben utilizar el siguiente formato:

```text
<tipo>(<alcance opcional>): <descripción corta>

[cuerpo opcional]

[pie opcional]
```

Ejemplo:

```text
feat(solicitudes): agregar registro inicial de convenio
```

## Tipos permitidos

### `feat`

Se utiliza cuando se agrega una nueva funcionalidad o capacidad al sistema.

Ejemplos:

```text
feat(aliados): agregar búsqueda por NIT
feat(solicitudes): crear formulario de solicitud
```

### `fix`

Se utiliza para corregir un error o comportamiento incorrecto.

Ejemplos:

```text
fix(frontend): evitar envío duplicado del formulario
fix(convenios): corregir validación de fecha de vencimiento
```

### `refactor`

Se utiliza cuando se modifica la estructura interna del código sin agregar funcionalidades ni corregir errores visibles para el usuario.

Ejemplo:

```text
refactor(backend): separar lógica de convenios en servicio
```

### `docs`

Se utiliza para cambios exclusivamente relacionados con documentación.

Ejemplos:

```text
docs: actualizar guía de desarrollo
docs(git): documentar estrategia de ramas
```

### `test`

Se utiliza para agregar, modificar o corregir pruebas.

Ejemplo:

```text
test(aliados): agregar pruebas de validación de NIT
```

### `style`

Se utiliza para cambios de formato que no modifican el comportamiento del código.

Por ejemplo:

- Formato del código.
- Espacios o saltos de línea.
- Organización realizada por herramientas automáticas.
- Correcciones puramente estilísticas.

Ejemplo:

```text
style(frontend): aplicar formato al formulario de solicitudes
```

### `perf`

Se utiliza para cambios cuyo objetivo principal es mejorar el rendimiento.

Ejemplo:

```text
perf(backend): reducir consultas en listado de convenios
```

### `build`

Se utiliza para cambios relacionados con dependencias, herramientas de construcción o configuración del proceso de build.

Ejemplos:

```text
build(backend): agregar dependencia de validación
build(frontend): actualizar dependencias de Vite
```

Cuando se modifiquen dependencias, deben versionarse también los archivos correspondientes del gestor de paquetes.

Backend:

```text
pyproject.toml
uv.lock
```

Frontend:

```text
package.json
package-lock.json
```

Los archivos de bloqueo (`uv.lock` y `package-lock.json`) no deben editarse manualmente.

### `ci`

Se utiliza para cambios relacionados con integración continua, GitHub Actions o automatizaciones del pipeline.

Ejemplos:

```text
ci: agregar validación de frontend
ci: actualizar versión de setup-uv
```

### `chore`

Se utiliza para tareas técnicas o de mantenimiento que no encajan en las categorías anteriores y que no modifican directamente una funcionalidad del producto.

Ejemplos:

```text
chore(devcontainer): actualizar configuración del entorno
chore(infra): ajustar configuración de Render
```

## Alcance (`scope`)

El alcance es opcional, pero se recomienda utilizarlo cuando permita identificar rápidamente el área o módulo afectado.

Algunos ejemplos de alcance son:

```text
backend
frontend
db
infra
ci
devcontainer
aliados
convenios
solicitudes
```

Ejemplos:

```text
feat(aliados): agregar consulta por documento
fix(db): corregir configuración de conexión
chore(devcontainer): actualizar configuración de desarrollo
```

No es necesario utilizar un alcance cuando el cambio afecta al proyecto de forma general.

Ejemplos:

```text
docs: actualizar guía del proyecto
ci: actualizar pipeline principal
```

## Reglas para la descripción

La descripción del commit debe:

- Ser breve y específica.
- Indicar claramente qué cambia.
- Escribirse en minúscula después de `:`.
- Evitar mensajes genéricos.
- No terminar en punto.

Ejemplo correcto:

```text
fix(solicitudes): validar correo del solicitante
```

Ejemplos que deben evitarse:

```text
fix
changes
update
cambios finales
arreglos
final
final2
```

## Cuerpo del commit

Cuando el cambio requiera mayor contexto, puede agregarse un cuerpo separado del encabezado por una línea en blanco.

Ejemplo:

```text
fix(convenios): corregir cálculo de vigencia

Se ajusta la comparación de fechas para evitar que un convenio
sea marcado como vencido durante su último día de vigencia.
```

El cuerpo debe explicar principalmente **por qué se realizó el cambio** cuando esto no sea evidente a partir del código.

## Referencias a Issues o tareas

Cuando corresponda, el commit puede incluir referencias a Issues de GitHub.

Ejemplo:

```text
fix(aliados): evitar registros duplicados

Closes #42
```

La relación principal entre una Historia de Usuario, tarea o Issue y el cambio realizado debe mantenerse también en el Pull Request.

## Cambios incompatibles

Cuando un cambio introduzca una modificación incompatible con un comportamiento previamente existente, debe marcarse explícitamente.

Puede utilizarse `!` después del tipo o alcance:

```text
feat(api)!: modificar estructura de respuesta de convenios
```

También puede utilizarse el pie:

```text
BREAKING CHANGE: la respuesta del endpoint cambia su estructura.
```

Los cambios incompatibles deben ser revisados cuidadosamente antes de integrarse.

## Convención para títulos de Pull Request

Los Pull Requests provenientes de ramas de trabajo también deben utilizar la convención **Conventional Commits** en su título.

Ejemplo:

```text
feat(solicitudes): implementar registro inicial de convenio
```

Esto es especialmente importante porque los Pull Requests normales hacia `develop` se integran mediante **Squash and merge**.

Por esta razón, el título del Pull Request representa el cambio lógico que posteriormente quedará registrado en el historial de `develop`.

El flujo esperado es:

```text
Título del Pull Request
        ↓
Conventional Commit
        ↓
Squash and merge
        ↓
Commit limpio en develop
```

## Regla general

Un commit debe representar un cambio lógico, relacionado y entendible.

Se debe evitar agrupar modificaciones que no tengan relación entre sí dentro del mismo commit.

Antes de realizar un commit, el desarrollador debe revisar:

```bash
git status
git diff
```

Esto permite verificar que únicamente se estén incluyendo los archivos correspondientes al cambio realizado.

---

# Pull Request Policy

En ORI Manager, todo cambio que deba integrarse a una rama protegida debe realizarse mediante un **Pull Request (PR)**.

No se permiten commits ni `push` directos sobre `develop` o `main`.

El objetivo de esta política es garantizar que todo cambio sea revisado, validado automáticamente y trazable antes de incorporarse a las ramas compartidas del proyecto.

## Principios generales

Todo Pull Request debe:

- Tener un propósito específico y claramente definido.
- Contener únicamente cambios relacionados con dicho propósito.
- Estar asociado a una Historia de Usuario, tarea o Issue cuando corresponda.
- Utilizar un título siguiendo la convención **Conventional Commits**.
- Completar la plantilla de Pull Request.
- Pasar satisfactoriamente los checks automatizados configurados.
- Contar con las aprobaciones requeridas.
- Tener resueltas todas las conversaciones de revisión antes del merge.
- No contener credenciales, secretos, tokens ni información sensible.
- No introducir cambios adicionales ajenos al alcance del PR.

## Flujo normal de Pull Request

Las ramas de trabajo deben integrarse de la siguiente manera:

```text
feature/*
fix/*
refactor/*
chore/*
docs/*
test/*
     │
     ▼
Pull Request
     │
     ▼
develop
```

Estos Pull Requests se integran normalmente mediante:

```text
Squash and merge
```

El objetivo es que todo el trabajo realizado en una rama quede representado como un único cambio lógico dentro de `develop`.

## Pull Request de release

Cuando el contenido de `develop` haya sido validado y esté listo para pasar a Producción, se crea un Pull Request:

```text
develop
   │
   ▼
 main
```

Este tipo de Pull Request debe integrarse mediante:

```text
Create a merge commit
```

No debe utilizarse `Squash and merge`, ya que se debe preservar la relación histórica entre `develop` y `main`.

## Pull Request de sincronización entre ramas principales

Cuando sea necesario sincronizar la historia de `main` nuevamente hacia `develop`, también debe utilizarse:

```text
Create a merge commit
```

Estas sincronizaciones no deben introducir cambios funcionales adicionales.

## Título del Pull Request

El título debe seguir la convención **Conventional Commits**:

```text
<tipo>(<alcance opcional>): <descripción corta>
```

Ejemplos:

```text
feat(solicitudes): implementar registro inicial de convenio
fix(aliados): evitar registros duplicados
refactor(backend): separar lógica de convenios
docs(git): actualizar estrategia de ramas
chore(devcontainer): actualizar configuración del entorno
```

Se deben evitar títulos genéricos como:

```text
Cambios
Update
Fix
Develop
Final
Cambios nuevos
```

El título es especialmente importante en los Pull Requests hacia `develop`, ya que al utilizar **Squash and merge** este título representa el cambio lógico que quedará registrado en el historial de la rama.

## Alcance del Pull Request

Un Pull Request debe representar un único cambio lógico.

Se deben evitar PR que mezclen, por ejemplo:

- Una nueva funcionalidad.
- Un refactor no relacionado.
- Cambios de infraestructura.
- Actualizaciones de dependencias no necesarias para la tarea.
- Correcciones de otros módulos sin relación con el objetivo original.

Si durante el desarrollo se identifica otro cambio que no pertenece al alcance de la tarea, debe crearse otra rama, tarea o Pull Request.

Esto facilita:

- La revisión del código.
- La identificación de errores.
- La trazabilidad.
- Los rollbacks.
- La comprensión del historial del proyecto.

## Estado Draft

Un desarrollador puede abrir un Pull Request como **Draft** cuando el trabajo aún no esté terminado pero quiera:

- Dar visibilidad al avance.
- Solicitar orientación.
- Validar una aproximación técnica.
- Recibir comentarios tempranos.

Un Pull Request no debe marcarse como listo para revisión mientras:

- El desarrollo esté incompleto.
- Los tests conocidos estén fallando.
- Existan errores de lint o build.
- Haya cambios temporales o de depuración.
- El desarrollador conozca problemas pendientes que impidan su integración.

## Requisitos antes del merge

Antes de integrar un Pull Request deben cumplirse todos los requisitos configurados para la rama protegida.

### Aprobación

Se requiere al menos **una aprobación** antes del merge.

Cuando los archivos modificados estén cubiertos por `CODEOWNERS`, la revisión correspondiente debe ser realizada por un **Code Owner autorizado**.

Actualmente la propiedad técnica del repositorio se encuentra definida mediante el equipo responsable de liderazgo técnico.

### Checks automatizados

Los checks requeridos deben finalizar correctamente.

Actualmente el proyecto valida, entre otros:

```text
Backend CI
Frontend CI
CodeQL
```

Dependiendo del área modificada, estos procesos pueden incluir:

- Tests del backend.
- Validaciones del frontend.
- Build.
- Linting.
- Análisis estático.
- Análisis de seguridad.
- Validación de dependencias.

No debe realizarse el merge mientras exista un check obligatorio fallando.

### Rama actualizada

Cuando GitHub indique que la rama debe actualizarse con respecto a la rama objetivo, el desarrollador debe actualizarla antes de realizar el merge.

No se deben ignorar conflictos ni forzar la integración.

### Conversaciones resueltas

Todas las conversaciones de revisión deben estar resueltas antes del merge.

Una conversación debe marcarse como resuelta únicamente cuando:

- El cambio solicitado haya sido realizado.
- Se haya explicado y aceptado una alternativa.
- El revisor confirme que la observación ya fue atendida.

No se deben resolver conversaciones únicamente para habilitar el botón de merge.

## Revisión del código

Durante la revisión deben evaluarse, cuando corresponda:

- Cumplimiento de los criterios de aceptación.
- Claridad y mantenibilidad del código.
- Cumplimiento de la arquitectura definida.
- Manejo adecuado de errores.
- Seguridad.
- Pruebas.
- Uso correcto de dependencias.
- Cambios de base de datos.
- Compatibilidad con el resto del sistema.
- Ausencia de código temporal o de depuración.
- Alcance del cambio.

La aprobación de un Pull Request implica que el revisor considera que el cambio puede integrarse de forma segura a la rama objetivo.

## Política de cambios después de una aprobación

Si después de recibir una aprobación se agregan nuevos commits o cambios significativos al Pull Request, este debe ser revisado nuevamente.

Una aprobación previa no debe considerarse válida automáticamente para código que no fue revisado.

GitHub puede invalidar aprobaciones anteriores cuando se incorporen nuevos cambios, de acuerdo con las reglas configuradas en las ramas protegidas.

## Plantilla de Pull Request

Todo Pull Request debe completar la plantilla definida por el proyecto.

La descripción no debe dejarse con los textos de ejemplo sin diligenciar.

La plantilla recomendada es:

```markdown
## Resumen

Describe brevemente qué cambia este Pull Request y por qué es necesario.

## Historia de Usuario / Issue relacionado

Closes #

Indicar la Historia de Usuario, tarea o Issue relacionado cuando corresponda.

## Tipo de cambio

- [ ] Nueva funcionalidad
- [ ] Corrección de error
- [ ] Refactor
- [ ] Documentación
- [ ] Infraestructura / configuración
- [ ] Tests
- [ ] Dependencias / build
- [ ] CI/CD

## Área afectada

- [ ] Frontend
- [ ] Backend
- [ ] Base de datos
- [ ] Infraestructura / DevOps
- [ ] Documentación
- [ ] CI/CD

## Validación realizada

Describe las pruebas o verificaciones realizadas.

Ejemplos:

- Tests ejecutados.
- Validaciones manuales.
- Endpoints probados.
- Build realizado.
- Linting ejecutado.
- Migraciones verificadas.

## Consideraciones adicionales

Indicar aquí, cuando corresponda:

- Nuevas dependencias.
- Migraciones de base de datos.
- Cambios de configuración.
- Variables de entorno nuevas o modificadas.
- Riesgos conocidos.
- Consideraciones para despliegue.

Si no aplica, indicar:

No aplica.

## Checklist

- [ ] El proyecto funciona correctamente en el entorno local.
- [ ] Los tests relacionados con el cambio pasan correctamente.
- [ ] El linting y los análisis estáticos pasan correctamente.
- [ ] El build correspondiente se ejecuta correctamente.
- [ ] No se incluyeron credenciales, secretos ni información sensible.
- [ ] No se agregaron archivos ajenos al propósito del Pull Request.
- [ ] Las dependencias fueron gestionadas mediante las herramientas oficiales del proyecto.
- [ ] Los archivos de bloqueo de dependencias no fueron editados manualmente.
- [ ] La documentación fue actualizada cuando era necesario.
- [ ] El Pull Request cumple los criterios de aceptación de la tarea o Historia de Usuario.
```

## Estrategia de merge

La estrategia depende del origen y destino del Pull Request.

| Flujo | Estrategia |
|---|---|
| Rama de trabajo → `develop` | **Squash and merge** |
| `develop` → `main` | **Create a merge commit** |
| `main` → `develop` | **Create a merge commit** |

Regla rápida:

```text
Integración de trabajo
→ Squash and merge

Sincronización o release entre ramas principales
→ Create a merge commit
```

No debe seleccionarse un método de merge diferente únicamente por preferencia personal.

## Acciones no permitidas

Dentro del flujo normal de desarrollo no se debe:

- Hacer `push` directo a `develop`.
- Hacer `push` directo a `main`.
- Realizar merge ignorando checks fallidos.
- Omitir deliberadamente las revisiones requeridas.
- Forzar una rama protegida.
- Resolver conflictos aceptando cambios sin revisarlos.
- Hacer merge de código que contiene secretos.
- Utilizar `Squash and merge` para un release `develop → main`.
- Utilizar `Squash and merge` para sincronizaciones `main → develop`.
- Integrar cambios adicionales que no fueron incluidos en la revisión original.

## Responsabilidad del autor

Antes de solicitar una revisión, el autor del Pull Request es responsable de revisar su propio cambio.

Como mínimo debe comprobar:

```bash
git status
git diff
```

y ejecutar las validaciones aplicables al área modificada.

El Pull Request debe considerarse listo para revisión únicamente cuando el desarrollador considere que el cambio está preparado para ser integrado.

## Regla general

El objetivo de un Pull Request no es únicamente obtener permiso para hacer merge.

Un Pull Request constituye el punto formal de:

```text
trazabilidad
+
revisión técnica
+
validación automática
+
discusión
+
aprobación
+
integración
```

Todo cambio que llegue a `develop` o `main` debe haber pasado por este proceso.

---

# Proceso de revisión por QA

Una vez que un cambio ha sido revisado, aprobado e integrado en `develop`, este queda disponible en el entorno de **Staging** para ser validado por el equipo de Control de Calidad (QA).

El objetivo de esta etapa es comprobar que la implementación cumple los criterios de aceptación definidos en la Historia de Usuario, tarea o requerimiento correspondiente antes de que pueda formar parte de un release hacia Producción.

## Flujo general

El proceso de validación sigue el siguiente flujo:

```text
Rama de trabajo
      │
      ▼
Pull Request
      │
      ▼
develop
      │
      ▼
Staging
      │
      ▼
Validación QA
   ┌───────┴────────┐
   │                │
   ▼                ▼
Aprobado        Incidencia
                    │
                    ▼
                 Issue QA
                    │
                    ▼
                  fix/*
                    │
                    ▼
              Pull Request
                    │
                    ▼
                 develop
                    │
                    ▼
                 Staging
                    │
                    ▼
                 Re-test QA
```

## 1. Disponibilidad en Staging

QA inicia la validación cuando el cambio se encuentra integrado en `develop` y desplegado correctamente en el entorno de Staging.

Antes de comenzar las pruebas debe verificarse que:

- El despliegue en Staging haya finalizado correctamente.
- La funcionalidad que se desea validar esté disponible.
- No existan errores conocidos que impidan ejecutar las pruebas.
- La Historia de Usuario o tarea tenga criterios de aceptación definidos.

La rama `develop` representa el estado integrado del proyecto que se valida en Staging.

## 2. Validación funcional

QA debe validar la funcionalidad con base en los criterios de aceptación definidos en la Historia de Usuario, tarea o requerimiento original.

La validación puede incluir, según corresponda:

- Flujo principal de la funcionalidad.
- Casos alternativos.
- Validaciones de datos.
- Manejo de errores.
- Restricciones de negocio.
- Permisos y roles.
- Integración entre frontend y backend.
- Persistencia de datos.
- Pruebas de regresión relacionadas con el cambio.
- Comportamiento esperado de la interfaz.

La aprobación de QA debe basarse en los criterios definidos y no únicamente en que la funcionalidad "parezca funcionar".

## 3. Resultado satisfactorio

Si la funcionalidad cumple los criterios de aceptación y no se identifican incidencias que impidan su entrega, QA registra la validación como satisfactoria.

La Historia de Usuario o ticket correspondiente puede entonces marcarse como:

```text
Aprobado por QA
```

o con el estado equivalente utilizado por el equipo para indicar que la funcionalidad fue validada correctamente en Staging.

La aprobación de QA indica que el cambio puede formar parte de un futuro release hacia Producción.

La aprobación de QA no implica que el cambio sea desplegado inmediatamente a Producción.

## 4. Reporte de incidencias

Si QA identifica un comportamiento incorrecto, debe registrar una incidencia mediante el template de GitHub:

```text
Reporte de Incidencia (QA)
```

La incidencia debe contener la información suficiente para permitir que el desarrollador pueda reproducir y comprender el problema.

Como mínimo debe incluir:

- Historia de Usuario relacionada.
- Descripción clara del problema.
- Severidad o impacto.
- Entorno donde fue identificado.
- Pasos para reproducirlo.
- Resultado esperado.
- Resultado obtenido.
- Evidencias cuando sean necesarias.

Cuando sea posible, también debe vincularse:

- El Pull Request que introdujo la funcionalidad.
- La Historia de Usuario o tarea original.
- Otros Issues relacionados.

No deben incluirse en los Issues:

- Contraseñas.
- Tokens.
- Credenciales reales.
- Secrets.
- Cadenas de conexión.
- Información sensible.

## 5. Clasificación de la incidencia

QA debe clasificar la severidad de acuerdo con el impacto del hallazgo.

### Bloqueante

Impide continuar con las pruebas o imposibilita utilizar una funcionalidad crítica.

Una incidencia bloqueante impide considerar la funcionalidad lista para release.

### Alta

Afecta una funcionalidad crítica y no existe una alternativa razonable para continuar el flujo.

### Media

Afecta una funcionalidad no crítica o existe una alternativa temporal para continuar.

### Baja

Corresponde a defectos menores que no impiden utilizar la funcionalidad, por ejemplo:

- Detalles visuales.
- Textos incorrectos.
- Problemas menores de presentación.

La severidad ayuda a establecer la prioridad de atención, pero no reemplaza la priorización realizada por el equipo.

## 6. Corrección de una incidencia

Cuando una incidencia requiere corrección de código, el desarrollador responsable debe actualizar primero su rama local `develop`:

```bash
git switch develop
git pull --ff-only origin develop
```

Luego debe crear una nueva rama:

```text
fix/descripcion-del-error
```

Ejemplo:

```text
fix/validacion-nit-solicitante
```

La rama debe crearse desde el estado actualizado de `develop`.

El flujo de corrección es:

```text
develop
   │
   ▼
 fix/*
   │
   ▼
Pull Request
   │
   ▼
develop
```

El Pull Request de corrección debe seguir las mismas políticas definidas para cualquier otro cambio:

- Conventional Commits.
- Plantilla de Pull Request diligenciada.
- Checks automatizados exitosos.
- Revisión requerida.
- Conversaciones resueltas.
- `Squash and merge`.

El Issue reportado por QA debe referenciarse en el Pull Request de corrección.

Ejemplo:

```text
Closes #42
```

cuando corresponda.

## 7. Re-validación

Una incidencia no debe considerarse solucionada únicamente porque el desarrollador haya realizado el cambio.

Después de que la corrección sea integrada nuevamente en `develop` y desplegada en Staging, QA debe ejecutar una nueva validación.

QA debe comprobar:

- Que la incidencia original ya no pueda reproducirse.
- Que el criterio de aceptación afectado se cumpla.
- Que la corrección no haya generado efectos secundarios evidentes.
- Que los flujos relacionados continúen funcionando cuando aplique.

Si la corrección es satisfactoria, QA puede cerrar la incidencia y aprobar nuevamente la funcionalidad.

Si el problema continúa, el Issue debe permanecer abierto y el ciclo de corrección se repite.

## 8. Responsabilidad sobre el release

Una funcionalidad no debe considerarse candidata a Producción mientras existan incidencias bloqueantes o de alta severidad pendientes que afecten sus criterios de aceptación.

La decisión final de realizar un release hacia `main` corresponde al flujo de release definido por el proyecto y no debe realizarse directamente desde QA.

El flujo esperado es:

```text
Desarrollo
    ↓
Code Review
    ↓
develop
    ↓
Staging
    ↓
QA
    ↓
Aprobación
    ↓
Candidato a release
```

## Regla general

El flujo de QA debe mantener trazabilidad completa entre:

```text
Historia de Usuario
        ↓
Pull Request
        ↓
Validación en Staging
        ↓
Issue QA (si existe)
        ↓
Pull Request de corrección
        ↓
Re-validación
        ↓
Aprobación QA
```

Una incidencia nunca debe corregirse directamente sobre `develop` o `main`.

---

# Requisitos de entrega

Para considerar una Historia de Usuario, tarea, corrección o funcionalidad como **terminada** dentro de ORI Manager, debe cumplir con los criterios definidos en esta sección.

Estos criterios conforman la **Definition of Done (DoD)** del proyecto y buscan garantizar que un cambio no se considere finalizado únicamente porque el código fue implementado.

Una funcionalidad se considera realmente terminada cuando ha sido:

```text
Implementada
    ↓
Validada localmente
    ↓
Revisada mediante Pull Request
    ↓
Integrada en develop
    ↓
Desplegada en Staging
    ↓
Validada por QA
```

## Definition of Done

Antes de considerar una tarea como terminada deben cumplirse, cuando correspondan, los siguientes criterios:

- [ ] La implementación cumple los criterios de aceptación definidos en la Historia de Usuario o tarea.
- [ ] El código fue revisado mediante Pull Request.
- [ ] El Pull Request cuenta con las aprobaciones requeridas.
- [ ] Todas las conversaciones de revisión fueron resueltas.
- [ ] Los checks automatizados requeridos finalizaron correctamente.
- [ ] Las pruebas relacionadas con el cambio pasan correctamente.
- [ ] Se agregaron o actualizaron pruebas cuando el cambio lo requiere.
- [ ] El linting y los análisis estáticos aplicables pasan correctamente.
- [ ] CodeQL no presenta hallazgos críticos asociados al cambio.
- [ ] El proyecto compila o construye correctamente en las áreas afectadas.
- [ ] No se incluyeron credenciales, secretos, tokens ni información sensible.
- [ ] No se introdujeron cambios ajenos al alcance de la tarea.
- [ ] Las dependencias nuevas fueron gestionadas mediante las herramientas oficiales del proyecto.
- [ ] Los archivos de bloqueo de dependencias correspondientes fueron actualizados correctamente cuando aplica.
- [ ] Las migraciones de base de datos fueron creadas y verificadas cuando el cambio modifica el esquema.
- [ ] La documentación técnica fue actualizada cuando el cambio lo requiere.
- [ ] El cambio fue integrado correctamente en `develop`.
- [ ] La funcionalidad está disponible en el entorno de Staging.
- [ ] QA validó los criterios de aceptación correspondientes.
- [ ] No existen incidencias bloqueantes o de alta severidad pendientes relacionadas con la funcionalidad.

## Validaciones mínimas por área

Las validaciones dependen del tipo de cambio realizado.

### Backend

Cuando se modifica el backend, como mínimo deben ejecutarse las validaciones correspondientes al proyecto:

```bash
cd /workspace/backend

uv sync --frozen
uv run pytest
```

También deben ejecutarse las validaciones adicionales configuradas en el proyecto, como linting o análisis estático, cuando correspondan.

### Frontend

Cuando se modifica el frontend, como mínimo deben ejecutarse:

```bash
cd /workspace/frontend

npm ci
npm run typecheck
npm run lint
npm run build
```

### Base de datos

Cuando el cambio modifica el modelo de datos o requiere una migración:

```bash
cd /workspace/backend

uv run alembic current
uv run alembic heads
```

La migración debe ser revisada y probada en el entorno correspondiente antes de llegar a Producción.

Las migraciones de Producción no forman parte del flujo normal de desarrollo y se ejecutan únicamente mediante el procedimiento de release definido por el proyecto.

## Dependencias

Si una tarea requiere nuevas dependencias, estas deben gestionarse mediante las herramientas oficiales del proyecto.

Backend:

```bash
uv add nombre-paquete
```

Dependencias de desarrollo:

```bash
uv add --dev nombre-paquete
```

Frontend:

```bash
npm install nombre-paquete
```

Dependencias de desarrollo:

```bash
npm install -D nombre-paquete
```

No deben utilizarse instalaciones temporales como mecanismo para incorporar dependencias al proyecto.

Los archivos de dependencias y sus respectivos archivos de bloqueo deben mantenerse sincronizados.

Backend:

```text
pyproject.toml
uv.lock
```

Frontend:

```text
package.json
package-lock.json
```

Los archivos `uv.lock` y `package-lock.json` no deben editarse manualmente.

## Documentación

La documentación debe actualizarse cuando el cambio modifique alguno de los siguientes aspectos:

- Flujo de desarrollo.
- Configuración del entorno.
- Arquitectura.
- Dependencias.
- Variables de entorno.
- Base de datos.
- Procedimientos de despliegue.
- Operaciones de infraestructura.
- Comportamientos técnicos relevantes para otros desarrolladores.

La documentación del proyecto se mantiene principalmente en la **Wiki de GitHub**.

No todos los cambios requieren documentación adicional. La actualización debe realizarse únicamente cuando el cambio afecte información que otros miembros del equipo necesiten conocer.

## Incidencias pendientes

Una tarea no debe considerarse terminada si existen incidencias:

```text
Bloqueantes
o
de alta severidad
```

que impidan cumplir sus criterios de aceptación.

Las incidencias de severidad media o baja deben ser evaluadas por el equipo para determinar si:

```text
deben resolverse antes del release
```

o si:

```text
pueden registrarse como trabajo pendiente
```

La existencia de una incidencia no debe ocultarse ni resolverse administrativamente únicamente para marcar la tarea como completada.

## Definition of Done y release

Cumplir la Definition of Done significa que la funcionalidad ha sido desarrollada, revisada y validada satisfactoriamente.

Esto no implica que deba desplegarse inmediatamente a Producción.

Una funcionalidad aprobada pasa a ser **candidata para un release**.

El flujo es:

```text
Historia de Usuario
        ↓
Desarrollo
        ↓
Pull Request
        ↓
develop
        ↓
Staging
        ↓
QA aprobado
        ↓
Done
        ↓
Candidata a release
```

El paso hacia Producción se realiza posteriormente mediante el flujo:

```text
develop
   ↓
Pull Request de release
   ↓
main
   ↓
Proceso controlado de Producción
```

## Responsabilidad

El cumplimiento de la Definition of Done es una responsabilidad compartida.

El desarrollador es responsable de:

```text
implementación
+
pruebas
+
validaciones técnicas
+
Pull Request
```

El revisor es responsable de:

```text
Code Review
+
validación técnica
+
cumplimiento de estándares
```

QA es responsable de:

```text
validación funcional
+
criterios de aceptación
+
reporte de incidencias
```

El Líder Técnico es responsable de asegurar que el flujo técnico, las políticas del repositorio y los procesos de integración se cumplan correctamente.

## Regla general

Una tarea no está terminada únicamente porque:

```text
"funciona en mi máquina"
```

o porque:

```text
"el código ya fue escrito"
```

Se considera terminada cuando cumple la Definition of Done establecida por el proyecto y ha sido validada en el flujo correspondiente.