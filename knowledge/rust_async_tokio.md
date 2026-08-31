# Concurrencia Asíncrona con Tokio en Rust

---

## ⚡ Runtime Tokio y Async I/O

- **`#[tokio::main]`**: Punto de entrada del runtime multi-hilo.
- **Canales Tokio**:
  - `mpsc`: Multi-producer, single-consumer (envío de comandos a un worker).
  - `oneshot`: Envío único de respuesta.
  - `broadcast`: Multi-producer, multi-consumer (eventos del sistema).
  - `watch`: Single-producer, multi-consumer (último estado actualizado).

---

## 🛡️ Cancelación y Timeouts

```rust
use tokio::time::{timeout, Duration};

let res = timeout(Duration::from_secs(5), async_operation()).await;
match res {
    Ok(Ok(data)) => println!("Éxito: {:?}", data),
    Ok(Err(e)) => eprintln!("Error en operación: {:?}", e),
    Err(_) => eprintln!("Timeout alcanzado"),
}
```
