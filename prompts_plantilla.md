# Los 8 prompts del curso (plantillas generales)

Cambia lo que está entre [corchetes] por los datos de tu proyecto.

## Prompt 1 · Descubrir la necesidad (análisis)

```
Actúa como analista de software. Quiero una [webapp/app] para [tipo de
negocio] con [alcance: sedes, usuarios]. Primero describe el problema,
usuarios y procesos actuales. Identifica preguntas sobre [procesos clave] y
permisos. Separa hechos, supuestos y decisiones pendientes. Entrega un resumen
y una propuesta de alcance inicial. En esta etapa trabaja únicamente el
análisis. Explica primero cómo funciona el negocio y valida sus reglas antes
de proponer tecnología.
```

## Prompt 2 · Revisar el diseño

```
Revisa las pantallas adjuntas contra [RF-xx, RF-yy y RN-xx]. Enumera pantallas
y estados faltantes. Describe navegación, validaciones y permisos por rol.
Considera teléfono, tableta y computadora. Conserva la identidad visual
aprobada. Entrega observaciones y una especificación de comportamiento.
Registra cada cambio con su requisito y versión.
```

## Prompt 3 · Modelar con IA (UML)

```
Usa [RF-xx] y [RN-xx] como fuente de verdad. Genera casos de uso, clases,
estados y secuencia. Entrega el código de diagramación y una explicación.
Indica multiplicidades, eventos y caminos de error. Señala contradicciones
entre los modelos. Conserva los nombres del glosario aprobado. Identifica qué
simplificaciones hiciste.
```

## Prompt 4 · Primera tarea en Claude (diagnóstico)

```
Lee README.md, CLAUDE.md y los documentos de docs/. Inspecciona el repositorio
y resume qué existe. Compara el código con [RF-xx] y [RN-xx]. Enumera
contradicciones y preguntas bloqueantes. Propón un plan breve con archivos y
verificaciones. Antes de implementar, entrega tu diagnóstico. No declares
ejecutado lo que no pudiste comprobar.
```

## Prompt 5 · Asignación a un agente

```
Rol: [backend/frontend/QA]. Objetivo: implementar [RF-xx]. Lee requisitos,
arquitectura y contrato API. Ámbito: [módulo] y su migración. Antes de
implementar, presenta tu plan y espera aprobación. Coordina cambios al
contrato antes de aplicarlos. Aplica permisos y evita cruces concurrentes.
Verifica éxito, datos inválidos y conflicto. Entrega cambios, comandos
ejecutados y pendientes. La integración final corresponde al coordinador.
```

## Prompt 6 · Implementación acotada

```
Implementa [RF-xx] conforme al plan revisado. Respeta el contrato
[MÉTODO /api/ruta]. Incluye validación, autorización y protección
concurrente. Conecta el formulario con persistencia real de prueba. Añade
verificaciones para éxito, 422, 403 y 409. Ejecuta los comandos disponibles
del proyecto. Resume cambios y evidencia. Identifica lo pendiente. Actualiza
docs/estado.md.
```

## Prompt 7 · Corregir un defecto

```
Defecto [BUG-xx]: [descripción]. Esperado: [resultado correcto].
Real: [lo que pasa]. Adjunto pasos, datos sintéticos y registros. Reproduce
el defecto e identifica su causa. Presenta el diagnóstico y la corrección
propuesta; aplícala después de la aprobación, junto con una prueba de
regresión. Explica qué cambió y muestra la evidencia obtenida.
```

## Prompt 8 · Auditoría de seguridad

```
Rol: QA de seguridad. Objetivo: verificar el flujo de [funcionalidad] contra
OWASP Top 10:2025 en el entorno de pruebas autorizado. Usa solo datos
sintéticos. Revisa control de acceso por rol, consultas parametrizadas,
escape de salida, cookies de sesión, cabeceras y manejo de errores. Ejecuta
npm audit y las pruebas existentes. Antes de corregir, entrega los hallazgos
con severidad, evidencia y propuesta, y espera aprobación. No declares
corregido lo que no volviste a probar.
```

## Plantilla de CLAUDE.md

```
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

## Orden de uso

| Etapa | Prompt |
|---|---|
| Análisis | 1 |
| Diseño de pantallas | 2 |
| Modelado | 3 |
| Arranque con Claude | 4 |
| Repartir trabajo | 5 |
| Construir | 6 |
| Corregir errores | 7 |
| Revisar seguridad | 8 |
