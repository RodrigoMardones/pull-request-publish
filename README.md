# Pull Request Publish

Skill que orquesta de punta a punta la **publicacion de un Pull Request en GitHub**: parte del diff completo de la rama, llena un documento de detalle con el template del repositorio (`docs/pull_request_template.md`) y abre —o detecta si ya existe— el PR usando ese documento como cuerpo.

Es el complemento de la skill `pull-request-detail`:

| Skill | Responsabilidad |
|-------|-----------------|
| `pull-request-detail` | Genera/actualiza el archivo Markdown del detalle. Solo crea el archivo. |
| `pull-request-publish` | Reutiliza ese detalle y ademas **abre el PR real** en GitHub. |

## Cuando se dispara

Cuando el usuario quiere convertir los cambios de la rama actual en un Pull Request real en GitHub, no solo en un archivo Markdown:

- "publica el PR"
- "abre el pull request con el detalle de la rama"
- "crea el PR en GitHub usando el template"
- "sube el merge request con el documento"
- "publish this branch as a pull request"

Si el usuario solo quiere el archivo Markdown, usa `pull-request-detail`.

## Que hace

1. Lee el template del repo (`docs/pull_request_template.md`) y detecta su idioma.
2. Genera/actualiza el documento de detalle desde el diff completo de la rama.
3. Asegura commit + push de la rama (con confirmacion antes de pushear).
4. Verifica si la rama ya tiene PR para **no duplicar**.
5. Abre el PR usando el documento como cuerpo (con confirmacion antes de crear).
6. Reporta numero, URL y, opcionalmente, el estado inicial de CI.

```mermaid
flowchart LR
    A[Diff rama completa] --> B[Llena docs/pull_request_template.md]
    B --> C[docs/pull_request_detail.md]
    C --> D[body del PR]
    D --> E[create_pull_request]
    E --> F[PR en GitHub]
```

## Estructura

```text
pull-request-publish/
├── SKILL.md                       # Workflow completo y reglas de seguridad
├── README.md                      # Este archivo
├── .gitignore                     # Ignora artefactos generados y ruido de SO
└── references/
    └── pull-request-doc.md        # Formato del doc de PR (estandar gendarmeria)
```

El detalle del formato del documento de PR vive en [references/pull-request-doc.md](references/pull-request-doc.md). La skill lo carga solo cuando necesita escribir o validar el documento (progressive disclosure).

## Tools requeridas

- `github-pull-request_create_pull_request` — crea el PR.
- `github-pull-request_currentActivePullRequest` — detecta PR existente (idempotencia).
- `github-pull-request_pullRequestStatusChecks` — opcional, estado de CI.
- Git para commit/push (GitKraken MCP o `git` directo).

Si falta la tool de creacion, la skill cae a `gh pr create --body-file docs/pull_request_detail.md`.

## Instalacion

La fuente vive versionada en este workspace. Para que la skill se active, enlazala (o copiala) a un directorio de skills reconocido:

```bash
ln -s "$PWD/pull-request-publish" ~/.agents/skills/pull-request-publish
```

Asi mantienes la fuente en el repo y la skill activa via symlink.

## Seguridad

- Pide confirmacion explicita antes de `git push` y antes de crear el PR.
- Nunca crea un PR duplicado: verifica PR existente primero.
- No commitea el documento de detalle salvo peticion expresa.
- No usa `--no-verify` ni salta hooks salvo que el usuario lo pida.
