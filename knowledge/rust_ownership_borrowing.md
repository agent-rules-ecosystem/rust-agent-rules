# Ownership, Borrowing y Manejo Idiomático de Errores en Rust

> Guía técnica de principios fundamentales de seguridad de memoria y diseño en Rust.

---

## 🔒 Principios de Ownership y Borrowing

1. **Un solo propietario**: Cada valor en Rust tiene una variable propietaria.
2. **Borrowing**: Permite múltiples referencias inmutables (`&T`) O UNA SOLA referencia mutable (`&mut T`) a la vez.
3. **Smart Pointers**:
   - `Rc<T>` / `Arc<T>`: Concurrencia y referencia compartida (thread-safe con `Arc`).
   - `RefCell<T>` / `Mutex<T>` / `RwLock<T>`: Mutabilidad interior.

---

## 🎯 Manejo Idiomático de Errores (`Result<T, E>`)

- Evitar `unwrap()` o `expect()` en código de producción.
- Usar la macro `?` para propagar errores.
- Preferir crates como `thiserror` para definir tipos de error de librería y `anyhow` para binarios/aplicaciones.
