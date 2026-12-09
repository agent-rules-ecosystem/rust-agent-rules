# Comandos del Core ($-commands) — rust-agent-rules

Cuando el usuario escribe un comando con prefijo `$`, el agente lo reconoce como instrucción explícita y ejecuta el protocolo correspondiente **inmediatamente**, sin esperar bootstrap automático.

---

## Referencia rápida

| Comando | Acción |
|---|---|
| `$boot` | Bootstrap completo del proyecto Rust (Sistemas / Drivers PLC / Tokio Async / WASM / CLI) |
| `$status` | Mostrar estado actual en resumen |
| `$work [descripción]` | Registrar nueva tarea/bug en el proyecto Rust |
| `$archi` | Actualizar arquitectura viva conforme a ARCHITECTURE_STANDARD.md (Hub & Spoke) |
| `$learn [<skill>] [texto]` | Registrar aprendizaje agnóstico (general o para `<skill>`) en `overview/learning.md` |
| `$revlearn` | Auditar y clasificar propuestas (core y `[nombre-skill]`) en governing repo (`*-agent-rules`) |
| `$modo [laconico|detallado]` | Cambiar modo de comunicación (`laconico` por defecto) |
| `$close` | Protocolo de cierre de sesión con comprobación de `cargo check`, `cargo test` y `cargo fmt --check && cargo clippy -- -D warnings` |

---

## Definición de cada comando

### `$boot`

Dispara el bootstrap completo:
0. Verificar que exista `.git/` (en proyectos limpios/ZIP, ejecutar `git init` antes de agregar submódulos) y correr `git submodule status`.
1. Leer `core/path_map.md`, `core/communication.md`, `core/brain.md`, `core/commands.md`.
2. **Scaffold incremental desde templates**: Comparar la estructura de `templates/` con `overview/`. Crear carpetas/archivos faltantes sin sobreescribir existentes. **Excepciones**: (a) archivos placeholder de ejemplo (ej. `architecture/modules/principal.md`) solo se copian si el subdirectorio destino está vacío o ausente; (b) no recrear `modules/<x>.md` si ya existe su carpeta atómica `modules/<x>/`; (c) excluir plantillas cuyo destino no es `overview/` (ver `core/path_map.md`).
3. Cargar archivos de control según el **Protocolo de Carga de Contexto en 3 Capas** (`core/brain.md`): primero **Capa 1** (`session.md`, `work.md`) y evaluar `Agente:` / `Modo:` (`laconico` por defecto). Si `Agente:` difiere del modelo actual → activar `## Handoff de Agente` (`core/brain.md`). Si `session.md` es legado (faltan `Agente:`, `Modo:`, `## Reanudar` o `## Cambios`) → reportar `session legado`; única edición automática permitida: añadir `Modo: laconico` si solo falta ese campo. Alias (`tasks.md`/`tracker.md`) que sean stubs de redirección no generan `[consolidar alias]`.
4. Auditoría de líneas: listar archivos Rust (`.rs`) >250L; en workspaces multi-crate, filtrar y agrupar por crate/módulo antes de sugerir IDs `deuda` en `overview/work/deuda_tecnica.md`. Excluir autogenerados y artefactos: `target/`, `build/`, `dist/`, `generated/`, lockfiles (`Cargo.lock`) y dumps de datos; separar `tests/`, `benches/` y `examples/` de `src/`.
5. Auditar `overview/learning.md` (Protocolo de 3 Vías — ver `core/learning_protocol.md`).
6. **Verificación de `overview/commands_project.md` y Salud de Skills**: Escanear comandos del Core (`.agents/core/commands.md`) y de skills instaladas (`.skill/*/core/commands.md`) y actualizar `overview/commands_project.md` regenerando únicamente dentro de los bloques delimitados `<!-- CORE_START -->…<!-- CORE_END -->` y `<!-- SKILLS_START -->…<!-- SKILLS_END -->` (los comandos propios del proyecto se preservan). Auditoría pasiva: por cada skill en `.skill/` verificar `overview/work/skill/[nombre-skill].md`; si falta o tiene >7 días, flag `skills-pendientes`.
7. **Revisión de Trabajo (`work_review.md`)**: Ejecutar los pasos de `.agents/templates/work_review.md` (protocolo) leyendo secuencialmente `tasks.md`, `pendientes.md` y `deuda_tecnica.md` solo para sintetizar (sin retenerlos juntos), y escribir el resultado en `overview/work_review.md` (reporte mutable).
8. Reportar en 5 líneas máximo: agente anterior, nodo activo, tareas pendientes, estado validación, flags (alias/session/líneas/conflicto/skills-pendientes), síntesis de `work_review` y próximo paso. La línea `scaffold:` (archivos/dirs creados desde templates o `scaffold: ninguno`) es adicional y no cuenta dentro del límite de 5.

