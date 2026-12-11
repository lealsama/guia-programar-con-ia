# Capítulo 03 · Arquitectura (diapositivas 27–50)

> La arquitectura son las decisiones que más cuesta cambiar. Se eligen con criterios medibles y se documentan.

## 1. Qué es la arquitectura

Conjunto de estructuras para razonar sobre el sistema: sus elementos, sus relaciones y sus propiedades.

| Parte | Qué decide |
|---|---|
| Arquitectura de software | Frontend, backend, módulos, datos e integraciones |
| Arquitectura de infraestructura | Entornos, redes, equipos, alojamiento y distribución |
| Decisiones con consecuencias | Cada elección afecta costo, seguridad, rendimiento y mantenimiento |

Una arquitectura completa cubre: **software y datos**, **infraestructura**, **despliegue y seguridad**, y **operación** (monitoreo, respaldos, recuperación, costo).

## 2. Qué implica cada decisión

| Decisión | En el software | En la infraestructura | En equipo y costo |
|---|---|---|---|
| Monolito modular | Un despliegue, módulos con límites claros | Un servidor o PaaS; crecer con más CPU/RAM | Equipo pequeño, operación sencilla |
| Microservicios | Servicios independientes con contratos | Varios nodos, red interna, orquestación | Más personas, monitoreo y costo |
| Base relacional | Transacciones e integridad | SSD, RAM para índices, respaldos externos | Administración o servicio gestionado |
| Eventos y colas | Procesos asíncronos y reintentos | Broker de mensajes y trabajadores | Depuración más compleja |
| Nube o local | Configuración por entorno | Proveedor externo o equipos propios | Gasto mensual o inversión inicial |

## 3. Estilos de arquitectura

| Enfoque | Qué organiza | Cuándo considerarlo |
|---|---|---|
| Monolito modular | Una unidad desplegable con módulos | Entrega y operación sencillas |
| Capas y niveles | Presentación, lógica y datos | Separar responsabilidades |
| Cliente-servidor | Clientes piden servicios a un servidor | Varios dispositivos usan el mismo proceso |
| Hexagonal / Clean | Dominio separado de detalles externos | Proteger la lógica de cambios de UI o datos |
| Microservicios | Servicios autónomos por capacidad | Coordinar despliegues y datos distribuidos |
| Orientada a eventos | Productores y consumidores de hechos | Manejar duplicados, orden y consistencia |
| Web + cola + trabajador | La web delega tareas largas | Controlar reintentos y estado |

MVC organiza presentación; no decide dónde se aloja. No existe una arquitectura mejor para todos.

## 4. Dónde vive el software

| Ubicación | Qué resolver |
|---|---|
| Local (on premises) | Equipo, energía, red, seguridad física y soporte |
| Nube | Conectividad, región, permisos y costos |
| Híbrida | Integración, latencia y responsabilidades |

| Opción de alojamiento | Qué verificar |
|---|---|
| Hosting compartido | Compatibilidad del backend y límites |
| VPS / dedicado | Administración, parches y capacidad |
| PaaS | Tecnologías admitidas, límites y costos |
| Contenedores | En qué servidor o plataforma correrán |
| Serverless | Duración, concurrencia, costos |

## 5. Atributos de calidad (ISO/IEC 25010:2023)

Nueve características. Cada una debe tener una meta medible:

| Característica | Ejemplo de meta |
|---|---|
| Adecuación funcional | Cálculos y reglas sin error |
| Eficiencia de desempeño | p95 menor a 2 s con N usuarios |
| Compatibilidad | La API sirve a web y app |
| Capacidad de interacción | Tarea en ≤ 3 pantallas, también a 360 px |
| Fiabilidad | Disponibilidad mensual de 99,5 % |
| Seguridad | Cero accesos sin permiso en pruebas |
| Mantenibilidad | Cambiar una regla sin tocar otros módulos |
| Flexibilidad | Mismo paquete en PaaS o VPS |
| Protección (safety) | El sistema impide una acción peligrosa |

## 6. Escenarios de calidad medibles

Plantilla de 6 partes: **Fuente → Estímulo → Artefacto → Entorno → Respuesta → Medida**.

| Parte | Desempeño (ejemplo) | Disponibilidad (ejemplo) |
|---|---|---|
| Fuente | 50 usuarios conectados | Falla de hardware |
| Estímulo | Consultan a la vez | El servidor deja de responder |
| Artefacto | API | Servicio |
| Entorno | Hora pico | Producción |
| Respuesta | Devuelve resultados | Se restaura en otra instancia |
| Medida | p95 < 2 s | RTO 15 min, RPO 1 h |

Un atributo solo orienta el diseño cuando se expresa como escenario que se puede probar.

