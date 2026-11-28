## Invitado o cuenta

| | Invitado | Con cuenta |
| --- | :---: | :---: |
| Practicar todo | ✅ | ✅ |
| El progreso sobrevive al cerrar la app | ❌ | ✅ |
| Sincronización entre dispositivos | ❌ | ✅ |
| Ajustes guardados | ❌ | ✅ |
| Añadir lo practicado como invitado al entrar | — | ✅ |

Las cuentas son de [Better Auth](https://www.better-auth.com) (usuario y contraseña, con su plugin `username`),
montado en `/api/auth/*` ([`src/server/auth.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/server/auth.ts))
sobre su adaptador oficial de MongoDB. En el navegador se usa su cliente
([`auth-client.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/account/auth-client.ts)), que
traduce sus códigos de error a mensajes en español.

## Rutas

| Método | Ruta | Cuerpo | Respuesta |
| --- | --- | --- | --- |
| `POST` | `/api/auth/sign-up/email` | usuario y contraseña (el correo lo deriva el servidor) | crea la cuenta e inicia sesión (Better Auth) |
| `POST` | `/api/auth/sign-in/username` | usuario y contraseña | inicia sesión: cookie HttpOnly (Better Auth) |
| `POST` | `/api/auth/sign-out` | — | cierra la sesión (Better Auth) |
| `POST` | `/api/auth/delete-user` | la contraseña | borra la cuenta y su progreso (Better Auth) |
| `GET` | `/api/account` | — | la cuenta de la sesión, su progreso y sus ajustes |
| `POST` | `/api/progress` | cambios del progreso | combina y guarda |
| `DELETE` | `/api/progress` | — | borra el progreso |
| `PUT` | `/api/settings` | ajustes | guarda los ajustes |

Las demás rutas de Better Auth que la app no usa (entrar por correo, cambiar el perfil o el correo, recuperar la
contraseña…) están desactivadas. Al registrarse o entrar, lo practicado como invitado (y, al registrarse, los ajustes)
se sube después como cualquier otro cambio.

> [!IMPORTANT]
> Todas las peticiones que cambian algo deben ser JSON: un formulario de otra web no puede enviar JSON con la cookie,
> así que es la defensa contra CSRF; Better Auth comprueba además el origen de las suyas.

## Contraseñas y sesiones

```mermaid
sequenceDiagram
    participant N as Navegador
    participant B as Better Auth (/api/auth)
    participant M as MongoDB
    N->>B: POST /api/auth/sign-in/username (JSON)
    B->>M: ¿bloqueada? (user.lockedUntil)
    B->>M: user por nombre normalizado, y su account (hash)
    B->>B: scrypt y comparación en tiempo constante
    alt incorrecta
        B->>M: failedLogins + 1 (a los 10: bloqueo de 15 min)
        B-->>N: 401 INVALID_USERNAME_OR_PASSWORD
    else correcta
        B->>M: session.insert(token, caduca en 180 días)
        B-->>N: Set-Cookie: sinophile.session_token (firmada, HttpOnly)
    end
```

- **Contraseñas** con el **scrypt** de Better Auth y sal aleatoria, en la colección `account`. Los hashes de antes
  de Better Auth (`scrypt$N$r$p$sal$hash`) se siguen comprobando
  ([`passwords.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/server/passwords.ts)).
- **Sesiones** de Better Auth: la cookie lleva el token firmado con `BETTER_AUTH_SECRET`; caducan a los **180 días**
  (se renuevan a diario, índice TTL).
- **Bloqueo**: tras **10** contraseñas incorrectas seguidas la cuenta se bloquea **15 minutos** (un *hook* de Better
  Auth, [`lockout.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/server/lockout.ts)); además,
  Better Auth limita los intentos por IP (colección `rateLimit`).
- **Cuentas de antes de Better Auth** (colecciones `users` y `sessions`): cada una se pasa sola la primera vez que
  entra o que alguien intenta registrar su nombre, con el mismo id (el progreso sigue enlazado), la misma contraseña y
  sus ajustes; o todas a la vez con `npm run migrate:auth`
  ([`legacy.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/server/legacy.ts)). Sus sesiones
  abiertas no se pueden pasar (solo se guardaba su SHA-256): hay que volver a entrar una vez.

## Colecciones

Todas tipadas en [`db.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/server/db.ts): cada una es
un `Collection<…>` del driver oficial con el tipo de su documento, así que TypeScript comprueba los filtros, las
actualizaciones y lo que se lee.

| Colección | Un documento por | Contenido |
| --- | --- | --- |
| `user` | cuenta | (Better Auth) usuario normalizado (único), correo derivado, ajustes, fallos seguidos y bloqueo |
| `account` | cuenta | (Better Auth) el hash de la contraseña |
| `session` | sesión | (Better Auth) token, cuenta, IP, navegador y caducidad |
| `rateLimit` | IP y ruta | (Better Auth) intentos recientes |
| `progress` | cuenta | respuestas, aciertos y tiempo por día, y respuestas y aciertos de cada palabra × destreza |

## Sincronización del progreso

- El navegador envía los cambios **en segundo plano** y agrupados: una ráfaga de respuestas se convierte en una sola
  petición (2 s después de la última), con reintentos si falla
  ([`saver.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/account/saver.ts)).
- Solo viaja **lo que ha cambiado** (`diffProgress`).
- El servidor **combina** con lo guardado ([`mergeProgress`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/progress/model.ts)): máximo por día para
  respuestas, aciertos y tiempo, y la cuenta más reciente de cada palabra × destreza. Lo hecho en otro dispositivo nunca
  se pierde.
- Del progreso de las versiones anteriores a la práctica al azar (con XP, logros, récords, exámenes y cajas de
  Leitner) se conservan las respuestas y los aciertos; lo demás se descarta la próxima vez que se guarda.
- Los **ajustes** viajan igual (`PUT /api/settings`), validados con zod; entre ellos, lo elegido en la pantalla de
  práctica.
- **Ajustes → Copia de seguridad** exporta e importa `progress.json`.

## Configuración

| Variable | |
| --- | --- |
| `MONGODB_URI` | cadena de conexión de Atlas (**secreta**: solo en `.env.local` y en Vercel) |
| `MONGODB_DB` | nombre de la base de datos (por defecto `sinophile`; en local, `sinophile_dev`) |
| `BETTER_AUTH_SECRET` | firma las cookies de sesión (**secreta**; obligatoria en producción) |

En Atlas, *Network Access* debe permitir conexiones desde Vercel (IP dinámica: `0.0.0.0/0`).
