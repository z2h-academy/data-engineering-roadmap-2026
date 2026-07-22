---
name: academy-projects-architecture
description: "Trigger: ejecutar labs de un roadmap en GitHub Codespaces desde el LLM, validar la salida contra el Output esperado de la section, iterar. Usar esta skill cuando el usuario pida probar/ejecutar/validar un lab descrito en una section de nivel-X/docs/."
---

# Academy Projects Architecture — LLM as Control Plane

## Principio

El LLM opera desde el entorno local como **control plane**. GitHub Codespaces opera como **execution plane** para los labs. El LLM **no** instala opencode dentro del Codespace; **no** modifica el repo de GitHub desde el Codespace.

La **section** en `nivel-X/docs/N-section.md` es la única fuente de verdad. El LLM la lee, identifica los archivos a crear y los comandos a ejecutar, los corre en el Codespace, y compara el output con el "Output esperado" de la section.

## Arquitectura

| Recurso | Ubicación real | Uso |
|---|---|---|
| Sections (markdown) | `nivel-X/docs/N-section.md` dentro del repo | El LLM las lee como especificación del lab |
| Repo del profesor (GitHub) | `z2h-academy/data-engineering-roadmap-2026` | Donde vive este skill y las sections publicadas |
| Workspace del alumno (GitHub) | `z2h-academy/student-lakehouse` | Devcontainer.json + infra mínima para el Codespace |
| Codespace activo | Uno por sesión, basado en `student-lakehouse` | Ejecución de los labs |

El modelo de "dos repos" anterior (portal + student-lakehouse + repo del profesor) está obsoleto. La realidad operativa es: **el LLM lee de un lado, ejecuta del otro**.

## Stack del Codespace (imagen `z2hx/lakehouse:1.0`)

- **Python**: 3.10.12
- **Docker**: 29.6.2 (con `k3d` y `k3s` pre-instalados, cluster `k3d-z2h-serverlb` + agent + server-0)
- **Extensiones VSCode**: `ms-azuretools.vscode-docker`, `ms-kubernetes-tools.vscode-kubernetes-tools`, `redhat.vscode-yaml`, `ms-python.python`, `ms-python.vscode-pylance`
- **Forwarded ports**: 8080 (web), 6443 (K8s API), 8888 (Jupyter)
- **Imagen base**: `z2hx/lakehouse:1.0` con feature `docker-in-docker` y `sshd` instaladas

## Comandos de referencia

```bash
# Listar Codespaces disponibles
gh codespace list

# Crear un Codespace nuevo desde student-lakehouse
gh codespace create -R z2h-academy/student-lakehouse -b main --machine basicLinux32gb

# Conectar y ejecutar un comando
gh codespace ssh -c <codespace-name> -- -i /home/z2h/.ssh/codespaces.auto -o IdentitiesOnly=yes '<comando>'

# Rebuild completo (para cambios de devcontainer.json)
gh codespace rebuild -c <codespace-name> --full

# Detener el Codespace
gh codespace stop -c <codespace-name>

# Ver metadata
gh codespace view --codespace <codespace-name>
```

La SSH key se genera automáticamente con el primer `gh codespace ssh` exitoso: `~/.ssh/codespaces.auto`. `gh` la sube al Codespace específico y la usa para autenticar.

## Flujo de ejecución de un lab

1. **Leer la section** que describe el lab: `nivel-X/docs/N-section.md`.
2. **Identificar los archivos a crear** desde los bloques "Crea el archivo `ruta/archivo` con el siguiente contenido:".
3. **Identificar el Codespace** a usar:
   - Si existe uno disponible (state `Available`) para `student-lakehouse`, reusarlo.
   - Si no existe o está `Shutdown`, crearlo o iniciarlo.
4. **Crear los archivos en el Codespace** (ver Patrón de creación abajo).
5. **Ejecutar los comandos** de la section via `gh codespace ssh`.
6. **Comparar el output real con el "Output esperado"** de la section.
7. **Reportar PASS o FAIL** con diff si hay discrepancia.
8. **Iterar** si hay diff: ajustar archivo/comando, re-ejecutar, re-comparar.

## Patrón de creación de archivos en el Codespace

Para un archivo individual, usar `cat > path << EOF` con `gh codespace ssh`:

```bash
gh codespace ssh -c <codespace> -- -i ~/.ssh/codespaces.auto -o IdentitiesOnly=yes \
  'mkdir -p ~/nivel-3/olap_duckdb && cat > ~/nivel-3/olap_duckdb/queries.py << EOF
import duckdb
# ... contenido del archivo ...
EOF'
```

Para archivos grandes o múltiples, usar `gh codespace cp`:

```bash
# Copiar un archivo local al Codespace
gh codespace cp ./local/queries.py <codespace>:~/nivel-3/olap_duckdb/queries.py

# Copiar un directorio recursivo
gh codespace cp -R ./local/lab_dir <codespace>:~/nivel-3/olap_duckdb/
```

