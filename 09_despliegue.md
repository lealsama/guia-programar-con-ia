# Capítulo 09 · Despliegue (diapositivas 120–133)

> Publicar es repetible y seguro cuando el código, la base, el dominio y los secretos tienen un lugar definido.

## 1. Tres rutas para publicar

| Ruta | Componentes | Conviene cuando |
|---|---|---|
| A · Nube administrada | GitHub + Cloudflare Workers + Supabase (PostgreSQL) + dominio (ej. GoDaddy) | Equipo pequeño; se quiere HTTPS, respaldos y autenticación sin administrar servidores |
| B · Servidor propio | GitHub + VPS o hosting con cPanel + MariaDB, con Cloudflare delante | Se requiere MariaDB/MySQL, control del servidor o ya existe el hosting |
| C · Mixta | Cloudflare Workers + Hyperdrive + MariaDB en servidor | Frontend en el borde y base MariaDB existente |

Cloudflare recomienda Workers para proyectos nuevos; Pages sigue funcionando para los existentes.

## 2. Arquitectura de la ruta A

Usuario (navegador/teléfono) → **Cloudflare** (DNS, HTTPS, WAF, CDN) → **Worker** (frontend y API ligera) → **Supabase** (PostgreSQL, Auth, RLS).
**GitHub** (código y CI) despliega en cada push. **GoDaddy** registra el dominio y apunta los nameservers a Cloudflare.

La clave secreta de Supabase solo vive en el servidor; el navegador usa la clave publicable con RLS activo.

## 3. Ruta A paso a paso

### Paso 1 · Repositorio en GitHub
- New → nombre del proyecto, visibilidad **privada**.
- README y `.gitignore` de Node. El `.env` nunca se sube.
- Settings → Branches: proteger `main` (exigir pull request y CI aprobado).
- Activar Dependabot y code scanning (CodeQL).

### Paso 2 · Subir el código
```bash
git init
git add .
git commit -m "feat: base del proyecto"
git branch -M main
git remote add origin https://github.com/USUARIO/PROYECTO.git
git push -u origin main
```
`.gitignore` mínimo:
```
node_modules/
.env
```
- Un commit, un propósito; mensajes claros.
- Ramas cortas: `feat/nombre`, `fix/bug-xx`; se integran por pull request.
- `.env.example` sí se sube (nombres de variables, sin valores).
- Si una clave se sube por error: **revocarla y generar otra**; borrar el commit no basta.

### Paso 3 · Proyecto en Supabase
- Dashboard → New project: nombre, contraseña fuerte, región cercana.
- Supabase crea PostgreSQL, Auth, API y almacenamiento.
- Guardar la contraseña en un gestor de contraseñas.

### Paso 4 · Tablas, RLS y claves
```sql
create table registro (
  id bigint generated always as identity primary key,
  recurso_id bigint not null references recurso(id),
  inicio timestamptz not null,
  fin timestamptz not null check (fin > inicio)
);
alter table registro enable row level security;
create policy "usuarios autenticados leen" on registro
  for select to authenticated using (true);
```

| Clave | Dónde se usa |
|---|---|
| Publicable (`sb_publishable_…`) | Navegador; protegida por RLS |
| Secreta (`sb_secret_…`) | Solo servidor; omite RLS; **nunca** en el frontend |

### Paso 5 · Conectar GitHub con Cloudflare
- Workers & Pages → Create → importar repositorio de GitHub.
- Autorizar la app de Cloudflare solo para ese repositorio.
- Elegir el repositorio y la rama `main`.

### Paso 6 · Compilación y variables
- Build: `npm run build`. Deploy: `npx wrangler deploy`.
- Variables: `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`; la secreta como secreto cifrado.
- Cada push a `main` publica; otras ramas crean vistas previas.
- Probar el flujo en la URL `*.workers.dev`.

### Paso 7 · Dominio en Cloudflare
- Cloudflare → Add a domain (plan Free); revisar DNS importados.
- Copiar los dos nameservers.
- En el registrador (ej. GoDaddy): Dominio → DNS → Nameservers → usar mis propios nameservers.
- La propagación tarda hasta 24–48 h.

### Paso 8 · Dominio propio y HTTPS
- Worker → Settings → Domains & Routes → Add → Custom domain.
- Cloudflare emite el certificado TLS solo.
- SSL/TLS: Always Use HTTPS; HSTS solo después de verificar.
- Probar con SSL Labs y securityheaders.com.

## 4. Ruta B · Servidor propio con MariaDB

### Crear la base con mínimo privilegio
```sql
CREATE DATABASE proyecto CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'app_proyecto'@'10.0.0.%' IDENTIFIED BY 'CONTRASEÑA_SEGURA';
GRANT SELECT, INSERT, UPDATE, DELETE ON proyecto.* TO 'app_proyecto'@'10.0.0.%';
```
Respaldo y restauración de prueba:
```bash
mariadb-dump --single-transaction proyecto > respaldo.sql
mariadb proyecto_prueba < respaldo.sql
```
- Instalar `mariadb-server` y ejecutar `mariadb-secure-installation`.
- El puerto 3306 **no** se abre a internet.
- El esquema se versiona en el repositorio (migraciones).
- Respaldos fuera del servidor y con restauración ensayada.

### Conectar el backend (Node.js)
```bash
# .env (no se sube; se documenta en .env.example)
DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=proyecto
DB_USER=app_proyecto
DB_PASSWORD=CONTRASEÑA_SEGURA
```
```js
import mysql from 'mysql2/promise';
const pool = mysql.createPool({
  host: process.env.DB_HOST, user: process.env.DB_USER,
  password: process.env.DB_PASSWORD, database: process.env.DB_NAME
});
// consulta parametrizada: evita inyección SQL
const [rows] = await pool.execute('SELECT * FROM recurso WHERE id = ?', [id]);
```
- **cPanel:** Bases de datos MySQL → crear base, usuario y asignar privilegios (muchas veces el motor es MariaDB).
- **DNS en Cloudflare:** registro A hacia la IP del servidor, con proxy activo (nube naranja).
- **Cifrado:** SSL/TLS en modo **Full (strict)** con certificado válido en el servidor.

## 5. Lista de verificación después de publicar

- [ ] HTTPS y cabeceras: certificado válido, redirección y cabeceras de seguridad.
- [ ] Secretos: ninguna clave en el repo, el frontend ni los registros.
- [ ] Datos: RLS o mínimo privilegio activos; migraciones aplicadas.
- [ ] Respaldos: copia automática y una restauración de prueba exitosa.
- [ ] Monitoreo: alertas de errores y disponibilidad.
- [ ] Reversión: procedimiento probado para volver a la versión anterior.

**En resumen:** cada publicación debe poder verificarse y revertirse.

Fuentes: Cloudflare Docs (Workers, Builds, Hyperdrive, DNS, SSL/TLS); Supabase Docs (API keys, RLS); GitHub Docs; GoDaddy (s. f.); MariaDB Documentation; AWS (2024), Well-Architected; SWEBOK v4.0 (2024), cap. 6.
