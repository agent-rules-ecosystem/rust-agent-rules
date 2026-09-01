# 🦀 Rust Agent Rules (`rust-agent-rules`)

> Repositorio oficial de gobernanza y protocolos de actuación para Agentes de IA en proyectos desarrollados en **Rust**.

---

## 📌 Descripción

`rust-agent-rules` es el núcleo de gobernanza y directivas para cualquier proyecto de software en **Rust** (sistemas embebidos/PLCs, drivers, backend Tokio/Axum, WebAssembly, CLI, microservicios de ultra-alta velocidad). Se instala como submódulo git en `.agents/` dentro del repositorio huésped.

---

## 📁 Estructura del Core

```
rust-agent-rules/
├── AGENTS.md               ← Directiva universal de bootstrap
├── README.md               ← Documentación principal
├── adapters/               ← Adaptadores para Gemini, Claude, Cursor, OpenAI
├── core/                   ← Motor operativo de gobernanza
│   ├── brain.md            ← Lógica de decisión, handoffs y triaje
│   ├── commands.md         ← Comandos con prefijo $ ($boot, $work, $archi, $close, etc.)
│   ├── communication.md    ← Modo Cavernícola y reglas de ahorro de tokens
│   ├── learning_protocol.md← Protocolo de 3 Vías y Filtro Agnóstico
│   └── path_map.md         ← Mapa canónico de rutas Rust (Cargo workspace, src/lib.rs, src/main.rs)
├── knowledge/              ← Guías técnicas Rust (Ownership, Async Tokio, Testing/Clippy)
├── skills/                 ← Catálogo de habilidades Rust compatibles
└── templates/              ← Plantillas para scaffold de overview/ en el proyecto
```

---

## ⚡ Comandos Principales

- `$boot`: Inicializa la sesión, ejecuta el scaffold de `overview/`, audita linters (`cargo clippy`, `cargo check`) y líneas de código (>250L).
- `$work [descripción]`: Registra una nueva tarea/bug con sincronización simultánea en `overview/`.
- `$archi`: Audita y modulariza la arquitectura viva del proyecto bajo el estándar Hub & Spoke (`ARCHITECTURE_STANDARD.md`).
- `$status`: Diagnóstico compacto del estado actual del sistema.
- `$close`: Valida los tests (`cargo test`), ejecuta `cargo clippy`, actualiza rastreadores y cierra la sesión.

---

## 🚀 Instalación en un Proyecto Rust

```bash
git submodule add git@github.com:Agent-Rules-Ecosystem/rust-agent-rules.git .agents
```

## ⚡ Quick Start

**1. Instala la gobernanza en tu proyecto**
```bash
git submodule add git@github.com:Agent-Rules-Ecosystem/rust-agent-rules.git .agents
```

**2. Inicia el agente**
```text
$boot
```

**3. Registra tu primera tarea**
```text
$work implementar trait de serialización para el módulo de datos
```

---
