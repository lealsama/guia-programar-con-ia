# Capítulo 04 · Bases de datos (diapositivas 51–66)

> Una buena base de datos nace de reglas del negocio claras y se construye por niveles.

## 1. Tres niveles de modelado

| Aspecto | Conceptual | Lógico | Físico |
|---|---|---|---|
| Describe | Entidades, relaciones y reglas | Tablas, atributos, claves, normalización | Tipos, índices, restricciones, SQL |
| Abstracción | Alta | Media | Baja (depende del motor) |
| Lo usan | Usuarios y analistas | Diseñadores de datos | Desarrolladores y DBA |
| Resultado | DER | Esquema de tablas | Base creada en el motor |

Se avanza: idea del negocio → estructura → base creada.

## 2. Símbolos del DER (notación de Chen)

| Símbolo | Significado |
|---|---|
| Entidad | Objeto del negocio |
| Relación | Asociación entre entidades |
| Atributo | Propiedad de una entidad |
| Clave primaria | Identifica cada registro |
| Atributo multivaluado | Varios valores por entidad (ej. teléfonos) |
| Atributo derivado | Se calcula de otro (ej. edad) |
| Entidad débil | Depende de otra entidad |
| Relación identificadora | Une la débil con su dueña |

## 3. Cómo se lee un DER

- Entidad → **tabla**.
- Atributo → **columna**.
- Clave primaria → identifica cada fila.
- Relación → **clave foránea** o **tabla intermedia**, según la cardinalidad.

## 4. Cardinalidad

| Tipo | Ejemplo | Cómo se implementa |
|---|---|---|
| 1:1 | Un libro tiene un solo código | FK con UNIQUE en cualquiera de las tablas |
| 1:N | Un socio hace muchos préstamos | FK en la tabla del lado "muchos" |
| N:M | Un libro tiene varios autores y viceversa | Tabla intermedia con ambas FK como PK compuesta |

## 5. Participación (opcional u obligatoria)

| Notación | Significado |
|---|---|
| 0..1 | Cero o una |
| 1..1 | Exactamente una |
| 0..N | Cero o muchas |
| 1..N | Una o muchas |

Ejemplo: un socio puede no tener préstamos (0..N); cada préstamo pertenece a un socio (1..1).

## 6. Normalización

**Por qué:** evitar anomalías.

| Anomalía | Ejemplo |
|---|---|
| Inserción | No puedo registrar un libro hasta que alguien lo preste |
| Actualización | Un nombre repetido queda distinto si se corrige en una sola fila |
| Eliminación | Al borrar el último préstamo se pierde el libro |

**Objetivo:** reducir redundancia y mantener integridad, sin perder información.

| Forma | Regla | Cómo se corrige |
|---|---|---|
| 1FN | Valores atómicos: una celda, un valor | Separar listas en tablas propias |
| 2FN | Con clave compuesta, nada depende de solo una parte | Mover atributos a la tabla de su clave |
| 3FN | Sin dependencias transitivas (no clave → no clave) | Crear tabla para el atributo intermedio |
| FNBC | Todo determinante es clave candidata | Revisar dependencias con claves compuestas superpuestas |
| 4FN | No combinar dos listas independientes | Una tabla por cada lista (ej. LIBRO_AUTOR, LIBRO_TEMA) |
| 5FN | Dependencias de unión | Dividir solo si se reconstruye sin pérdida y la regla lo garantiza |

## 7. Modelo físico (SQL)

### MariaDB / MySQL

```sql
CREATE TABLE socio (
  id_socio  INT AUTO_INCREMENT PRIMARY KEY,
  nombre    VARCHAR(100) NOT NULL,
  correo    VARCHAR(100) UNIQUE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

CREATE TABLE prestamo (
  id_prestamo      INT AUTO_INCREMENT PRIMARY KEY,
  id_socio         INT NOT NULL,
  fecha_prestamo   DATE NOT NULL,
  fecha_devolucion DATE,
  CONSTRAINT fk_prestamo_socio FOREIGN KEY (id_socio)
    REFERENCES socio(id_socio) ON DELETE RESTRICT ON UPDATE CASCADE,
  CONSTRAINT ck_fechas CHECK (fecha_devolucion IS NULL OR fecha_devolucion >= fecha_prestamo)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

- **InnoDB:** aplica claves foráneas y transacciones.
- **utf8mb4:** guarda tildes, ñ y emojis.
- **CHECK:** valida reglas del negocio en la base.
- En **PostgreSQL (Supabase)** se usa `GENERATED ALWAYS AS IDENTITY` y no existe `ENGINE`.

## 8. Errores comunes

| Error | Ejemplo |
|---|---|
| Confundir 1:N con N:M | Creer que un libro tiene un solo autor |
| Omitir la tabla intermedia | Relacionar N:M directamente |
| Ignorar la participación | Obligar a que todo socio tenga préstamos |
| Listas en una celda | "Libro A, Libro B" en un campo rompe la 1FN |
| Modelos que no coinciden | El DER, el lógico y el SQL deben contar la misma historia |

## Checklist del capítulo

- [ ] DER conceptual con cardinalidades y participación.
- [ ] Modelo lógico con PK, FK y tablas intermedias.
- [ ] Normalizado al menos a 3FN.
- [ ] SQL físico con NOT NULL, UNIQUE, CHECK y FK.
- [ ] Los tres modelos coinciden.

**En resumen:** la cardinalidad traduce reglas del negocio en diseño de tablas.

Fuentes: Elmasri y Navathe (2016), caps. 3, 9 y 14; Chen (1976); Codd (1970); Fagin (1977, 1979); MariaDB Foundation (s. f.).
