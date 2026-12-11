# Guía general: Cómo programar con IA

Resumen general del curso "Cómo programar con IA" (Ing. Raúl Fernández, UJCV, 157 diapositivas).
Sirve como guía reutilizable para cualquier proyecto de software. No está atada a ninguna empresa.

## Idea central del método

> El equipo define, la IA ayuda a ejecutar y el equipo verifica.
> Resultado esperado: software que se puede comprender, demostrar y mantener.

## Las 5 ideas que guían todo

1. **Entender antes de construir.** El negocio, sus reglas y sus usuarios definen qué vale la pena programar.
2. **Verificable o no es requisito.** Criterios de aceptación, escenarios de calidad y pruebas reproducibles.
3. **Todo cambio queda documentado.** Especificación, ADR, modelos y código cuentan la misma historia.
4. **Seguridad desde el diseño.** Se diseña, se prueba y se automatiza en todo el ciclo.
5. **El equipo decide.** La IA propone y ejecuta; las personas aprueban y responden por el resultado.

## Archivos de esta guía

| Archivo | Capítulo | Diapositivas | Para qué sirve |
|---|---|---|---|
| `01_fundamentos.md` | Fundamentos | 1–12 | Conceptos de IA, roles y método |
| `02_analisis_y_diseno.md` | Análisis y diseño | 13–26 | Requisitos, historias, alcance, pantallas |
| `03_arquitectura.md` | Arquitectura | 27–50 | Elegir arquitectura, calidad, hardware, ADR |
| `04_bases_de_datos.md` | Bases de datos | 51–66 | DER, cardinalidad, normalización, SQL |
| `05_modelado_uml.md` | Modelado UML | 67–84 | Los 14 diagramas y cuál usar |
| `06_transferencia_y_agentes.md` | Transferencia y agentes | 85–95 | Paquete para Claude, CLAUDE.md, agentes |
| `07_implementacion_y_calidad.md` | Implementación y calidad | 96–108 | Incrementos, contrato API, pruebas, Git |
| `08_seguridad_web.md` | Seguridad web | 109–119 | SSDF, OWASP Top 10, pruebas de seguridad |
| `09_despliegue.md` | Despliegue | 120–133 | GitHub, Supabase, Cloudflare, MariaDB |
| `10_taller_y_evaluacion.md` | Taller y evaluación | 134–142 | Talleres, rúbrica, lista de entrega |
| `11_trabajo_con_personas.md` | Trabajo con personas | 143–148 | Roles, acuerdos, coordinación, revisión |
| `12_resumen_y_referencias.md` | Resumen y referencias | 149–157 | Resumen final y bibliografía APA |
| `prompts_plantilla.md` | Todos | — | Los 8 prompts del curso, listos para copiar |

## Orden recomendado para un proyecto nuevo

1. Fundamentos → entender el método.
2. Análisis y diseño → requisitos y pantallas.
3. Arquitectura → decidir cómo se organiza y dónde vive.
4. Bases de datos → modelar los datos.
5. UML → solo los diagramas que resuelven dudas.
6. Transferencia → armar el paquete para Claude.
7. Implementación → construir por incrementos con evidencia.
8. Seguridad → revisar contra OWASP.
9. Despliegue → publicar con reversión.
10. Trabajo en equipo → acuerdos y revisión mutua.

Fuente: Fernández, R. Cómo programar con IA (material de clase, UJCV, v2).
