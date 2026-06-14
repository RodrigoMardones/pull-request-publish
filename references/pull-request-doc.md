# Formato del documento de Pull Request (estandar gendarmeria)

Referencia del formato Markdown que la skill usa como cuerpo del Pull Request. Es el
estandar que venimos trabajando en los repos de **gendarmeria** (`cmcet-back`, `cmcet-front`)
y replicado en el resto de proyectos.

La skill carga este archivo cuando necesita **escribir o validar** el documento de detalle
(`docs/pull_request_detail.md`). El template real del repo siempre manda: si
`docs/pull_request_template.md` difiere de lo aqui descrito, respeta el del repo.

## Tabla de contenidos

- [Estructura canonica](#estructura-canonica)
- [Seccion por seccion](#seccion-por-seccion)
- [Ejemplo lleno](#ejemplo-lleno)
- [Variantes por repositorio](#variantes-por-repositorio)
- [Reglas de redaccion](#reglas-de-redaccion)

## Estructura canonica

El documento tiene exactamente cuatro secciones, en este orden:

```markdown
## Revisores

- @usuario1 @usuario2

## Cambios

- <resumen del cambio 1>
- <resumen del cambio 2>

## Tarea o asunto asociado

- [SCRUM-XX](http://link.md)

## Evidencia del cambio

- <comando o validacion>: <resultado>
```

Reglas de forma:

- Markdown plano, sin code fences envolviendo todo el documento.
- Preservar los encabezados, su orden y su idioma exactamente como estan en el template del repo.
- Listo para copiar desde terminal (`cat docs/pull_request_detail.md`) y pegar en la descripcion del PR.

## Seccion por seccion

### `## Revisores`

Personas que revisaran el PR, como handles de GitHub (`@usuario`). Si el template ya trae
revisores por defecto (p. ej. `@reviewer1 @reviewer2`), conservarlos salvo
que el usuario indique otros.

### `## Cambios`

Bullets de alto nivel que resumen el comportamiento de la rama completa. Agrupar por
feature, modulo o capa; no listar archivo por archivo. Usar verbos concretos: agrega,
corrige, valida, actualiza, registra, prueba.

### `## Tarea o asunto asociado`

Referencia al ticket o issue. Derivar del nombre de la rama, de los commits o de lo que
indique el usuario. Formato enlazado `[SCRUM-XX](url)`. Si no se puede inferir, conservar
el placeholder del template o `N/A` si es mas preciso.

### `## Evidencia del cambio`

Comandos de verificacion y su resultado: tests, lint, build, capturas o checks manuales.
No afirmar que un comando se ejecuto si no se corrio realmente.

## Ejemplo lleno

```markdown
## Revisores

- 

## Cambios

- Agrega la capa de agente con su caso de uso y puerto de salida
- Registra el adaptador en el contenedor de dependencias
- Incorpora el template de Pull Request del repositorio

## Tarea o asunto asociado

- [SCRUM-142](https://jira.example.com/browse/SCRUM-142)

## Evidencia del cambio

- `npm test`: 48 passed, 0 failed
- `npm run lint`: sin errores
- `npm run build`: build exitoso
```

## Variantes por repositorio

El estandar se mantiene, pero algunos repos cambian el idioma de los encabezados. Detectar
el idioma desde el template y escribir el contenido en ese idioma.

| Repositorio | Encabezados | Revisores por defecto |
|-------------|-------------|-----------------------|
| `cmcet-back` (gendarmeria) | Revisores / Cambios / Tarea o asunto asociado / Evidencia del cambio | `@reviewer1 @reviewer2` |
| `cmcet-front` (gendarmeria) | Revisores / Cambios / Tarea o asunto asociado / Evidencia del cambio | `@reviewer1 @reviewer2` |
| `hexagonal-architecture` | Reviewers / Changes / Related task or issue / Evidence of change | `@reviewer1 @reviewer2` |

Siempre leer `docs/pull_request_template.md` del repo activo: es la fuente de verdad del
formato y del idioma.

## Reglas de redaccion

- Escribir en el idioma del template (espanol por defecto en gendarmeria).
- Bullets cortos, suficientes para una descripcion de PR.
- Mencionar riesgo o notas de migracion solo cuando importan.
- Si la rama no tiene cambios respecto a la base, generar un documento minimo que lo indique
  junto con la comparacion usada, y no abrir PR.
