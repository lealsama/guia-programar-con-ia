# Capítulo 08 · Seguridad web (diapositivas 109–119)

> La seguridad se diseña, se prueba y se automatiza en todo el ciclo, con autorización y ética.

## 1. SSDF (NIST SP 800-218): seguridad en todo el ciclo

| Práctica | Qué hace |
|---|---|
| PO · Preparar la organización | Roles, políticas, herramientas y capacitación antes de programar |
| PS · Proteger el software | Código, ramas y versiones protegidos de cambios no autorizados |
| PW · Producir software seguro | Diseño con amenazas, código revisado, pruebas y dependencias verificadas |
| RV · Responder a vulnerabilidades | Recibir reportes, corregir por severidad y analizar causa raíz |

## 2. OWASP Top 10:2025 (qué verificar)

| Riesgo | Qué verificar |
|---|---|
| A01 Pérdida de control de acceso | Un rol no puede hacer acciones ni ver funciones de otro rol |
| A02 Configuración incorrecta | Sin modo depuración, cabeceras seguras, servicios no expuestos |
| A03 Cadena de suministro | Dependencias revisadas, fijadas y sin vulnerabilidades |
| A04 Fallas criptográficas | HTTPS en todo; contraseñas con hash seguro |
| A05 Inyección | Consultas parametrizadas en búsquedas y formularios |
| A06 Diseño inseguro | Reglas de negocio aplicadas en el servidor, no solo en pantalla |
| A07 Fallas de autenticación | Bloqueo tras intentos fallidos; sesiones que expiran |
| A08 Integridad del software o datos | Desplegar solo desde rama protegida con CI verificado |
| A09 Registro y monitoreo | Auditoría de acciones sensibles e ingresos fallidos |
| A10 Condiciones excepcionales | Errores controlados sin trazas ni datos internos |

## 3. Tipos de pruebas de seguridad

| Tipo | Qué analiza | Cuándo | Herramienta |
|---|---|---|---|
| SAST (estático) | Código sin ejecutar | Cada pull request | CodeQL |
| SCA (dependencias) | Librerías vulnerables | Continuo | Dependabot, npm audit |
| DAST (dinámico) | App en ejecución desde fuera | Entorno de pruebas | ZAP |
| Manual | Lógica del negocio y permisos | Antes de cada entrega | Burp Suite Community, navegador |
| Configuración | TLS, cabeceras, DNS | Tras cada despliegue | SSL Labs, securityheaders.com |
| Revisión de código | Validaciones, secretos, errores | Cada pull request | Revisión entre colegas |

## 4. Metodología OWASP WSTG v4.2

Categorías: INFO (información) · CONF (configuración) · IDNT (identidades) · ATHN (autenticación) · ATHZ (autorización) · SESS (sesiones) · INPV (validación de entradas) · ERRH (errores) · CRYP (criptografía) · BUSL (lógica de negocio) · CLNT (cliente) · APIT (API).

Formato de cita: `WSTG-v42-ATHZ-02` = segunda prueba de autorización de la versión 4.2.

## 5. Casos de prueba de seguridad (plantilla)

| ID | Prueba | Resultado esperado | Referencia |
|---|---|---|---|
| SEG-01 | Un rol sin permiso llama directo a la API | 403 y los datos no cambian | WSTG-v42-ATHZ-02 |
| SEG-02 | Cambiar el id en la URL | Solo ve lo que su rol permite | WSTG-v42-ATHZ-04 |
| SEG-03 | Escribir `' OR '1'='1` en la búsqueda | Sin error 500 ni datos extra | WSTG-v42-INPV-05 |
| SEG-04 | Guardar `<script>` en un campo de texto | Se muestra como texto | WSTG-v42-INPV-02 |
| SEG-05 | Revisar la cookie de sesión | Secure, HttpOnly y SameSite | WSTG-v42-SESS-02 |
| SEG-06 | 10 intentos de ingreso fallidos | Bloqueo o límite de intentos | WSTG-v42-ATHN-03 |
| SEG-07 | Forzar un error en la API | Mensaje genérico sin trazas | WSTG-v42-ERRH-01 |
| SEG-08 | Revisar cabecera HSTS | Presente con max-age adecuado | WSTG-v42-CONF-07 |

Ejecutar solo en el entorno de pruebas propio.

## 6. Seguridad automatizada en GitHub (flujo)

Pull request (rama pequeña) → Pruebas y SCA (CI, npm audit, Dependabot) → SAST (CodeQL) → Revisión humana → DAST (ZAP sobre la vista previa) → Despliegue y monitoreo.

**Regla:** la rama `main` está protegida. Ningún hallazgo crítico o alto llega a producción sin corrección o excepción documentada.

## 7. Controles en Cloudflare y la base de datos

| Control | Qué hace |
|---|---|
| WAF | Bloquea ataques comunes antes del servidor |
| Limitación de tasa | Pocas solicitudes/minuto en el login contra fuerza bruta |
| HTTPS siempre | Certificado automático, redirección y HSTS |
| RLS en Supabase | Políticas por fila: cada rol ve solo lo suyo |
| Mínimo privilegio en MariaDB | El usuario de la app no puede borrar tablas ni dar permisos |
| Secretos fuera del código | En variables de entorno; nunca en el repo ni en prompts |

## 8. Ética y autorización

- **Autorización escrita:** solo sistemas propios o con permiso que fije alcance y fechas.
- **Entorno de pruebas:** nunca contra producción ni sitios de terceros.
- **Datos sintéticos:** sin datos reales en pruebas, capturas ni prompts.
- **Reporte responsable:** los hallazgos van al responsable, no se publican.

## 9. Informe de un hallazgo (plantilla)

| Campo | Ejemplo |
|---|---|
| ID y categoría | SEG-01 · A01 Pérdida de control de acceso |
| Descripción | Un rol sin permiso puede modificar registros llamando a la API |
| Severidad | Alta: altera datos sin autorización |
| Evidencia | `PATCH /api/[recurso]/17` con token sin permiso → 200 |
| Corrección | Validar el rol en el servidor antes de modificar |
| Verificación | Prueba automática: recibe 403 y el dato no cambia |

## 10. Prompt de auditoría de seguridad (plantilla)

```
Rol: QA de seguridad. Objetivo: verificar el flujo de [funcionalidad] contra
OWASP Top 10:2025 en el entorno de pruebas autorizado. Usa solo datos
sintéticos. Revisa control de acceso por rol, consultas parametrizadas, escape
de salida, cookies de sesión, cabeceras y manejo de errores. Ejecuta npm audit
y las pruebas existentes. Antes de corregir, entrega los hallazgos con
severidad, evidencia y propuesta, y espera aprobación. No declares corregido
lo que no volviste a probar.
```

## Checklist del capítulo

- [ ] Revisión contra los 10 riesgos OWASP.
- [ ] Casos SEG-xx con referencia WSTG.
- [ ] CodeQL, Dependabot y ZAP activos.
- [ ] Rama main protegida.
- [ ] WAF, rate limiting, HTTPS/HSTS.
- [ ] RLS o mínimo privilegio en la base.
- [ ] Secretos solo en variables de entorno.

**En resumen:** cada hallazgo necesita evidencia, corrección y una prueba que lo confirme.

Fuentes: NIST SP 800-218 (2022), SSDF v1.1; OWASP (2025), Top 10:2025; OWASP (2020), WSTG v4.2; SWEBOK v4.0 (2024), caps. 13 y 14; GitHub, Cloudflare y Supabase Docs.
