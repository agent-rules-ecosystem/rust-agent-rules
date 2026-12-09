# Core Brain — rust-agent-rules

## Ciclo

```mermaid
graph TD
    A[Trigger arranque] --> B{Existe overview/}
    B -- No --> C[Crear desde .agents/templates/]
    B -- Sí --> D[Cargar estado]
    C --> E[Discovery de proyecto]
    D --> E
    E --> F[Trabajar]
    F --> M{Autocheck Modo Lacónico}
    M -- Falla --> R[Reescribir respuesta]
    R --> G[Validar]
    M -- OK --> G
    G --> H[Actualizar trackers y sesión]
    H --> F
```

## Triggers de arranque

Las siguientes señales disparan el protocolo completo de bootstrap (discovery + crear `overview/` si falta + mapear archivos existentes):

- Frase **"ejecuta .agents"** → dispara el Protocolo de Auditoría de Learning.
- Inicio de sesión en cualquier proyecto con `.agents/` presente.
- Mensaje del usuario que mencione "nuevo proyecto", "inicializar", "bootstrap" o similar.
- Ausencia de `overview/session.md` al comenzar cualquier tarea de código.
- Primer mensaje de una conversación cuando el proyecto tiene `.agents/` pero no tiene `overview/`.
- **Mensaje que comienza con `$`** → reconocer como $-comando y ejecutar protocolo definido en `core/commands.md` sin bootstrap completo previo.

## Protocolo "ejecuta .agents"

Cuando el usuario escribe **"ejecuta .agents"** (o variante como "corre .agents", "bootstrap .agents"):

1. **Leer el core completo**: `path_map.md`, `communication.md`, `brain.md`, `commands.md` y `AGENTS.md`.
2. **Auditar y comparar `overview/learning.md` contra `.agents/core/` (Evaluación de 3 Vías — ver `core/learning_protocol.md`)**.
3. **Continuar con el flujo normal del core**: Inicio → Discovery → verificar `overview/` → trabajar.

## Inicio

- Verificar `.git/` (si falta en un proyecto nuevo/ZIP, ejecutar `git init` antes de agregar submódulos) y ejecutar `git submodule status`.
- Leer core y aplicar el **Protocolo de Carga de Contexto en 3 Capas**: cargar inicialmente **Capa 1** (`overview/session.md`, `overview/work.md`), y luego **Capa 2/3** (`tasks.md`, `pendientes.md`, `deuda_tecnica.md`, `trackers/progress.md`, `overview/work/skill/`) solo según la tarea activa y el paso `work_review.md`.
- Si falta `overview/` o archivos base, crearlos desde `.agents/templates/`.
- Si falta `overview/architecture.md`, crearlo desde plantilla antes de trabajar.
- **Orden de prioridad de atención en `$work`**: 
  1. `overview/work/tasks.md` (tarea activa en ejecución)
  2. `overview/work/pendientes.md` (ítems de seguimiento identificados)
  3. `overview/work/deuda_tecnica.md` (deuda ordenada por prioridad **Alta**, **Media** y **Baja**)
- **Auditoría de líneas (discovery/`$boot`)**: listar archivos Rust (`.rs`) >250L; sugerir IDs `deuda` en `overview/work/deuda_tecnica.md`.
- **Registro preventivo previo a ejecución (Pre-execution Work Logging)**: Al recibir un requerimiento o bug, actualizar de forma automática y simultánea todos los archivos de control de `overview/` INMEDIATAMENTE antes de ejecutar cualquier acción.

### Discovery dinámico en proyectos Rust

1. Identificar `Cargo.toml` (o Cargo workspace).
2. Mapear layout (`src/main.rs`, `src/lib.rs`, `src/bin/`, `src/modules/`).
3. Guardrail de tokens en discovery inicial: leer máx 5 archivos `.rs` en el primer sweep; expandir solo cuando la tarea lo requiera.

## Protocolo de Carga de Contexto en 3 Capas

> **Regla de Ahorro de Tokens**: El agente **nunca** carga el directorio `overview/` completo de una vez. Sigue este orden estricto para minimizar consumo:

1. **Capa 1 — Índice**: Cargar solo `overview/session.md` + `overview/work.md` (índice maestro de IDs y estados). Suficiente para responder "¿en qué estamos?".
2. **Capa 2 — Categoría**: Si la tarea activa lo requiere, cargar el archivo de categoría correspondiente: `overview/work/tasks.md` (tarea activa) **o** `overview/work/deuda_tecnica.md` **o** `overview/work/pendientes.md`. No los tres a la vez. **Excepción**: durante `$boot` (Paso 7) y `$close` se leen secuencialmente los tres solo para producir la síntesis/reporte, sin retenerlos juntos en contexto.
3. **Capa 3 — Nodo Específico**: Solo si el trabajo lo exige, cargar archivos de arquitectura (`overview/architecture/`) o skill reports (`overview/work/skill/`). Cargar únicamente el subdocumento del módulo o skill relevante, no toda la carpeta.

> **Regla de Confianza en la Carga**: Si un archivo de `overview/` tiene campo `Confianza: baja` o `no_verificada`, el agente debe notificarlo antes de actuar sobre esa información y priorizar verificación.
>
> **Principio *Overview-First* y Consulta $O(1)$**: Leer primero los índices/trackers en `overview/` antes de abrir archivos hermanos de código o documentación. Ante preguntas de avance o estado de archivos/ítems, consultar exclusivamente `overview/trackers/progress.md` (o tracker equivalente) en $O(1)$, prohibiendo escaneos especulativos de carpetas.

## Jurisdicción de `overview/` y Selección Contextual de Reglas

- **Localidad Horizontal**: `overview/` tiene jurisdicción exclusiva sobre sus directorios hermanos (mismo directorio padre); el agente nunca aplica reglas de un `overview/` local a carpetas por encima de su nivel.
- **Selección Contextual de Reglas y Reporte de Omisiones**: Al iniciar o auditar una tarea, identificar explícitamente qué reglas y checklists aplican según el tipo de cambio. Toda comprobación no ejecutable debe reportarse como **omitida** indicando el motivo; nunca contarla como aprobada.


## Cierre

- Ejecutar `cargo check`, `cargo test`, `cargo fmt -- --check` y `cargo clippy -- -D warnings` (si aplica). Si no hay tests → `no aplica`.
- Actualizar `overview/session.md`, `overview/work.md`, `overview/work/tasks.md`, `overview/work/deuda_tecnica.md`, `overview/work/pendientes.md`.
- Reportar: `Sesión cerrada con sincronización automática de rastreadores. Próximo: [nodo]. Estado: [verificado/no verificado/no aplica].`

## Handoff de Agente

> **Campos de firma**: `Agente:` = último agente que cerró la sesión; `Agente que reanuda:` = agente actual. Al terminar el handoff, el agente actual escribe su firma en `Agente:` y deja `Agente que reanuda:` vacío para el siguiente.

Cuando el `Agente:` en `overview/session.md` difiere del modelo actual:
1. Revisar `## Cambios` y `## Reanudar` de `session.md` y el estado abierto en `overview/work.md`.
2. Verificar el historial de intentos en bugs abiertos antes de repetir enfoques fallidos.
3. Actualizar `Agente:` con la firma propia (`[Proveedor Modelo — YYYY-MM-DD]`, formato `core/communication.md §4`).
