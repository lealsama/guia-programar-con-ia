# Capítulo 05 · Modelado UML (diapositivas 67–84)

> UML ofrece 14 diagramas; se eligen solo los que responden una pregunta del proyecto.

UML (Lenguaje Unificado de Modelado) representa aspectos de un sistema. Versión de referencia: UML 2.5.1 (OMG, 2017).

## 1. Los 14 diagramas

### Estructurales (7)

| # | Diagrama | Qué muestra | Cuándo usarlo |
|---|---|---|---|
| 1 | Clases | Tipos del dominio, atributos, operaciones y relaciones | Diseñar entidades y responsabilidades |
| 2 | Objetos | Instancias concretas y sus vínculos en un momento | Comprobar un ejemplo del modelo de clases |
| 3 | Paquetes | Agrupación lógica y dependencias | Definir límites entre áreas de código |
| 4 | Componentes | Unidades de software, interfaces y dependencias | Planear módulos reemplazables e integraciones |
| 5 | Estructura compuesta | Partes internas de un clasificador | Explicar la colaboración dentro de un componente |
| 6 | Despliegue | Nodos, entornos de ejecución y artefactos | Definir dónde funcionará el sistema |
| 7 | Perfiles | Extensiones de UML con estereotipos | Adaptar el vocabulario a un dominio |

### Comportamiento (3 + 4 de interacción)

| # | Diagrama | Qué muestra | Cuándo usarlo |
|---|---|---|---|
| 8 | Casos de uso | Objetivos que actores logran con el sistema | Acordar alcance funcional con usuarios |
| 9 | Actividades | Flujo de acciones, decisiones y concurrencias | Explicar un proceso de negocio |
| 10 | Máquina de estados | Estados de una entidad y transiciones por eventos | Precisar cambios válidos del ciclo de vida |
| 11 | Secuencia | Mensajes entre participantes en el tiempo | Diseñar un flujo de API |
| 12 | Comunicación | Colaboradores y mensajes numerados | Destacar quién habla con quién |
| 13 | Tiempos | Estados o valores sobre un eje temporal | Estudiar plazos y restricciones de tiempo |
| 14 | Visión general de interacción | Flujo de control entre interacciones | Coordinar escenarios amplios |

## 2. Ejemplos cortos (genéricos)

- **Clases:** Cliente 1 — 0..* Registro; Recurso 1 — 0..* Registro.
- **Estados:** Pendiente → Confirmada → Cancelada o Atendida.
- **Secuencia:** Web → API: crear; API → Base: registrar (transacción); Base → API: id; API → Web: 201.
- **Actividades:** Consultar disponibilidad → [libre] Guardar / [ocupado] Informar conflicto.
- **Despliegue:** «device» equipo del usuario → «executionEnvironment» navegador → HTTPS → «node» servidor → «artifact» api-app.

## 3. Cuál diagrama usar según la pregunta

| Pregunta | Diagrama más útil |
|---|---|
| ¿Quién puede hacer qué? | Casos de uso |
| ¿Qué información y relaciones existen? | Clases (y modelo ER como complemento) |
| ¿Qué pasos y decisiones se ejecutan? | Actividades |
| ¿Cómo cambia una entidad? | Máquina de estados |
| ¿Cómo colaboran web, API y datos? | Secuencia y componentes |
| ¿En qué equipos y servicios corre? | Despliegue |

## 4. Prompt para modelar con IA (plantilla)

```
Usa [RF-xx] y [RN-xx] como fuente de verdad. Genera casos de uso, clases,
estados y secuencia. Entrega el código de diagramación (PlantUML o Mermaid)
y una explicación. Indica multiplicidades, eventos y caminos de error.
Señala contradicciones entre los modelos. Conserva los nombres del glosario
aprobado. Identifica qué simplificaciones hiciste.
```

## Checklist del capítulo

- [ ] Casos de uso con todos los actores.
- [ ] Clases coherentes con el modelo ER.
- [ ] Máquina de estados de la entidad principal.
- [ ] Secuencia del flujo más importante, con caminos de error.
- [ ] Despliegue que coincide con la arquitectura.

**En resumen:** un diagrama vale cuando reduce una ambigüedad.

Herramientas: PlantUML, Mermaid. Fuente: Object Management Group (2017), UML 2.5.1.
