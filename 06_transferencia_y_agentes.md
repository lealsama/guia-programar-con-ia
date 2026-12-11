# Capítulo 06 · Transferencia y agentes (diapositivas 85–95)

> Claude trabaja mejor con un paquete coherente, reglas claras y aprobación antes de ejecutar.

## 1. La especificación central

| Elemento | Qué significa |
|---|---|
| Un acuerdo vigente | Requisitos, reglas, diseños y decisiones comparten una versión identificable |
| Registro de cambios | Ej.: "CH-03: el estado Cancelado deja de bloquear disponibilidad. Actualizar estados, API y pruebas." |
| Contradicciones | Resolverlas antes de implementar; registrar quién decidió y por qué |
| Continuidad | ChatGPT y Claude reciben el mismo paquete aprobado |

## 2. Paquete de transferencia a Claude (estructura del repositorio)

| Archivo o carpeta | Contenido |
|---|---|
| `README.md` | Propósito, cómo arrancar y alcance de la entrega |
| `docs/requisitos.md` | IDs, reglas y criterios de aceptación |
| `docs/arquitectura.md` y `adr/` | Componentes, despliegue y decisiones |
| `docs/modelos/` y `diseno/` | Diagramas, pantallas y sus versiones |
| `docs/api.yaml` | Contrato acordado de comunicación (OpenAPI) |
| `docs/plan.md` y `estado.md` | Orden de tareas, evidencia y pendientes |
| `CLAUDE.md` y `.env.example` | Instrucciones del repositorio y nombres de variables |

## 3. ¿Está listo para programar?

- **Alcance identificable:** se conoce la primera funcionalidad y sus exclusiones.
- **Comportamiento verificable:** reglas y errores tienen criterios de aceptación.
- **Contratos coherentes:** pantallas, datos y API usan los mismos conceptos.
- **Pendientes visibles:** las preguntas abiertas están registradas con su impacto.

## 4. ChatGPT y Claude en el flujo

| Momento | ChatGPT | Claude |
|---|---|---|
| Descubrimiento | Preguntas y alcance | Revisar viabilidad técnica |
| Diseño | Pantallas y especificación | Comparar con código existente |
| Transferencia | Paquete coherente y prompts | Leer archivos y proponer plan |
| Construcción | Revisar decisiones y resultados | Implementar y ejecutar pruebas |
| Revisión | Analizar evidencia y omisiones | Corregir y documentar |

## 5. Plantilla de CLAUDE.md

```markdown
Proyecto: [nombre y descripción corta].
Responde siempre en español.
Fuente funcional: docs/requisitos.md. Arquitectura: docs/arquitectura.md.
Usa los comandos documentados en README.md.
Antes de modificar archivos, presenta diagnóstico y plan, y espera aprobación.
Toda escritura respeta permisos y las reglas de negocio (RN-xx).
Mantén cambios acotados a la tarea asignada.
Al corregir un documento o prompt, entrega la versión completa actualizada.
No incluyas secretos ni datos de clientes.
Entrega archivos cambiados, verificaciones y pendientes.
```

## 6. Reglas de trabajo con Claude

| Regla | Detalle |
|---|---|
| Idioma | Respuestas, documentos y comentarios en español (fijado en CLAUDE.md) |
| Primero el análisis | Diagnóstico y propuesta; ejecuta solo tras aprobación |
| Versión completa | Cada documento o prompt corregido se entrega completo, nunca por fragmentos |
| Evidencia | Archivos cambiados, comandos y pruebas. Nada se declara terminado sin comprobarlo |

## 7. Roles de agentes

| Rol | Entrega | Responsabilidad |
|---|---|---|
| Análisis | Requisitos y aceptación | Responsable del producto |
| Arquitectura y datos | Contratos y decisiones | Coordinación técnica |
| UI/UX y frontend | Diseño e interfaz | Flujos y accesibilidad |
| Backend | Servicios y persistencia | Reglas y permisos |
| QA | Casos y evidencia | Defectos y regresiones |
| Operación | Despliegue y recuperación | Continuidad del servicio |

## 8. Coordinación y trabajo paralelo

- **Acuerdos previos:** glosario, contrato API, esquema y nombres de estados.
- **División por responsabilidad:** cada tarea con archivos, entrada, salida y criterio de finalización.
- **Dependencias:** el frontend usa datos simulados (mock) mientras el backend implementa la API.
- **Integración:** una persona revisa compatibilidad, resuelve conflictos y prueba el flujo completo.

## 9. Prompts del capítulo (plantillas)

**Primera tarea en Claude (diagnóstico):**
```
Lee README.md, CLAUDE.md y los documentos de docs/. Inspecciona el repositorio
y resume qué existe. Compara el código con [RF-xx] y [RN-xx]. Enumera
contradicciones y preguntas bloqueantes. Propón un plan breve con archivos y
verificaciones. Antes de implementar, entrega tu diagnóstico. No declares
ejecutado lo que no pudiste comprobar.
```

**Asignación a un agente:**
```
Rol: [backend/frontend/QA]. Objetivo: implementar [RF-xx]. Lee requisitos,
arquitectura y contrato API. Ámbito: [módulo] y su migración. Antes de
implementar, presenta tu plan y espera aprobación. Coordina cambios al
contrato antes de aplicarlos. Aplica permisos y evita cruces concurrentes.
Verifica éxito, datos inválidos y conflicto. Entrega cambios, comandos
ejecutados y pendientes. La integración final corresponde al coordinador.
```

## Checklist del capítulo

- [ ] Especificación con versión y registro de cambios.
- [ ] Repositorio con README, docs/, api.yaml, plan, estado y CLAUDE.md.
- [ ] Contradicciones resueltas antes de implementar.
- [ ] Roles de agentes definidos con entradas y salidas.
- [ ] Un responsable de integración.

**En resumen:** el equipo define, Claude ejecuta y el equipo verifica.

Fuentes: Anthropic (s. f.), Claude Code: best practices; Anthropic (s. f.), Claude Code: subagents.
