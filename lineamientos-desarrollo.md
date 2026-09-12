# Objetivo

En esta sección se definen los diferentes lineamientos de desarrollo que se recomiendan seguir en el flujo de trabajo, buscando estandarizar procesos y minimizar errores.

* [Git branching strategy](#git-branching-strategy)
* [Commit conventions](#commit-conventions)
* [Pull request policy](#pull-request-policy)
* [Proceso de revisión por QA](#proceso-de-revisión-por-qa)
* [Requisitos de entrega](#requisitos-de-entrega)

---

# Git Branching Strategy

Utilizamos el modelo de ramificación basado en características (Feature Branch Workflow) adaptado a GitFlow simplificado. Las ramas principales son:

* `main`: Contiene el código en producción, estable y listo para los usuarios finales. No se debe commitear directamente a esta rama.
* `develop`: Rama de integración y pruebas para las características de la próxima versión. De aquí surgen las ramas de trabajo.

### Tipos de ramas de trabajo (`feature/`, `bugfix/`, `hotfix/`)
* **Nuevas características:** `feature/nombre-de-la-caracteristica` (se crean a partir de `develop` y se fusionan en `develop`).
* **Corrección de errores (en desarrollo):** `bugfix/descripcion-del-error` (se crean a partir de `develop`).
* **Corrección urgente en producción:** `hotfix/descripcion-urgente` (se crean a partir de `main` y se fusionan en `main` y `develop`).

---

# Commit Conventions

Seguimos la especificación de **Conventional Commits** para mantener un historial claro y legible.
El formato del mensaje debe ser:

```text
<tipo>(<alcance opcional>): <descripción corta>

[cuerpo opcional con más detalles]

[pie opcional: referencias a issues, breaking changes]
```

### Tipos principales permitidos:
* `feat`: Una nueva característica para el usuario.
* `fix`: Una corrección de errores (bug fix).
* `docs`: Cambios exclusivos en la documentación.
* `style`: Cambios que no afectan el significado del código (espacios en blanco, formato, punto y coma ausente, etc.).
* `refactor`: Un cambio en el código que no corrige un error ni añade una característica, pero mejora la estructura.
* `perf`: Un cambio que mejora el rendimiento.
* `test`: Agregar pruebas faltantes o corregir las existentes.
* `chore`: Cambios en el proceso de construcción (build), herramientas auxiliares o librerías.

Ejemplo:
feat(auth): agregar validación de doble factor (2FA) en el login

---

# Pull Request Policy

Para asegurar la calidad e integrar código de forma limpia, todo cambio debe pasar por un Pull Request (PR) obligatorio.

* **Título del PR:** Debe ser claro e indicar la tarea o tipo de cambio (ej. `feat(auth): agregar flujo de login`).
* **Aprobaciones necesarias:** Se requiere al menos **1 aprobación** de un par antes de poder realizar el merge.
* **Checks automatizados:** Toda la suite de integración continua (CI) debe pasar exitosamente antes del merge.
* **Plantilla obligatoria de PR:** Todo Pull Request debe completar los siguientes campos en su descripción:

### Plantilla de Pull Request

## Summary

Describe briefly what this pull request changes and why.

## Related issue / user story

Closes #

## Type of change

- [ ] Feature
- [ ] Bug fix
- [ ] Refactor
- [ ] Documentation
- [ ] Infrastructure / configuration
- [ ] Tests

## Affected area

- [ ] Frontend
- [ ] Backend
- [ ] Database
- [ ] Infrastructure / DevOps
- [ ] Documentation

## Validation

Describe the tests or checks performed.

## Checklist

- [ ] The project runs locally.
- [ ] Tests related to the change pass.
- [ ] Linting / static checks pass.
- [ ] No credentials or secrets were committed.
- [ ] Documentation was updated when required.
- [ ] The PR contains only changes related to its purpose.

---

# Proceso de revisión por QA

Una vez que el código ha sido aprobado por desarrollo y se encuentra en el entorno pruebas *staging*(`develop`), pasa al equipo de Control de Calidad (QA).

1. **Notificación:** El PR se marca con la etiqueta `ready-for-qa` una vez integrado en la rama `develop`.
2. **Pruebas funcionales:** QA valida los criterios de aceptación (*Acceptance Criteria*) definidos en la historia de usuario o tarea original.
3. **Reporte de incidencias:** 
   * Si se encuentran fallos, se reportará un *issue* GitHub vinculando el PR afectado y se cambiará el estado a `changes-requested`, en este caso el desarrollador responsable debera crear la rama `bug-fix/*` a partir de `develop` para realizar las correcciones, luego se vuelve a integrar a `develop` y se repite el proceso.
   * Si pasa satisfactoriamente, QA aprueba formalmente el ticket.

---

# Requisitos de entrega

Para considerar una tarea o *feature* como "100% terminada" y lista para un release oficial, debe cumplir con los siguientes criterios de *Definition of Done* (DoD):

* [ ] Código revisado (*Code Review*) y aprobado por al menos un par.
* [ ] Pruebas unitarias y/o de integración añadidas y pasando con éxito.
* [ ] Sin alertas críticas en herramientas de análisis estático de código (SonarQube, linters, etc.).
* [ ] Documentación técnica o de API actualizada (si aplica).
* [ ] Aprobación de QA en el entorno de pruebas.