# Instalación del entorno de desarrollo de ORI Manager en Windows

Esta guía permite configurar el entorno de desarrollo de **ORI Manager** en Windows utilizando **Docker Desktop, WSL 2, Visual Studio Code y Dev Containers**.

El objetivo es que todos los desarrolladores trabajen con el mismo entorno, las mismas versiones de herramientas y las mismas dependencias.

> **Importante:** Python, Node.js, PostgreSQL y las dependencias del proyecto no deben instalarse manualmente para ORI Manager. El entorno de desarrollo se administra mediante Dev Containers.

---

## 1. Requisitos previos

Antes de comenzar, instalar:

- Git for Windows
- Docker Desktop
- Visual Studio Code
- Extensión **Dev Containers** de Microsoft para Visual Studio Code
- WSL 2

También debe estar habilitada la virtualización del equipo y Docker Desktop debe estar iniciado.

### Verificar herramientas desde CMD

Abrir **Símbolo del sistema (CMD)** y ejecutar:

```cmd
git --version
docker --version
docker compose version
code --version
```

Luego verificar que Docker responda correctamente:

```cmd
docker ps
```

Si `docker ps` funciona sin errores, Docker está disponible.

> Las versiones instaladas directamente en Windows no tienen que ser idénticas entre todos los desarrolladores. Las versiones importantes para el proyecto se controlan dentro del Dev Container.

---

## 2. Verificar WSL 2 y la integración con Docker Desktop

Antes de abrir el Dev Container, verificar WSL:

```cmd
wsl --version
wsl -l -v
```

La distribución utilizada debe aparecer con:

```text
VERSION 2
```

Si WSL requiere actualización:

```cmd
wsl --update
```

### Configuración recomendada en Docker Desktop

Ir a:

```text
Docker Desktop
→ Settings
→ General
```

Verificar que esté habilitada la opción:

```text
Use the WSL 2 based engine
```

Luego ir a:

```text
Docker Desktop
→ Settings
→ Resources
→ WSL Integration
```

Verificar:

```text
Enable integration with my default WSL distro
```

y que la distribución utilizada, por ejemplo `Ubuntu`, esté habilitada.

Después seleccionar:

```text
Apply & Restart
```

### Si aparece un error relacionado con `ubuntu.sock`

Por ejemplo:

```text
accessing specified distro mount service:
stat /run/guest-services/distro-services/ubuntu.sock:
no such file or directory
```

Cerrar Visual Studio Code y ejecutar desde CMD:

```cmd
wsl --shutdown
```

Luego:

1. Cerrar completamente Docker Desktop.
2. Volver a abrir Docker Desktop.
3. Esperar a que Docker termine de iniciar.
4. Verificar nuevamente la integración WSL.
5. Ejecutar:

```cmd
docker ps
```

6. Volver a abrir el proyecto y usar **Dev Containers: Reopen in Container**.

> No es necesario eliminar imágenes, contenedores ni volúmenes para solucionar este problema.

---

## 3. Crear la carpeta de proyectos y clonar el repositorio

Todo este paso se realiza desde **CMD de Windows**.

Crear una carpeta para los proyectos:

```cmd
if not exist C:\Proyectos mkdir C:\Proyectos
cd /d C:\Proyectos
```

Clonar el repositorio:

```cmd
git clone https://github.com/ORI-USB-CALI/ori-manager.git
```

Entrar al proyecto:

```cmd
cd ori-manager
```

Verificar el estado:

```cmd
git status
git branch -a
```

El repositorio puede abrir inicialmente en `main`.

> `main` representa Producción y no debe utilizarse para desarrollar directamente.

Cambiar a `develop`:

```cmd
git switch develop
git pull --ff-only origin develop
```

Verificar:

```cmd
git status
```

Se espera un resultado equivalente a:

```text
On branch develop
Your branch is up to date with 'origin/develop'.
nothing to commit, working tree clean
```

> `develop` es la rama base de integración. Tampoco se desarrolla directamente sobre ella; las ramas de trabajo se crean a partir de `develop`.

---

## 4. Abrir el proyecto en Visual Studio Code

Desde CMD:

```cmd
code .
```

En Visual Studio Code verificar que esté instalada la extensión:

```text
Dev Containers
Microsoft
```

Abrir la paleta de comandos:

```text
Ctrl + Shift + P
```

Buscar:

```text
Dev Containers: Reopen in Container
```

y seleccionarlo.

La primera construcción puede tardar varios minutos porque Docker debe descargar y preparar las imágenes necesarias.

---

## 5. Qué configura automáticamente el Dev Container

La estructura general es:

```text
Windows
   │
   ├── Docker Desktop
   │
   └── Visual Studio Code
          │
          ▼
      Dev Container
          │
          ├── Python 3.13
          ├── Node 24
          ├── npm
          ├── uv
          ├── Backend
          ├── Frontend
          └── PostgreSQL 18
```

