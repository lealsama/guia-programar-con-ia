# Capítulo 02 · Análisis y diseño (diapositivas 13–26)

> Una necesidad se vuelve software cuando se expresa en requisitos verificables y pantallas con todos sus estados.

## 1. SDLC: ciclo de vida del software

Proceso para planificar, desarrollar, entregar y mantener un sistema. Gestiona calidad, costo, riesgos y necesidades. La IA apoya; el equipo revisa y decide.

**Fases:** Planificar → Analizar → Diseñar → Construir → Probar → Desplegar → Operar → (mejora continua)

| Fase | Pregunta principal | Evidencia |
|---|---|---|
| Planificación | ¿Qué problema vale la pena resolver? | Objetivo y viabilidad |
| Análisis | ¿Qué debe hacer el sistema? | Requisitos y criterios |
| Diseño | ¿Cómo se organizará? | Arquitectura, datos y UI |
| Implementación | ¿Cómo lo construimos? | Código y migraciones |
| Verificación | ¿Cumple lo requerido? | Pruebas y defectos |
| Despliegue | ¿Cómo lo publicamos? | Versión y reversión |
| Operación y retiro | ¿Cómo continúa o termina? | Monitoreo y plan de datos |

## 2. Modelos para organizar el ciclo

| Enfoque | Idea central | Cuándo usarlo |
|---|---|---|
| Cascada | Fases secuenciales | Requisitos estables y entregables definidos |
| Modelo V | Une niveles de diseño con niveles de prueba | Planear verificaciones desde los requisitos |
| Incremental | Entrega funciones por partes | Publicar primero un flujo completo |
| Iterativo | Refina en ciclos | Mejorar diseños tras revisiones |
| Espiral | Ciclos alrededor del riesgo | Explorar incertidumbre técnica |
| Ágil | Inspección frecuente y adaptación | Backlog y entregas cortas |

**Ciclo de cada cambio:** Especificar (requisito y aceptación) → Diseñar (pantallas y decisiones) → Construir (código y datos) → Comprobar (evidencia y revisión). Siempre una versión vigente y evidencia en cada entrega.

## 3. Cómo describir un caso (plantilla)

| Campo | Qué escribir |
|---|---|
| Problema | Qué falla hoy y por qué |
| Usuarios | Roles que usarán el sistema |
| Resultado inicial | Lo mínimo que debe lograr la primera versión |
| Supuestos | Límites del ejercicio: sedes, moneda, datos de prueba, zona horaria |

## 4. Requisitos y reglas del negocio

| Tipo | Definición | Ejemplo de formato |
|---|---|---|
| RF · requisito funcional | Acción o comportamiento requerido | RF-01: crear un registro |
| RNF · requisito no funcional | Calidad o restricción verificable | RNF-01: p95 menor a 2 s con la carga acordada |
| RN · regla de negocio | Condición del dominio | RN-01: impedir registros activos superpuestos |
| Restricción | Límite impuesto al proyecto | Alojamiento compatible con el presupuesto |

Los códigos (RF-01, RNF-01, RN-01) llevan un número correlativo.

## 5. Historia de usuario y criterios de aceptación

**Formato:** Como *[rol]* quiero *[acción]* para *[beneficio]*.

**Criterios Dado–Cuando–Entonces:**
- **Escenario válido:** Dado [condición], cuando [acción], entonces [resultado correcto].
- **Conflicto:** Dado [estado incompatible], cuando [acción], entonces [rechazo sin duplicar].
- **Permiso:** Dado un usuario sin acceso, el servidor rechaza la operación.

## 6. Alcance

Dividir en tres columnas:

| Primera entrega | Versión posterior | Fuera del ejercicio |
|---|---|---|
| Lo mínimo funcional (login, catálogo, flujo principal) | Funciones de segunda prioridad | Lo que no se hará (pagos reales, facturación fiscal, integraciones bancarias…) |

## 7. Trazabilidad

Cada necesidad debe llegar a un requisito, un diseño y una prueba.

| Necesidad | Requisito | Diseño | Prueba |
|---|---|---|---|
| Evitar duplicados | RF-xx y RN-xx | Entidad y secuencia | Dos solicitudes simultáneas |
| Separar permisos | RF-xx | Roles y API | Rechazo sin permiso |
| Usar en teléfono | RNF-xx | Vista móvil | Flujo a 360 px de ancho |

## 8. UI/UX y prototipos

| Término | Qué es |
|---|---|
| UX (experiencia de usuario) | Organiza el recorrido para que la persona complete su tarea |
| UI (interfaz) | Controles, jerarquía, tipografía, color y estados visuales |
| Wireframe | Boceto de baja fidelidad: estructura y navegación |
| Mockup | Maqueta visual estática con colores, imágenes y tipografía |
| Prototipo | Simulación interactiva para validar el flujo con usuarios |

## 9. Inventario de pantallas y estados

Cada pantalla debe tener todos sus estados:

| Pantalla tipo | Estados necesarios | Versión móvil |
|---|---|---|
| Acceso | Inicial, error, recuperación | Formulario accesible |
| Lista | Cargando, vacío, error, lista | Búsqueda y lista legible |
| Consulta | Sin filtros, resultado, sin resultado | Control usable |
| Formulario | Validación, conflicto, éxito | Resumen antes de guardar |

## Checklist del capítulo

- [ ] Elegí un modelo de ciclo (incremental o ágil son lo usual).
- [ ] Tengo RF, RNF, RN y restricciones con código.
- [ ] Cada historia tiene criterios Dado–Cuando–Entonces (éxito, conflicto, permiso).
- [ ] El alcance tiene tres columnas.
- [ ] Hay matriz de trazabilidad.
- [ ] Cada pantalla tiene todos sus estados y versión móvil.

**En resumen:** lo que no se puede verificar todavía no es un requisito.

Fuentes: AWS e IBM (s. f.), SDLC; Sommerville (2016), caps. 2 y 3; SWEBOK v4.0 (2024), cap. 1; ISO/IEC/IEEE 29148:2018; Cohn (2004); ISO 9241-210:2019.
