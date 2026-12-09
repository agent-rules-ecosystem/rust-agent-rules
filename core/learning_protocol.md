# 📋 Protocolo de Aprendizaje Inmutable

## 🔒 Principio de Inviolabilidad Absoluta

> **REGLA MÁXIMA DEL ECOSISTEMA — INVIOLABLE:**
> Ningún agente ni proyecto cliente puede **jamás** modificar, editar, reemplazar o sobrescribir archivos dentro de `.agents/` ni `.skill/`.
>
> - `.agents/` → Repositorio de gobernanza de **solo lectura** para el proyecto cliente.
> - `.skill/` → Skills instaladas como submódulos Git de **solo lectura** para el proyecto cliente.
> - **Congelamiento de submódulos**: Mantener `*-agent-rules` y `*-agent-skill` en los commits fijados por el repositorio padre; no actualizarlos ni atenderlos localmente desde el proyecto cliente.
>
> **Todo flujo de aprendizaje, propuesta o mejora generada por el agente o por la ejecución de skills debe registrarse EXCLUSIVAMENTE en `overview/learning.md` del proyecto.** Nunca en `.agents/` ni en `.skill/`.

---

## ⚡ Comandos del Protocolo de Aprendizaje

### `$learn [<skill>] [texto]`
**Propósito**: Registrar en `overview/learning.md` un aprendizaje general o una propuesta orientada a una skill específica, **siempre** aplicando el **Filtro Agnóstico** y **sin tocar `.skill/` ni `.agents/` bajo ninguna circunstancia**.

**Protocolo**:
1. Validar y abstraer el texto con el **Filtro Agnóstico**: eliminar código, nombres de módulos y rutas específicas del proyecto; convertir a principio general o de arquitectura.
2. **Enrutamiento**:
   - **General (sin `<skill>`)**: agregar bajo `## 📌 Propuestas de mejora`:
     ```
     - propuesta en términos agnósticos de arquitectura...
     ```
   - **Skill específica (con `<skill>`, ej. `$learn [nombre-skill] texto` o `$learn nombre-skill: texto`)**: distinguir si es transversal o específica de dominio y agregar con la **convención de etiquetado obligatoria**:
     ```
     - [nombre-skill] propuesta de mejora en términos agnósticos...
     ```
3. Si `overview/learning.md` no existe, crearlo desde `templates/learning.md`.
4. Confirmar: `Aprendizaje registrado en overview/learning.md.` (o `Propuesta para [nombre-skill] registrada en overview/learning.md.`).

---

### `$revlearn`
**Propósito**: Revisar y clasificar **todas** las propuestas (generales del core y etiquetadas `[nombre-skill]`) dentro de `overview/learning.md` del **governing repo** (`*-agent-rules`). **Solo se ejecuta durante el `$boot` o revisión del repositorio oficial de gobernanza**.

**Todo el resultado de esta revisión queda en `overview/learning.md`. El agente no toca ningún otro repositorio ni submódulo.**

**Protocolo**:
1. Leer `overview/learning.md` del governing repo.
2. Para cada bullet en `## 📌 Propuestas de mejora` (general o `- [nombre-skill]`):
   - Validar Filtro Agnóstico + Evaluación de 3 Vías.
   - ✅ **Aplicada**: La mejora ya fue documentada o incorporada → mover a `## 📜 Histórico de mejoras aplicadas` con fecha.
   - ❌ **Rechazada**: Es demasiado específica, viola el Filtro Agnóstico o no aplica → eliminar con nota de razón al final de la línea.
   - ⏳ **Pendiente**: Válida y aún no incorporada → conservar en `## 📌 Propuestas de mejora`.
3. Confirmar: `$revlearn completado. [N] aplicadas al Histórico, [N] pendientes, [N] rechazadas.`

> **Nota**: El agente documenta en `overview/learning.md`. La incorporación física de una mejora a una skill externa la realiza el **mantenedor del repositorio** en el repo oficial de la skill — no el agente desde el proyecto.

---

## 📁 Estructura Canónica de `overview/learning.md`

```markdown
# 📚 Learning & Propuestas de Mejora

## 📌 Propuestas de mejora

- aprendizaje general agnóstico...
- [i18n-agent-skill] propuesta específica de la skill i18n...
- [monitoring-agent-skill] propuesta específica de monitoring...

## 📜 Histórico de mejoras aplicadas

- [YYYY-MM-DD] [nombre-skill] descripción breve de lo documentado.
```

---

## 🔁 Ciclo de Vida Completo

```mermaid
graph TD
    A["Proyecto Cliente"] -- "$learn [<skill>]" --> B["overview/learning.md\n## 📌 Propuestas de mejora"]
    B -- "$revlearn\n(solo en governing repo *-agent-rules)" --> C{"Clasificación"}
    C -- "✅ Aplicada" --> D["overview/learning.md\n## 📜 Histórico de mejoras aplicadas"]
    C -- "❌ Rechazada" --> E["Eliminada con nota de razón"]
    C -- "⏳ Pendiente" --> B
```

> **Todos los nodos terminan en `overview/learning.md`.** El agente nunca escribe en `.agents/` ni en `.skill/`.