El path remoto en `gh codespace cp` usa `:` como separador entre host y path, sin `/` después de `:`. El path de destino siempre es relativo al home del Codespace (`/home/z2h/...`).

## Iteración: ciclo de validación

```
┌─────────────────────────────────────────────────────────┐
│ 1. LLM lee section                                      │
│ 2. Identifica archivos y comandos                       │
│ 3. Crea archivos en Codespace                           │
│ 4. Ejecuta comandos                                     │
│ 5. Compara output vs esperado                           │
│ 6. ¿Coincide?                                           │
│    ├─ Sí → PASS, reportar éxito                         │
│    └─ No → FAIL, documentar diff, ajustar, volver a 4  │
└─────────────────────────────────────────────────────────┘
```

El output esperado está en la section como un bloque de texto plano (a veces precedido por "Output esperado:" o "Output real:"). El LLM debe comparar carácter por carácter o al menos línea por línea.

## Convenciones de paths en el Codespace

- **Path absoluto siempre**: `mkdir -p ~/nivel-3/olap_duckdb` (no `mkdir nivel-3/...`).
- **Home del Codespace**: `/home/z2h` (usuario `z2h` configurado en el devcontainer).
- **Workspace del Codespace**: `/workspaces/student-lakehouse/` (montado automáticamente por Codespaces).
- **NO asumir `cd` implícito**: cada `gh codespace ssh` abre un shell nuevo en `$HOME`.

## Anti-patrones (lo que NO se debe hacer)

| ❌ Anti-patrón | ✅ Correcto |
|---|---|
| Instalar opencode dentro del Codespace | El LLM opera desde el entorno local; el Codespace es solo execution plane |
| Usar `~/.ssh/id_ed25519` (carlsv4@gmail.com) para SSH | Usar `~/.ssh/codespaces.auto` (gestionado por `gh codespace ssh`) |
| Modificar el repo de GitHub desde dentro del Codespace | El Codespace es efímero; no commitear ahí |
| Asumir que el Codespace ya tiene los scripts del lab | Copiarlos primero con `gh codespace cp` o `cat > file << EOF` |
| Hardcodear paths absolutos en comandos | Usar siempre `~` o paths relativos al workspace del Codespace |
| Dejar el Codespace prendido por horas | `gh codespace stop` al terminar |
| Hacer `cd` implícito entre comandos | Cada `gh codespace ssh` es un shell nuevo, empezar con el path completo |
| Comparar output "a ojo" | Capturar el output real en una variable y hacer `diff` línea por línea |

## Relación con otras skills

| Skill | Relación |
|---|---|
| `docs-as-source-of-truth` | La section es la fuente de verdad; el LLM no inventa contenido, lo lee |
| `docs-for-dummies` | Formato pedagógico de las sections (TL;DR, paso a paso, output esperado) |
| `lab-content-workflow` | Define el principio de validación: archivo de validación idéntico al bloque de la section |

Esta skill implementa operativamente las tres: el LLM es el agente que ejecuta el flujo validar-lab → comparar-output → reportar-diffs que define `lab-content-workflow`.

## Convenciones operativas

- **Conectividad previa al flujo**: el LLM debe confirmar que `gh auth status` muestra `Logged in to github.com account z2h-academy` antes de empezar. Si no, pedir al usuario que re-autentique con `gh auth login`.
- **Selección de Codespace**: preferir el Codespace más reciente de `student-lakehouse` en estado `Available`. Si ninguno está disponible, crear uno nuevo (toma 2-3 minutos).
- **Tiempo de vida**: un Codespace tiene idle timeout de 30 minutos. El LLM debe planificar su trabajo en bloques que terminen antes del timeout, o `gh codespace stop` manualmente al terminar.
- **Recursos**: la máquina default `basicLinux32gb` (2 cores, 8 GB RAM, 32 GB storage) es suficiente para la mayoría de los labs. Para labs pesados (PostgreSQL + Airflow + MinIO simultáneos), considerar `--machine premiumLinux` (4 cores, 16 GB RAM).

## Output Contract

Al ejecutar un lab, el LLM debe reportar:

```markdown
## Lab: nivel-X/docs/N-section.md

**Codespace usado**: <name>
**Estado**: PASS | FAIL

### Archivos creados
- ~/ruta/archivo1.py (X líneas)
- ~/ruta/archivo2.sql (Y líneas)

### Comandos ejecutados
1. `python3 ~/ruta/archivo1.py` → exit 0
2. `psql -U postgres -d postgres -f archivo2.sql` → exit 0

### Output esperado vs real
[diff si FAIL, vacío si PASS]

### Siguiente paso
- Si PASS: marcar el lab como validado.
- Si FAIL: [qué ajustar, qué re-ejecutar]
```