## 7. Modelo C4 (vistas)

| Nivel | Muestra | Público |
|---|---|---|
| 1. Contexto | Personas y sistemas externos | Clientes y dirección |
| 2. Contenedores | Apps y almacenes de datos | Equipo técnico |
| 3. Componentes | Partes de un contenedor | Desarrolladores |
| 4. Código | Clases y funciones | Quien implementa |

Alternativa: modelo 4+1 de Kruchten (vistas lógica, proceso, desarrollo, física y escenarios).

## 8. Cómo seleccionar la arquitectura

1. **Negocio y restricciones:** procesos, usuarios, sedes, equipos, integraciones, conectividad.
2. **Atributos de calidad:** seguridad, rendimiento, disponibilidad, recuperación con metas.
3. **Equipo y presupuesto:** capacidad técnica, soporte, plazo, costo total.
4. **Comparación y evidencia:** contrastar opciones, probar riesgos y registrar en un ADR.

### Matriz de decisión ponderada (ejemplo)

| Criterio (peso) | Monolito en PaaS | Microservicios | Monolito local |
|---|---|---|---|
| Costo total (25 %) | 4 | 2 | 2 |
| Simplicidad de operación (20 %) | … | … | … |
| Seguridad y respaldos (20 %) | … | … | … |
| Escalabilidad (15 %) | … | … | … |
| Capacidad del equipo (20 %) | … | … | … |
| **Total ponderado** | **4,25** | **2,85** | **2,60** |

Escala 1 a 5. Los pesos se acuerdan con el cliente.

## 9. Dimensionar el hardware

| Recurso | Fórmula |
|---|---|
| Carga | Usuarios concurrentes × solicitudes/min = solicitudes/s en pico |
| CPU | Núcleos ≈ solicitudes/s × tiempo CPU por solicitud ÷ uso objetivo (máx. 70 %) |
| Memoria | App + conexiones + caché de la base (índices en RAM) |
| Almacenamiento | Registros × tamaño × años de retención + archivos + respaldos |
| Red | Ancho de banda = solicitudes/s × tamaño de respuesta |
| Continuidad | RPO y RTO definen respaldos y redundancia |

Ejemplo: 30 usuarios, 1 solicitud cada 6 s → 5 sol/s; 40 ms CPU → 0,3 núcleos → 2 vCPU con margen; 4 GB RAM; respaldos diarios con 30 días de retención. Se confirma con pruebas de carga.

## 10. Local, nube o híbrida

| Aspecto | Local | Nube | Híbrida |
|---|---|---|---|
| Inversión | Compra de equipos | Pago mensual por uso | Ambas |
| Seguridad | Toda de la organización | Compartida con el proveedor | Por componente |
| Escalabilidad | Limitada | Bajo demanda | Según componente |
| Conviene cuando | Datos no pueden salir o no hay internet | Equipo pequeño, crecimiento incierto | Integrar sistemas existentes |

## 11. Seguridad desde el diseño

- **Identidad y permisos:** autenticación (quién) y autorización (qué puede hacer).
- **Datos y secretos:** datos sintéticos; credenciales fuera del código y de los prompts.
- **Validación y auditoría:** el servidor valida entradas y registra operaciones.
- **Recuperación:** HTTPS, actualizaciones, copias y restauración comprobada.

## 12. Los seis pilares de AWS Well-Architected (lista de revisión)

Excelencia operativa · Seguridad · Fiabilidad · Eficiencia del rendimiento · Optimización de costos · Sostenibilidad.

## 13. ADR (Architecture Decision Record)

Registro breve de una decisión:

```
# ADR-01: [título]
Decisión: ...
Motivo: ...
Consecuencias: ...
```

## 14. Datos, API y consistencia

- Entidades con identificadores únicos.
- Integridad referencial entre registros.
- Contrato API: método, ruta, entrada, respuestas y errores.
- Concurrencia: protección transaccional en el servidor o la base.

## Checklist del capítulo

- [ ] Metas de calidad medibles (escenarios).
- [ ] Vista C4 de contexto y contenedores.
- [ ] Matriz ponderada con 2–3 opciones.
- [ ] Cálculo de capacidad.
- [ ] Ubicación elegida (local/nube/híbrida).
- [ ] ADR escrito.

**En resumen:** primero los atributos de calidad, después la tecnología y el hardware.

Fuentes: Bass, Clements y Kazman (2021); SWEBOK v4.0 (2024), cap. 2; Microsoft (s. f.), Architecture styles; AWS (2024), Well-Architected; ISO/IEC 25010:2023; Brown (s. f.), C4; Kruchten (1995); Nygard (2011).
