# Plan: "Fotos de los invitados" con la nube propia de los novios

Estado: pendiente de implementación. Proveedores: Google Drive, Dropbox y OneDrive.

## La idea en una línea

Solo los novios conectan su nube (Google Drive, Dropbox o OneDrive). Los invitados nunca inician sesión: suben desde la invitación usando su token. El servidor revisa los límites y les da un "permiso de subida" de un solo uso. El navegador sube el archivo **directo al proveedor**, así los videos no pasan por Railway. Al terminar, el servidor confirma con el proveedor que el archivo llegó y que es lo que se dijo.

Que solo se autentiquen los novios simplifica mucho el alta en los tres proveedores: no hace falta aprobación para miles de usuarios.

## Cómo funciona la subida directa en cada proveedor

| | Google Drive | Dropbox | OneDrive |
|---|---|---|---|
| Permiso a pedir | `drive.file` | Tipo "App folder" con `files.content.write` y `files.content.read` | `Files.ReadWrite.AppFolder`, `offline_access`, `User.Read` |
| Dónde quedan los archivos | Una carpeta que crea la app | `/Aplicaciones/<app>/` | `/Aplicaciones/<app>/` |
| Permiso de subida para el navegador | Sesión de subida por partes ("resumable"); el servidor la abre y le pasa la URL al navegador | `get_temporary_upload_link` (válido 4 h, máximo 150 MB) | `createUploadSession`; la `uploadUrl` no necesita token |
| Tamaño de cada parte | Múltiplos de 256 KiB | Archivo entero en un solo envío | Múltiplos de 320 KiB, hasta 60 MiB |
| Espacio libre | `about.get` → `storageQuota` | `users/get_space_usage` | `/me/drive` → `quota` |
| Credencial de larga duración | Refresh token (pidiendo `access_type=offline`) | `token_access_type=offline` | Refresh token que se renueva con el uso |

Ninguno de los tres pide acceso a toda la nube: la app solo ve lo que ella misma crea.

**Decisión clave:** un tamaño máximo común de **150 MB por archivo**, que es el tope del enlace temporal de Dropbox. Con eso los tres proveedores se comportan igual y nunca hace falta pasar archivos por nuestro servidor.

## Qué significa "asignar capacidad"

Las nubes no permiten reservar espacio. La capacidad la controla **nuestra app**:

- un tope total (por ejemplo 20 GB), que no puede superar el espacio libre real de la nube;
- un tamaño máximo por archivo;
- opcionalmente, un máximo por invitado.

Cada subida **reserva** su tamaño antes de empezar, con una operación atómica en Mongo que solo suma si no se pasa del tope. Así, dos subidas al mismo tiempo no pueden superarlo. Al confirmar la subida se ajusta al tamaño real; si falla o vence, se libera.

---

## Fase 0: Preparación, sin código (1 a 2 días)

1. **Google Cloud:** crear el proyecto, activar la Drive API y crear la credencial OAuth "Aplicación web".
   - Redirect URIs: `https://<dominio>/api/storage/callback/google` y la de `localhost:4000`.
   - La pantalla de consentimiento debe quedar **publicada en producción**. En modo "Testing" los refresh tokens vencen a los 7 días y la conexión se cortaría sola.
   - Como `drive.file` no es un permiso sensible, no hace falta auditoría de seguridad. Sí se piden dominio verificado, página de inicio y política de privacidad.
2. **Dropbox:** crear la app en el App Console con acceso **App folder**, marcar los permisos de la tabla y cargar las redirect URIs. En modo desarrollo alcanza: solo se conecta la cuenta de los novios.
3. **Microsoft Entra (Azure):** registrar la app para "cuentas personales y de organizaciones" (`common`), con los permisos de la tabla y las redirect URIs.
   - **A verificar en esta fase:** que la carpeta de la app funcione con cuentas laborales o educativas. Si no, el plan B es `Files.ReadWrite`, escribiendo solo en una carpeta propia.
