# Capítulo 07 · Implementación y calidad (diapositivas 96–108)

> Se construye por incrementos completos y cada resultado se acompaña de evidencia.

## 1. Plan por incrementos (plantilla)

| Incremento | Resultado comprobable |
|---|---|
| 0. Base | El proyecto arranca y la configuración de ejemplo funciona |
| 1. Identidad | Ingreso y permisos operan en el servidor |
| 2. Catálogo / datos principales | Lista y consulta de datos persistentes |
| 3. Flujo principal | Flujo completo con validación y conflicto |
| 4. Calidad | Pruebas, accesibilidad y revisión de seguridad |
| 5. Entrega | Entorno de prueba, manual y restauración |

## 2. Una funcionalidad de extremo a extremo

1. **Interfaz:** el usuario elige y envía datos.
2. **API:** valida identidad, permisos y formato.
3. **Dominio y datos:** aplica la regla de negocio y guarda de forma segura.
4. **Respuesta y revisión:** la pantalla muestra éxito o conflicto; QA prueba ambos caminos.

## 3. Contrato API (plantilla de códigos HTTP)

| Elemento | Acuerdo |
|---|---|
| Operación | `POST /api/[recurso]` |
| Entrada | Campos requeridos |
| Éxito | **201** con id y estado |
| Datos inválidos | **422** con errores por campo |
| Sin identidad / sin permiso | **401** / **403** |
| Conflicto (regla de negocio) | **409** con un código de error (ej. `RECURSO_CONFLICTO`) |

## 4. Niveles de prueba

| Nivel | Qué comprueba | Ejemplo |
|---|---|---|
| Unidad | Una regla aislada | Detectar cruce de intervalos |
| Integración | Colaboración entre componentes | API y base rechazan el conflicto |
| Extremo a extremo (E2E) | Recorrido completo | Crear un registro desde el navegador |
| Aceptación | La necesidad del usuario | El usuario confirma sin duplicados |
| Concurrencia | Solicitudes simultáneas | Solo una solicitud incompatible persiste |
| Regresión | Funciones anteriores | Lo que ya servía sigue sirviendo |

## 5. Reporte de un defecto (plantilla)

```
Defecto BUG-xx: [descripción].
Esperado: [resultado correcto].
Real: [lo que pasa].
Adjunto: pasos, datos sintéticos y registros.
```

## 6. Git y revisión

| Concepto | Qué es |
|---|---|
| Commit | Conjunto coherente de cambios con mensaje |
| Rama | Línea de trabajo para una tarea |
| Revisión | Comparar diferencias antes de integrar |
| Recuperación | El historial permite investigar y revertir |

## 7. Continuidad entre sesiones (`docs/estado.md`)

- **Resumen de estado:** qué funciona, versión actual, tarea en curso.
- **Decisiones vigentes:** ADR, requisitos y contratos aprobados.
- **Evidencia y pendientes:** pruebas ejecutadas, limitaciones, errores reproducibles.
- **Siguiente paso concreto:** objetivo, archivos y criterio de aceptación.

## 8. Despliegue y entrega

| Elemento | Qué incluye |
|---|---|
| Entornos | Desarrollo, pruebas y producción |
| Configuración | Variables, dominio, HTTPS, datos y permisos |
| Publicación | Versión identificada, migraciones revisadas, flujo principal probado |
| Reversión | Cómo volver a la versión o datos anteriores si falla |

## 9. Operación y mantenimiento

- **Observabilidad:** registros, métricas y alertas.
- **Respaldos:** retención definida y restauración ensayada.
- **Mantenimiento:** defectos, actualizaciones y cambios del negocio.
- **Fin de vida:** exportar, conservar o eliminar datos y cerrar el servicio.

## 10. Errores frecuentes al programar con IA

| Error | Mejora |
|---|---|
| Pedir todo en un mensaje | Dividir por entregas y criterios |
| Cambiar diseños sin registrar | Actualizar la especificación vigente |
| Aceptar capturas como prueba | Comprobar persistencia y errores |
| Delegar sin contrato común | Acordar API, datos y responsabilidades |
| Confiar en "ya está listo" | Pedir evidencia y revisar |
| Publicar sin plan de datos | Verificar migraciones y recuperación |

## 11. Responsabilidad y aprendizaje

- **Autoría:** declarar qué aportó la IA y qué revisó la persona.
- **Comprensión:** poder explicar el código, reglas y decisiones sin el chat.
- **Información:** datos sintéticos; respetar permisos de materiales y repositorios.
- **Evaluación:** entregar evidencia del proceso y demostrar el funcionamiento.

## 12. Prompts del capítulo (plantillas)

**Implementación acotada:**
```
Implementa [RF-xx] conforme al plan revisado. Respeta el contrato [MÉTODO /ruta].
Incluye validación, autorización y protección concurrente. Conecta el
formulario con persistencia real de prueba. Añade verificaciones para éxito,
422, 403 y 409. Ejecuta los comandos disponibles del proyecto. Resume cambios
y evidencia. Identifica lo pendiente. Actualiza docs/estado.md.
```

**Corregir un defecto:**
```
Defecto BUG-xx: [descripción]. Esperado: [resultado]. Real: [resultado].
Adjunto pasos, datos sintéticos y registros. Reproduce el defecto e identifica
su causa. Presenta el diagnóstico y la corrección propuesta; aplícala después
de la aprobación, junto con una prueba de regresión. Explica qué cambió y
muestra la evidencia obtenida.
```

## Checklist del capítulo

- [ ] Plan de incrementos con resultado comprobable.
- [ ] Contrato API con 201, 422, 401/403 y 409.
- [ ] Pruebas de unidad, integración, E2E, concurrencia y regresión.
- [ ] Git con ramas y revisión.
- [ ] `docs/estado.md` actualizado al final de cada sesión.
- [ ] Plan de reversión y respaldos.

**En resumen:** una captura no demuestra que algo funciona; una prueba reproducible sí.

Fuentes: Sommerville (2016), caps. 2 y 8; SWEBOK v4.0 (2024), caps. 5, 6 y 8; AWS (2024), Well-Architected.
