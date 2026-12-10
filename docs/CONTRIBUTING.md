# Contribución y estándares de GitHub

Flujo de trabajo con Git y GitHub en este repositorio. Las reglas de estilo de código están en [CONVENCIONES.md](CONVENCIONES.md).

## Modelo de ramas

Se usa **GitHub Flow**:

- `main` es la rama principal y siempre compila sin advertencias (warnings).
- Nunca se hace commit directo a `main`; todo cambio entra por un pull request.
- Cada subtema se trabaja en su propia rama, que nace de `main` y se elmina al hacer merge.

### Nombres de las ramas

Formato: `tipo/issue-tema`

```text
feat/13-recursividad-arreglos
docs/3-readme-actualizar
fix/9-lista-doble-eliminar
```

- En `kebab-case`, sin acentos ni `ñ`.
- `tipo` usa los mismos prefijos que los commits.
- `issue` es el número del issue que resuelve la rama.

## Commits

Se sigue [Conventional Commits](https://www.conventionalcommits.org/es/):

```text
tipo(ámbito): descripción corta

[cuerpo opcional]
```

### Tipos

| Tipo       | Uso                                                       |
| ---        | ---                                                       |
| `feat`     | Programa, ejercicio o implementación nueva                |
| `fix`      | Corrección de un error                                    |
| `docs`     | README, notas o comentarios                               |
| `refactor` | Cambiar lógica sin modificar la funcionalidad             |
| `style`    | Solo formato (convenciones de código)                     |
| `test`     | Pruebas con `assert.h`                                    |
| `chore`    | Configuración del repositorio (`.gitignore`, plantillas)  |

### Ámbitos

El ámbito es el **tema** del cambio: el nombre de su carpeta sin el número. Para archivos generales se usa `repo`.

| Ámbito              | Carpeta                                   |
| ---                 | ---                                       |
| `fundamentos`       | `01-fundamentos/`                         |
| `recursividad`      | `07-recursividad/`                        |
| `listas-enlazadas`  | `12-listas-enlazadas/`                    |
| `repo` | Raíz (`README.md`, `.gitignore`, `docs/`, `.github/`)  |

### Reglas

- Descripción en español, en imperativo, en minúsculas, sin punto final y de 72 caracteres o menos.
- Un commit = un cambio lógico. Mejor varios commits pequeños que uno enorme.
- Se agrega cuerpo al commit cuando el *por qué* del cambio no es obvio, separado por una línea en blanco.

```text
feat(recursividad): agrega torres de hanoi
fix(listas-enlazadas): corrige fuga de memoria al eliminar nodo
docs(modularidad): agrega notas sobre el paso por referencia
chore(repo): ignora archivos de la carpeta de salida
```

## Issues, etiquetas y milestones

Su uso es **obligatorio**. Los issues son la hoja de ruta del repositorio.

- Todo trabajo empieza con un issue; un issue por subtema.
- Todo issue lleva **exactamente una etiqueta de tipo** y **un milestone**.
- Todo PR lleva la misma etiqueta y el mismo milestone que su issue.

### Etiquetas

| Etiqueta   | Uso                                                       |
| ---        | ---                                                       |
| `feat`     | Programa, ejercicio o implementación nueva                |
| `fix`      | Corrección de un error                                    |
| `docs`     | Documentación                                             |
| `refactor` | Reestructuración sin cambio de comportamiento             |
| `style`    | Formato                                                   |
| `test`     | Pruebas                                                   |
| `chore`    | Configuración del repositorio                             |
| `duda`     | Adicional: concepto poco claro que conviene repasar       |

### Milestones

Cada milestone es una etapa. Las correcciones a etapas ya publicadas se asignan al milestone en curso.

| Milestone                                      | Versión  |
| ---                                            | ---      |
| Etapa 0: Configuración del repositorio         | `v0.0.0` |
| Etapa 1: Fundamentos                           | `v0.1.0` |
| Etapa 2: Datos compuestos                      | `v0.2.0` |
| Etapa 3: Recursividad, ordenación y búsqueda   | `v0.3.0` |
| Etapa 4: TDA y archivos                        | `v0.4.0` |
| Etapa 5: Memoria dinámica                      | `v0.5.0` |
| Etapa 6: Grafos y árboles                      | `v0.6.0` |
| Etapa 7: Análisis y diseño de algoritmos       | `v1.0.0` |

> Tabla no oficial y sujeta a cambios

```bash
gh issue create --title "Recursividad con arreglos" --label feat \
  --milestone "Etapa 3: Recursividad, ordenación y búsqueda" \
  --body "Suma, máximo y búsqueda recursiva en arreglos."
```

## Pull requests

- Un PR por subtema, normalmente de 2 a 15 programas.
- El título sigue el formato de Conventional Commits, porque al hacer squash se convierte en el commit de `main`.
- La descripción incluye `Closes #N` para cerrar el issue automáticamente.
- Lleva la misma etiqueta y el mismo milestone que el issue.
- Se llena la plantilla completamente.

Antes de abrir el PR:

- [ ] Todo compila sin warnings.
- [ ] Sin fugas de memoria (`valgrind` o `-fsanitize`), si aplica.
- [ ] Encabezados y funciones documentados según las convenciones establecidas.
- [ ] Progreso del README actualizado.

## Merge

- Se usa únicamente **squash and merge**: cada PR llega a `main` como un solo commit.
- El merge se hace con `gh pr merge --squash --delete-branch`, que elimina la rama remota y la local.

## Protección de `main`

`main` tiene un ruleset que:

- Exige pull request antes de hacer merge (0 aprobaciones requeridas).
- Bloquea force pushes y el borrado de la rama.
- Exige historial lineal.

## Versiones

Su uso es **obligatorio**. Cuando todos los issues de un milestone están cerrados:

1. Se crea la etiqueta (tag) con la versión que le corresponde.
2. Se publica el release.
3. Se cierra el milestone.

```bash
# 1. Actualizar main, crear y subir el tag
git switch main
git pull
git tag -a v0.1.0 -m "Etapa 1: Fundamentos"
git push origin v0.1.0

# 2. Publicar el release
gh release create v0.1.0 --title "v0.1.0 — Fundamentos" --generate-notes

# 3. Consultar el número del milestone y cerrarlo
gh api repos/{owner}/{repo}/milestones --jq '.[] | "\(.number) \(.title)"'
gh api -X PATCH repos/{owner}/{repo}/milestones/1 -f state=closed
```

## Flujo de trabajo

```bash
# 1. Actualizar main
git switch main
git pull

# 2. Crear la rama desde el issue
gh issue develop 13 --name feat/13-recursividad-arreglos --checkout

# 3. Trabajar con commits pequeños
git add 07-recursividad/04-recursividad-arreglos
git commit -m "feat(recursividad): agrega suma recursiva de arreglo"

# 4. Subir la rama y abrir el PR
git push -u origin HEAD
gh pr create --label feat --milestone "Etapa 3: Recursividad, ordenación y búsqueda"

# 5. Hacer merge y eliminar la rama
gh pr merge --squash --delete-branch

# 6. Regresar a main actualizado
git switch main
git pull
git fetch --prune
```