4. Escribir una **política de privacidad** pública: qué se guarda, dónde, quién lo ve y cómo pedir que se borre. La exige Google y es lo correcto con los invitados.
5. Definir las nuevas variables de entorno en `.env.example`:
   - `PUBLIC_BASE_URL`, para armar las redirect URIs;
   - `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`;
   - `DROPBOX_APP_KEY`, `DROPBOX_APP_SECRET`;
   - `MS_CLIENT_ID`, `MS_CLIENT_SECRET`;
   - `STORAGE_ENC_KEY`: 32 bytes en base64, para cifrar las credenciales.

## Fase 1: Base del servidor (2 a 3 días)

1. **Interruptor:** agregar `photoDrop` en `src/lib/features.ts`, con el mismo patrón que `entryPass`.
2. **Cifrado** (`server/crypto.ts`): AES-256-GCM con `node:crypto`. Los refresh tokens se guardan cifrados y nunca llegan al navegador.
3. **Modelos nuevos** en `server/models.ts`:
   - `StorageConnection`: evento, proveedor (`google | dropbox | onedrive`), email de la cuenta, refresh token cifrado, access token con vencimiento, id o ruta de la carpeta destino, estado (`connected | needs_reauth`), fecha de conexión.
   - `PhotoDropSettings`, dentro del evento o como colección propia:
     - activado sí/no y proveedor activo;
     - tope total, tamaño máximo por archivo y máximo por invitado;
     - tipos permitidos (fotos, videos);
     - fecha de apertura y de cierre;
     - si cada invitado puede borrar lo suyo;
     - bytes usados y reservados.
   - `PhotoUpload`: evento, invitación, proveedor, id remoto, nombre, tamaño declarado y real, tipo, estado (`pending | complete | failed | deleted`), vencimiento de la reserva, fechas.
4. **Interfaz única de proveedor** (`server/storage/types.ts`). Cada nube la implementa en su propio archivo (`google.ts`, `dropbox.ts`, `onedrive.ts`):

   ```ts
   type StorageProvider = {
     authUrl(state: string): string;
     exchangeCode(code: string): Promise<Tokens>;
     refresh(tokens: Tokens): Promise<Tokens>;
     ensureFolder(conn): Promise<FolderRef>;
     quota(conn): Promise<{ total: number; used: number }>;
     createUploadTarget(conn, file): Promise<UploadTarget>;
     verify(conn, remoteRef): Promise<RemoteFile>;
     remove(conn, remoteId): Promise<void>;
     revoke(conn): Promise<void>;
   };
   ```

   - `UploadTarget` es una unión discriminada (`chunked-put` para Google y OneDrive, `single-post` para Dropbox). El `switch` que la recorra lleva un chequeo `never` en el `default`, para que un tipo nuevo falle al compilar hasta que se maneje.
   - Se usa `fetch` nativo, **sin SDKs**: `googleapis` es muy pesado y los tres proveedores son APIs REST simples.
5. **Renovación de tokens:** una función `withFreshToken(conn)` que renueva la credencial antes de que venza. Si el proveedor rechaza el refresh token, marca la conexión como `needs_reauth`.

## Fase 2: Conexión OAuth y pantalla en gestión (2 a 3 días, empezando por Google)

1. **Rutas:**
   - `GET /api/admin/storage/:provider/connect` (con `requireAdmin`): genera un `state` firmado y aleatorio, lo guarda en una cookie `httpOnly` y redirige al proveedor.
   - `GET /api/storage/callback/:provider`: valida el `state` (protección CSRF), canjea el código, guarda la conexión, crea la carpeta "Florencia & Ignacio · Fotos de invitados" y vuelve a `/gestion?section=fotos`.
   - `GET /api/admin/storage`: estado, cuenta conectada, espacio libre real y uso actual.
   - `DELETE /api/admin/storage/:provider`: revoca la credencial y borra la conexión. **Nunca borra los archivos de la nube.**