El proyecto utiliza:

```text
.devcontainer/devcontainer.json
```

para definir el entorno.

Durante la creación del contenedor se ejecuta:

```text
.devcontainer/setup.sh
```

Este proceso sincroniza automáticamente las dependencias del backend y frontend.

No es necesario:

- Crear manualmente un entorno virtual.
- Instalar dependencias backend con `pip install`.
- Instalar Node.js específicamente para el proyecto.
- Instalar PostgreSQL directamente en Windows.

---

## 6. Verificar que se está trabajando dentro del Dev Container

Una vez abierto el contenedor, crear una nueva terminal en Visual Studio Code:

```text
Terminal
→ New Terminal
```

A partir de este momento la terminal ya no corresponde a CMD de Windows. Se está trabajando dentro del contenedor Linux.

Por eso se utilizan rutas como:

```text
/workspace
/workspace/backend
/workspace/frontend
```

Ejecutar:

```bash
pwd
whoami
```

Se espera aproximadamente:

```text
/workspace
vscode
```

Verificar herramientas:

```bash
python --version
node --version
npm --version
uv --version
```

Se esperan versiones equivalentes a:

```text
Python 3.13.x
Node v24.x
npm ...
uv ...
```

> Aunque el computador host utiliza Windows, el entorno de desarrollo de ORI Manager corre dentro de Linux mediante Docker y Dev Containers.

---

## 7. Verificar los contenedores desde Windows

Mantener Visual Studio Code abierto y abrir otro **CMD de Windows**.

Ir al proyecto:

```cmd
cd /d C:\Proyectos\ori-manager
```

Ejecutar:

```cmd
docker compose ps
```

Deben aparecer los servicios asociados al entorno.

PostgreSQL debe encontrarse saludable:

```text
healthy
```

> Cada desarrollador trabaja con su propia base de datos PostgreSQL local. Para el desarrollo normal no se utiliza directamente la base de datos de Staging ni la de Producción.

---

## 8. Validar el backend

Volver a la terminal del Dev Container.

Entrar al backend:

```bash
cd /workspace/backend
```

Sincronizar dependencias:

```bash
uv sync --frozen
```

Ejecutar pruebas:

```bash
uv run pytest
```

Las pruebas deben finalizar correctamente.

### Ejecutar FastAPI

```bash
uv run uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

Mantener esa terminal ejecutándose.

Abrir otra terminal dentro del Dev Container y probar:

```bash
curl http://localhost:8000/health
```

Respuesta esperada:

```json
{"status":"ok"}
```

Después:

```bash
curl http://localhost:8000/ready
```

Respuesta esperada:

```json
{"status":"ok","database":"reachable"}
```

Esto valida:

```text
FastAPI
   ↓
SQLAlchemy
   ↓
PostgreSQL local
```

Para detener FastAPI:

```text
Ctrl + C
```

---

## 9. Validar el frontend

Dentro del Dev Container:

```bash
cd /workspace/frontend
```

Instalar exactamente las dependencias definidas en el lockfile:

```bash
npm ci
```

Ejecutar las validaciones:

```bash
npm run typecheck
npm run lint
npm run build
```

Todos los comandos deben finalizar correctamente.

### Ejecutar Vite

```bash
npm run dev -- --host 0.0.0.0
```

Visual Studio Code debería detectar el puerto:

```text
5173
```

Abrir el puerto en el navegador para verificar que el frontend funciona.

Para detener Vite:

```text
Ctrl + C
```

---

## 10. Qué hacer después de un `git pull`

Hacer `pull` no significa que siempre sea necesario reconstruir el Dev Container.

Antes de comenzar una tarea:

```bash
git switch develop
git pull --ff-only origin develop
```

### Si únicamente cambió código

No es necesario reconstruir el contenedor.

### Si cambiaron dependencias del backend

```bash
cd /workspace/backend
uv sync --frozen
```

### Si cambiaron dependencias del frontend

```bash
cd /workspace/frontend
npm ci
```

### Si cambiaron dependencias de ambos

```bash
cd /workspace/backend
uv sync --frozen

cd /workspace/frontend
npm ci
```

---

## 11. Cuándo utilizar Rebuild Container

Normalmente se requiere reconstruir el contenedor cuando cambia la configuración estructural del entorno.

Por ejemplo:

```text
.devcontainer/devcontainer.json
.devcontainer/setup.sh
compose.yaml

versión de Python
versión de Node
imagen base
features del Dev Container
configuración estructural de Docker
```

Para reconstruir:

```text
Ctrl + Shift + P
```

Buscar:

```text
Dev Containers: Rebuild Container
```

Regla rápida:

```text
CAMBIO DE CÓDIGO
        ↓
No rebuild

CAMBIO DE DEPENDENCIAS
        ↓
uv sync --frozen
o
npm ci

CAMBIO DEL ENTORNO
        ↓
