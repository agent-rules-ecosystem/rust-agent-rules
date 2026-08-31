# Protocolo de Aprendizaje Continuo y Filtro Agnóstico — rust-agent-rules

## Protocolo de 3 Vías

```mermaid
graph LR
    A["1. Proyecto Local<br>($learn en overview/learning.md)"] --> B["2. Filtro Agnóstico<br>(Abstracción de contexto cliente)"]
    B --> C["3. Promoción Oficial<br>(PR hacia rust-agent-rules en .agents/)"]
```

1. **Captura Local**: Durante el desarrollo, cualquier patrón Rust reutilizable se registra en `overview/learning.md` mediante `$learn`.
2. **Filtro Agnóstico**: Se convierten los detalles específicos en abstracciones de diseño Rust (ej: manejo seguro de `Result<T, E>`, abstracción de traits, zero-cost abstractions, patrones con Tokio `select!`, etc.).
3. **Promoción Oficial**: Las lecciones validadas se promueven al repositorio central `rust-agent-rules`.