2. **Gestión:** sumar `'fotos'` al tipo `Section` en `GestionPage.tsx`, con su botón en la barra y el mismo estilo canvas. Primer bloque, "Destino":
   - tres tarjetas (Drive, Dropbox, OneDrive) con "Conectar", o con la cuenta conectada y "Desconectar";
   - un solo proveedor **activo** a la vez. Simplifica la capacidad y la galería, y se puede cambiar cuando se quiera.

## Fase 3: Capacidad y reglas (1 a 2 días)

1. Bloque "Capacidad y reglas" en la sección Fotos:
   - un control para el tope total que muestra el espacio libre real de la nube y no deja pasarlo;
   - tamaño máximo por archivo (hasta 150 MB), máximo por invitado y tipos permitidos;
   - apertura y cierre (por defecto: abre el día de la boda y cierra 15 días después);
   - "permitir que cada invitado borre lo suyo".
2. `PUT /api/admin/photo-drop`, con validación en el servidor.
3. Barra de uso: usado, reservado y disponible.

## Fase 4: Subida del invitado de punta a punta con Google (3 a 4 días)

1. **Servidor:**
   - `GET /api/invitations/:token/photos`: si está abierto, cuánto queda y qué subió ese invitado.
   - `POST /api/invitations/:token/photos/start` con `{ name, size, mime }`:
     - revisa que la invitación esté activa, que esté dentro de la ventana y que el tipo y el tamaño estén permitidos;
     - aplica `consumeRateLimit` por token y por IP;
     - **reserva** el espacio de forma atómica, crea el `PhotoUpload` en `pending` con vencimiento a 6 h y pide al proveedor el permiso de subida;
     - devuelve `{ uploadId, target }`.
   - `POST /api/invitations/:token/photos/:uploadId/complete`:
     - el servidor llama a `verify` en el proveedor, sin confiar en lo que diga el cliente: confirma tamaño real, tipo y ubicación;
     - si algo no coincide o supera el tope, borra el archivo remoto y libera la reserva;
     - si está bien, lo marca `complete` y ajusta los bytes usados.
   - `DELETE /api/invitations/:token/photos/:uploadId`: solo si la regla lo permite y el archivo es de ese invitado.
2. **Nombre en la nube:** `Nombre Apellido – 2026-12-20 23-14 – original.jpg`, limpiando los caracteres raros. Opcional: una subcarpeta por invitado.
3. **Cliente** (`src/components/PhotoDrop.tsx` dentro de `InvitationView`):
   - sección "Compartí tus fotos", visible solo si está activa y abierta;
   - selector múltiple con `accept="image/*,video/*"`, que en el celular ofrece cámara o galería;
   - cola de hasta 3 subidas a la vez, con progreso por archivo;
   - subida por partes con reintentos: si se corta la conexión, retoma desde la última parte confirmada (Google y OneDrive lo permiten);
   - mensajes claros: "Se llenó el espacio", "Cerró la subida", "El archivo supera 150 MB";
   - lista "Lo que subiste", con opción de borrar.
4. **Fotos HEIC del iPhone:** se aceptan tal cual (Drive, Dropbox y OneDrive las previsualizan). Se pueden convertir más adelante si hace falta.

## Fase 5: Adaptador de Dropbox (1 a 2 días)

`server/storage/dropbox.ts`:

- OAuth con `token_access_type=offline` (los access tokens duran unas 4 h);
- `ensureFolder` crea la carpeta dentro de la carpeta de la app;
- `createUploadTarget` usa `files/get_temporary_upload_link` con la ruta final; el navegador envía el archivo en un solo POST;
- `verify` usa `files/get_metadata`;
- `quota` usa `users/get_space_usage`;
- `revoke` usa `auth/token/revoke`.

En el cliente se agrega el caso `single-post`, sin reanudación: si se corta, se reintenta el archivo entero.

