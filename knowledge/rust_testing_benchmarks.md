# Testing, Clippy y Verificación en Rust

---

## 🧪 Pruebas Unitarias e Integración

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn it_works() {
        assert_eq!(2 + 2, 4);
    }

    #[tokio::test]
    async fn test_async_op() {
        let res = async_func().await;
        assert!(res.is_ok());
    }
}
```

---

## ⚡ Comandos CLI

- `cargo check`: Validación rápida de sintaxis y tipos sin compilar binario final.
- `cargo test`: Ejecución de suite de pruebas unitarias y de integración.
- `cargo clippy -- -D warnings`: Linter oficial con cero advertencias permitidas.
- `cargo fmt -- --check`: Formateador oficial de código.
- **Workspaces grandes o RAM/swap limitados**: Acotar verificación al paquete modificado (`cargo test -p <crate>`, `cargo clippy -p <crate> -- -D warnings`) y limitar jobs paralelos (`CARGO_BUILD_JOBS=<N>`) para evitar OOM. Si se acota en cierre (`$close`), reportar el alcance parcial explícitamente.
