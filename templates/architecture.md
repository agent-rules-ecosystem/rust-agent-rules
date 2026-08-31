# Arquitectura Viva del Proyecto (Hub Raíz)

```mermaid
graph TD
    Client[Cliente / Red Industrial / I/O] --> Delivery[Delivery Layer / Entrypoint]
    Delivery --> CoreLogic[Core Logic / Domain]
    CoreLogic --> Storage[Storage / Async Tokio Worker / Hardware Adapter]
```

## Subdocumentos de Arquitectura (Spoke)
- [Mapa de Rutas](overview/architecture/routes_map.md)
- [Flujo de Datos](overview/architecture/core/data_flow.md)
- [Reglas de Importación](overview/architecture/core/import_rules.md)