## Fase 6: Adaptador de OneDrive (1 a 2 días)

`server/storage/onedrive.ts`:

- OAuth en `login.microsoftonline.com/common`;
- carpeta en `/me/drive/special/approot`;
- `createUploadTarget` usa `POST .../approot:/Fotos/<nombre>:/createUploadSession`, que devuelve una `uploadUrl` sin token, y se suben partes de 320 KiB × n;
- `verify` y `quota` usan Graph.

Probar con una cuenta personal y, si es posible, con una laboral (la duda de la Fase 0).

## Fase 7: Gestión de lo subido, avisos y Resumen (2 a 3 días)

1. Bloque "Recibidas" en la sección Fotos:
   - tabla paginada de 10, igual que las notificaciones, con invitado, archivo, tamaño, fecha y estado;
   - filtro por invitado;
   - "Abrir en tu nube" y "Quitar", que borra el archivo remoto con `remove`.
2. **Miniaturas, opcional:** pasarlas por el servidor con `thumbnailLink` (Drive), `files/get_thumbnail_v2` (Dropbox) y `/thumbnails` (Graph), con caché corta. Como no son públicas, hay que pasarlas por nuestro servidor.
3. **Avisos** en `src/lib/notices.ts`, siguiendo el `switch` exhaustivo:
   - `photo`: "X subió N fotos";
   - `storage_reauth`: "Volvé a conectar tu nube";
   - `storage_cap`: "Usaste el 90 % del espacio".
4. **Resumen:** contadores "Fotos recibidas" y "Espacio usado", con su ícono de información y modal como los demás.
5. **Exportar a CSV** el listado de lo recibido, igual que Invitados.

## Fase 8: Robustez, pruebas y despliegue (2 a 3 días)

1. **Limpieza periódica** con `setInterval` en `server/index.ts`:
   - reservas `pending` vencidas: se liberan y, si existe, se borra el archivo remoto a medio subir;
   - cada día, recálculo de los bytes usados contra la base, por si quedó alguna diferencia.
2. **Seguridad:**
   - credenciales cifradas y nunca en las respuestas;
   - permisos de subida de un solo uso, ligados a un `uploadId` con vencimiento;
   - `state` OAuth firmado;
   - límites por token e IP;
   - después de cada subida, revisar el tipo leyendo los primeros bytes del archivo remoto (una lectura parcial) y no solo el tipo declarado; si no es foto ni video, se borra;
   - aviso de privacidad visible antes de que el invitado suba.
3. **Pruebas:**
   - un proveedor falso en memoria que implementa `StorageProvider`, para usar en `server/api.test.ts` con supertest: reservas concurrentes que no superan el tope, ventana cerrada, invitación revocada, verificación que falla, vencimiento y liberación de reservas, borrado solo del dueño;
   - pruebas unitarias del cifrado y de la renovación de tokens;
   - prueba manual con las tres cuentas reales, en iPhone (Safari) y Android, con red lenta y cortes a mitad de subida.
4. **Documentación:** sección en el README (cómo registrar cada app y qué variables cargar) y `.env.example` actualizado.
5. **Despliegue:** cargar las variables en Railway, sumar las redirect URIs de producción en los tres paneles y activar `photoDrop`.

---

## Tiempo estimado

Entre **17 y 25 días** de trabajo en total, contando las fases 0 a 8. Conviene ese orden: Google primero de punta a punta, porque valida toda la arquitectura, y después Dropbox y OneDrive, que son solo adaptadores nuevos.

## Decisiones tomadas por defecto (se pueden cambiar)

- Un solo proveedor activo a la vez, aunque se puedan conectar los tres.
- 150 MB por archivo como máximo común.
- Sin compresión: se guardan los originales.
- Al desconectar una nube, los archivos quedan en ella; la app solo olvida la conexión.
- Sin dependencias nuevas: solo `fetch` y `node:crypto`.
