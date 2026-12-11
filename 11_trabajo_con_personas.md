# Capítulo 11 · Trabajo con personas (diapositivas 143–148)

> El software se construye en equipo: acuerdos previos, coordinación diaria y revisión mutua.

## 1. Responsabilidades en un equipo real

| Rol | Qué aporta | Qué acuerda con los demás |
|---|---|---|
| Producto y UX | Prioridades y necesidades de los usuarios | Flujo, alcance y criterios de aceptación |
| Frontend | Construye la interfaz y consume la API | Datos, estados de carga y mensajes de error |
| Backend | Reglas, permisos y persistencia | Contrato de API y cambios de datos |
| QA (aseguramiento de calidad) | Anticipa riesgos y verifica el flujo completo | Casos de prueba y evidencia reproducible |
| Liderazgo técnico y operación | Facilita decisiones, integración y despliegue | Estándares, entornos y responsables de soporte |

Los roles pueden combinarse. La calidad es responsabilidad de todos.

## 2. Acuerdos antes de dividir el trabajo

1. **Una misma necesidad:** redactar la historia de usuario y sus criterios. Frontend, backend y QA aclaran dudas juntos.
2. **Contrato de API:** rutas, campos, permisos y respuestas. OpenAPI lo documenta; un mock simula las respuestas.
3. **Entorno compartido:** instalación, versiones y datos de prueba documentados. Credenciales fuera del repositorio.
4. **Definición de terminado (DoD):** revisión, pruebas aprobadas, integración y documentación actualizada.

## 3. Coordinación diaria

| Práctica | Cómo |
|---|---|
| Trabajo visible | Tablero compartido: cada tarea con responsable, criterio y dependencias |
| Avance y bloqueos | Reunión breve para revisar el objetivo; pedir ayuda al bloquearse |
| Colaboración directa | Resolver dependencias con quien corresponda; trabajar en pareja si algo impide integrar |
| Revisión y mejora | Demostrar el flujo a usuarios; acordar una mejora para la siguiente entrega |

## 4. Integración y revisión del código

- **Cambios pequeños:** ramas breves por tarea, commits claros, sincronizar seguido.
- **Revisión entre colegas:** pull request con motivo, cambios y pruebas; otra persona revisa.
- **Pruebas automáticas:** la CI compila y verifica; se corrige antes de integrar.
- **Flujo real temprano:** conectar interfaz, API y datos pronto; QA verifica el recorrido.

## 5. Ejemplo: una funcionalidad hecha en equipo

| Momento | Trabajo coordinado | Evidencia para avanzar |
|---|---|---|
| Acuerdo inicial | Producto, frontend, backend y QA revisan el caso | Criterios: confirmar o informar conflicto |
| Desarrollo en paralelo | Frontend usa un mock; backend implementa el contrato; QA prepara casos | Datos de prueba compartidos |
| Primera integración | Conectan formulario, API y base | El registro aparece desde otro equipo |
| Prueba del conflicto | Dos usuarios intentan lo mismo a la vez | Solo uno se confirma; el otro recibe conflicto |
| Entrega conjunta | Revisan código y demuestran el recorrido | Pruebas aprobadas y DoD cumplida |

Meta: una funcionalidad que sirve de principio a fin. Cada integrante debe poder explicar cómo se integra su aporte.

## Checklist del capítulo

- [ ] Roles asignados.
- [ ] Historia y criterios acordados por todos.
- [ ] Contrato API en OpenAPI y mock disponible.
- [ ] Definición de terminado escrita.
- [ ] Tablero compartido.
- [ ] Pull requests con revisión y CI.

**En resumen:** la calidad es responsabilidad de todo el equipo.

Fuentes: Sommerville (2016), cap. 3; Cohn (2004), User Stories Applied; SWEBOK v4.0 (2024), cap. 8.
