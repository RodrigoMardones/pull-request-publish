---
name: pull-request-publish
description: 'Use when: publicar PR, abrir pull request, crear PR en GitHub usando el detalle/template, subir el PR con el documento, publish pull request, open PR from doc, publicar el merge request. Orquesta el flujo completo: genera/usa el detalle Markdown desde docs/pull_request_template.md, asegura commit y push de la rama, evita PRs duplicados y abre (o actualiza) el Pull Request en GitHub usando ese documento como cuerpo. Usa esta skill siempre que el usuario quiera convertir los cambios de la rama en un PR real en GitHub, aunque no nombre el template explicitamente.'
argument-hint: '[base branch opcional] [draft|ready opcional] [output markdown opcional]'
user-invocable: true
metadata:
  version: 1.0.0
---

# Pull Request Publish

Orquesta de punta a punta la publicacion de un Pull Request en GitHub: parte del diff
completo de la rama, llena el documento de detalle con el template del repositorio y
abre (o actualiza) el PR usando ese documento como cuerpo.

Esta skill es el complemento de `pull-request-detail`:

- `pull-request-detail` genera/actualiza el archivo Markdown del detalle. Solo crea el archivo.
- `pull-request-publish` (esta skill) reutiliza ese detalle y ademas **abre el PR real** en GitHub.

## When To Use

Usar cuando el usuario quiere convertir los cambios de la rama actual en un Pull Request
real en GitHub, no solo en un archivo Markdown.

Ejemplos de disparo:

- "publica el PR"
- "abre el pull request con el detalle de la rama"
- "crea el PR en GitHub usando el template"
- "sube el merge request con el documento"
- "publish this branch as a pull request"
- "open a PR from docs/pull_request_detail.md"

Si el usuario solo quiere el archivo Markdown sin abrir el PR, usar `pull-request-detail` en su lugar.

## Goal

Abrir (o, si ya existe, no duplicar) un Pull Request en GitHub cuyo cuerpo sea el
documento de detalle generado a partir de `docs/pull_request_template.md`, derivando
un titulo claro, la rama head correcta y la base adecuada, con confirmacion explicita
antes de cualquier accion no reversible (push y creacion del PR).

## Required Tools

Esta skill depende de estas herramientas; verificarlas antes de empezar:

- `github-pull-request_create_pull_request` — crea el PR (`title`, `head`, `base`, `body`, `draft`, `headOwner`, `repo`).
- `github-pull-request_currentActivePullRequest` — detecta si la rama ya tiene PR (idempotencia).
- `github-pull-request_pullRequestStatusChecks` — opcional, revisa CI despues de crear.
- Git para commit/push: las tools de GitKraken MCP (`git_add_or_commit`, `git_push`, `git_branch`) o comandos `git` directos.

Si la tool `github-pull-request_create_pull_request` no esta disponible, detenerse y avisar
al usuario que falta la extension de GitHub Pull Requests, ofreciendo como alternativa
`gh pr create --body-file <doc>` por terminal.

## Required Inputs

- Repositorio git con la rama de los cambios.
- Template del repositorio: `docs/pull_request_template.md`.
- Remoto `origin` configurado y accesible.
- Opcional: base branch, draft/ready, titulo, revisores, ticket, ruta de salida del Markdown.

## Default Output Document

Si el usuario no indica una ruta, usar o crear:

```text
docs/pull_request_detail.md
```

Este archivo es la **fuente del cuerpo del PR**. No commitearlo salvo que el usuario lo pida.

## Workflow

Ejecutar en orden. No saltar la confirmacion de los pasos 3 y 6.

### 1. Confirmar contexto del repositorio

- Detectar la rama actual y el estado del arbol de trabajo.
- Leer `docs/pull_request_template.md`. Si falta, detenerse y pedir la ruta correcta del template; no inventar otro.
- Comandos utiles:

```bash
git status --short --branch
git rev-parse --abbrev-ref HEAD
git remote -v
```

### 2. Asegurar el documento de detalle

- Si el documento de salida no existe o esta desactualizado respecto a la rama, generarlo
  siguiendo la logica de `pull-request-detail`:
  - Determinar la base (ver paso 5) y el merge-base con `HEAD`.
  - Inspeccionar la rama completa, no solo el ultimo commit.
  - Llenar el template **exacto** del repo (respetar encabezados, orden e idioma del template).
  - Agrupar cambios por feature/modulo/capa, no listar archivo por archivo.

```bash
git diff --stat <base>...HEAD
git diff --name-status <base>...HEAD
git log --oneline --decorate <base>..HEAD
```

- Detectar el idioma desde los encabezados del template (p. ej. `Cambios` vs `Changes`) y escribir el contenido en ese idioma.
- Escribir el archivo con la tool de edicion del workspace, en Markdown plano sin code fences envolventes.

El formato canonico del documento (estandar gendarmeria: Revisores / Cambios / Tarea o asunto asociado / Evidencia del cambio), con ejemplo lleno, variantes por repo y reglas de redaccion, esta en [references/pull-request-doc.md](references/pull-request-doc.md). Leerlo cuando se necesite escribir o validar el documento.

### 3. Asegurar que los commits esten en el remoto (requiere confirmacion)