Rebuild Container
```

---

## 12. Cómo agregar nuevas librerías

### Backend

Entrar al backend:

```bash
cd /workspace/backend
```

Agregar una dependencia de aplicación:

```bash
uv add nombre-paquete
```

Agregar una dependencia de desarrollo:

```bash
uv add --dev nombre-paquete
```

No utilizar como flujo normal del proyecto:

```bash
pip install nombre-paquete
```

Cuando se agrega una dependencia backend deben actualizarse juntos:

```text
pyproject.toml
uv.lock
```

### Frontend

Entrar al frontend:

```bash
cd /workspace/frontend
```

Agregar una dependencia:

```bash
npm install nombre-paquete
```

Agregar una dependencia de desarrollo:

```bash
npm install -D nombre-paquete
```

Deben actualizarse juntos:

```text
package.json
package-lock.json
```

> **Nunca editar manualmente `uv.lock` ni `package-lock.json`.**

---

## 13. Antes de comenzar una Historia de Usuario

Dentro del Dev Container:

```bash
cd /workspace
git switch develop
git pull --ff-only origin develop
```

Crear una rama de trabajo.

Ejemplo:

```bash
git switch -c feature/registrar-solicitud-convenio
```

Verificar:

```bash
git status
```

El flujo esperado es:

```text
develop
   ↓
feature/registrar-solicitud-convenio
   ↓
DESARROLLO
```

> Nunca se debe comenzar a programar una Historia de Usuario directamente sobre `develop` o `main`.

---

## 14. Acciones que no deben realizarse como solución genérica

Dentro del flujo normal del proyecto:

```text
NO desarrollar directamente en main

NO desarrollar directamente en develop

NO usar pip install para agregar dependencias backend

NO editar uv.lock manualmente

NO editar package-lock.json manualmente

NO eliminar volúmenes de Docker para solucionar errores sin entender el impacto

NO utilizar git reset --hard como solución genérica

NO utilizar git clean -fd como solución genérica

NO utilizar git push --force dentro del flujo normal
```

Si un problema parece requerir:

- Eliminar datos.
- Sobrescribir historia de Git.
- Eliminar volúmenes.
- Forzar ramas.
- Ejecutar una operación destructiva.

se debe consultar primero con el **Líder Técnico**.

---

## 15. Validación final

Dentro del Dev Container:

```bash
cd /workspace
git status
```

La instalación correcta debe permitir comprobar:

```text
Dev Container abierto
Python disponible
Node disponible
npm disponible
uv disponible
PostgreSQL saludable
Backend tests pasando
/health funcionando
/ready conectado a PostgreSQL
Frontend typecheck pasando
Frontend lint pasando
Frontend build pasando
```

Si todas estas validaciones son correctas, el entorno está listo para desarrollar ORI Manager.

---

# Checklist final para Windows

- [ ] Git for Windows instalado
- [ ] Docker Desktop instalado
- [ ] Docker Desktop iniciado
- [ ] WSL 2 configurado
- [ ] Integración WSL habilitada en Docker Desktop
- [ ] Docker Compose disponible
- [ ] Visual Studio Code instalado
- [ ] Dev Containers instalado
- [ ] Repositorio clonado
- [ ] Rama `develop` descargada
- [ ] Dev Container construido
- [ ] `/workspace` disponible
- [ ] Python 3.13 disponible
- [ ] Node 24 disponible
- [ ] npm disponible
- [ ] uv disponible
- [ ] PostgreSQL saludable
- [ ] Backend tests OK
- [ ] Backend `/health` OK
- [ ] Backend `/ready` OK
- [ ] Frontend `typecheck` OK
- [ ] Frontend `lint` OK
- [ ] Frontend `build` OK

---

# Referencia rápida: dónde ejecutar cada comando

| Acción | Terminal |
|---|---|
| Verificar Git, Docker y VS Code | CMD de Windows |
| Verificar WSL | CMD de Windows |
| Crear `C:\Proyectos` | CMD de Windows |
| Clonar el repositorio | CMD de Windows |
| Cambiar inicialmente a `develop` | CMD de Windows |
| Ejecutar `code .` | CMD de Windows |
| `Reopen in Container` | Visual Studio Code |
| Verificar Python, Node, npm y uv | Terminal del Dev Container |
| Ejecutar backend | Terminal del Dev Container |
| Ejecutar frontend | Terminal del Dev Container |
| Ejecutar `uv sync` / `uv add` | Terminal del Dev Container |
| Ejecutar `npm ci` / `npm install` | Terminal del Dev Container |
| Trabajar con Git durante el desarrollo | Preferiblemente terminal del Dev Container |
| Ejecutar `docker compose ps` | CMD de Windows en `C:\Proyectos\ori-manager` |

> **Regla principal:** CMD se utiliza para preparar y abrir el proyecto. Una vez dentro del Dev Container, el desarrollo se realiza desde la terminal Linux de Visual Studio Code.