### `$status`

Mostrar el estado actual del proyecto sin modificar ningún archivo.

### `$work [descripción]`

Registrar una nueva tarea o bug en `overview/work/`.

**Reglas operativas en `$work`**:
- **Feature-Stream / Code-to-Spec Hook**: Si el proyecto mantiene especificaciones o contratos (`specs/`, `overview/architecture/core/contracts.md`), propagar los cambios funcionales o de interfaz en el mismo ciclo.
- **Traslado físico al resolver**: Al resolver un ítem de `pendientes.md` o `deuda_tecnica.md`, mover físicamente su fila a `## ✅ Completados (Historial)` y actualizar `work.md`.
- **Ejecución continua**: El registro preventivo en `$work` es una salvaguarda anti-desconexión; continuar de inmediato con la ejecución técnica en el mismo turno sin detenerse.

---

### `$archi`

Auditar y mantener la arquitectura del proyecto bajo el estándar Hub & Spoke (`ARCHITECTURE_STANDARD.md`).
Mapear crates y módulos Rust en `src/` mediante diagramas Mermaid (`graph LR` / `graph TD`).

### `$learn [<skill>] [texto]`

Registrar un aprendizaje en `overview/learning.md` bajo `## 📌 Propuestas de mejora`, aplicando siempre el **Filtro Agnóstico** (abstraer código, rutas y nombres propios del proyecto).
- Sin `<skill>` → aprendizaje general para el core.
- Con `<skill>` (`$learn [nombre-skill] texto` o `nombre-skill: texto`) → etiquetado `[nombre-skill]`. **NUNCA** modificar `.skill/` ni `.agents/` directamente. Ver detalle en `core/learning_protocol.md`.

---

### `$revlearn`

En el repositorio oficial de gobernanza (`*-agent-rules`), auditar **todas** las propuestas en `overview/learning.md` (generales del core y `[nombre-skill]`), validar Filtro Agnóstico + Evaluación de 3 Vías (`core/learning_protocol.md`) y clasificarlas en Aplicada / Pendiente / Rechazada.

---

### `$modo [laconico|detallado]`

Conmuta el modo de comunicación y actualiza `Modo: laconico | detallado` en `overview/session.md`:
- `laconico` *(por defecto)*: respuestas breves, directas, sin prosa ni clichés, usando flechas (`A -> B`) y referencias `[archivo#L10-L15]`.
- `detallado`: explicaciones técnicas paso a paso cuando la complejidad lo requiera, manteniendo tono sobrio, analítico y cero relleno.

---

### `$close`

Protocolo de cierre de sesión:
1. Ejecutar `cargo check`, `cargo test`, `cargo fmt -- --check` y `cargo clippy -- -D warnings` (si aplica; en workspaces grandes con RAM limitada, ver `knowledge/rust_testing_benchmarks.md`). Si no hay tests → `no aplica`; presentes y no corridos/fallidos → `no verificado` + motivo. Registrar explícitamente como **omitidas** (con motivo) las comprobaciones no ejecutables, sin contarlas como aprobadas.
2. Sincronizar simultáneamente todos los archivos de control en `overview/`.
3. Reportar en 1 línea el resumen final.