El PR necesita que la rama head exista en el remoto.

- Si hay cambios sin commitear relevantes para el PR, preguntar al usuario si commitear; si acepta, ayudar con el mensaje y `git add -A && git commit -m "<mensaje>"`.
- Si la rama tiene commits sin pushear, **pedir confirmacion** antes de `git push`.
- Si no hay upstream: `git push --set-upstream origin <rama>`.

```bash
git status --short --branch        # ¿ahead/behind?
git push                           # o:
git push --set-upstream origin <rama>
```

No pushear sin confirmacion explicita del usuario.

### 4. Verificar PR existente (idempotencia)

- Llamar `github-pull-request_currentActivePullRequest` (con `refresh: true`) para ver si la rama ya tiene un PR abierto.
- **Si ya existe un PR**: no crear uno nuevo. Informar el numero y la URL, y ofrecer actualizar el cuerpo:
  - Como no hay una tool de edicion de PR en este conjunto, actualizar via terminal si GitHub CLI esta disponible:

    ```bash
    gh pr edit <numero> --body-file docs/pull_request_detail.md
    ```

  - Si `gh` no esta disponible, entregar la ruta del `.md` para que el usuario pegue el contenido manualmente en el PR.
- **Si no existe**: continuar al paso 5.

### 5. Preparar metadata del PR

- **head**: nombre de la rama actual, solo el nombre (no `owner:branch`).
- **base**: la indicada por el usuario; si no, la rama por defecto del repo (omitir el parametro para que la tool use el default). Para inferir explicitamente, preferir en orden: `origin/development`, `origin/main`, `origin/master`.
- **headOwner**: omitir si el push remoto es del mismo owner del repo; setear solo en flujos de fork.
- **draft**: por defecto `false`. Usar `true` si el usuario indica trabajo en progreso o lo pide.
- **title**: ver "Derivacion del titulo".
- **body**: el contenido completo del documento de detalle (`docs/pull_request_detail.md`).

### 6. Confirmar antes de publicar (requiere confirmacion)

Antes de llamar a la tool de creacion, mostrar al usuario un resumen y pedir OK:

- Titulo propuesto.
- `head` -> `base`.
- Draft si/no.
- Primeras lineas del cuerpo (o aviso de que se usara el doc completo).

Crear el PR es una accion sobre un sistema compartido: no ejecutarla sin confirmacion.

### 7. Crear el PR

Llamar a la tool con la metadata preparada:

```text
github-pull-request_create_pull_request({
  title: '<titulo derivado>',
  head: '<rama-actual>',
  base: '<base o omitir>',
  body: '<contenido de docs/pull_request_detail.md>',
  draft: false,
  repo: { owner: '<owner>', name: '<repo>' }
})
```

### 8. Post-publicacion

- Reportar numero y URL del PR como enlace Markdown.
- Indicar la base a la que apunta y si quedo en draft (recordar marcarlo ready cuando corresponda).
- Opcional: con el numero del PR, llamar `github-pull-request_pullRequestStatusChecks` para informar el estado inicial de CI.

## Safety Rules

- Pedir confirmacion explicita antes de `git push` (paso 3) y antes de crear el PR (paso 6).
- Nunca crear un PR duplicado: siempre verificar PR existente primero (paso 4).
- No commitear el documento de detalle salvo peticion expresa.
- No afirmar que se corrieron comandos o checks que no se ejecutaron realmente.
- No usar `--no-verify` ni saltar hooks salvo que el usuario lo pida.

## Derivacion del titulo

Usar modo imperativo, bajo 72 caracteres, describiendo *que* hace el PR.

**Ejemplo 1:**
Entrada: rama `feat/agent`, commits sobre arquitectura hexagonal y template de PR
Salida: `feat: add agent layer and PR template`

**Ejemplo 2:**
Entrada: rama `fix/login-null-pointer`
Salida: `fix: handle null pointer in user login flow`

Preferir derivar de los commits de la rama; si son ruidosos, sintetizar desde el diff agrupado.

## Idempotencia y actualizacion

- Una rama => como maximo un PR abierto.
- Re-ejecutar la skill sobre una rama con PR no crea otro: regenera el doc y propone actualizar el cuerpo del PR existente (via `gh pr edit --body-file` o pegado manual).

## Output Shape (respuesta final)

La respuesta final al usuario debe incluir:

- Ruta del documento de detalle usado como cuerpo.
- Base branch usada y si se incluyeron cambios sin commitear.
- Estado: PR creado (numero + URL) o PR existente detectado (numero + URL).
- Comandos de verificacion realmente ejecutados (push, tests, lint, CI), incluyendo fallos u omisiones.

## Edge Cases

- **Sin cambios respecto a base**: no abrir PR; informar la comparacion usada y detenerse.
- **Template ausente**: detenerse y pedir la ruta correcta.
- **Rama no esta en el remoto**: ofrecer push con upstream (paso 3) antes de crear.
- **Fork**: setear `headOwner` con el owner del remoto de push.
- **Tool de PR no disponible**: caer a `gh pr create --title <t> --body-file docs/pull_request_detail.md --base <base>`.
- **CI requerido como draft**: sugerir `draft: true` cuando el usuario indique que aun no esta listo.
