## Invitado o cuenta

| | Invitado | Con cuenta |
| --- | :---: | :---: |
| Practicar todo | ✅ | ✅ |
| El progreso sobrevive al cerrar la app | ❌ | ✅ |
| Sincronización entre dispositivos | ❌ | ✅ |
| Ajustes guardados | ❌ | ✅ |
| Añadir lo practicado como invitado al entrar | — | ✅ |

## Rutas

| Método | Ruta | Cuerpo | Respuesta |
| --- | --- | --- | --- |
| `GET` | `/api/account` | — | la cuenta de la sesión, su progreso y sus ajustes |
| `DELETE` | `/api/account` | — | borra la cuenta y su progreso |
| `POST` | `/api/auth/register` | usuario y contraseña (y el progreso del invitado) | crea la cuenta e inicia sesión |
| `POST` | `/api/auth/login` | usuario y contraseña | inicia sesión (cookie HttpOnly) |
| `POST` | `/api/auth/logout` | — | cierra la sesión |
| `POST` | `/api/progress` | cambios del progreso | combina y guarda |
| `DELETE` | `/api/progress` | — | borra el progreso |
| `PUT` | `/api/settings` | ajustes | guarda los ajustes |

> [!IMPORTANT]
> Todas las peticiones que cambian algo deben ser JSON: un formulario de otra web no puede enviar JSON con la cookie,
> así que es la defensa contra CSRF.

## Contraseñas y sesiones

```mermaid
sequenceDiagram
    participant N as Navegador
    participant A as API
    participant M as MongoDB
    N->>A: POST /api/auth/login (JSON)
    A->>M: users.findOne(usuario normalizado)
    A->>A: scrypt (N = 16384, r = 8, p = 1) y comparación en tiempo constante
    alt 10 fallos seguidos
        A-->>N: cuenta bloqueada 15 min
    else correcta
        A->>M: sessions.insert(SHA-256 del token, caduca en 180 días)
        A-->>N: Set-Cookie: token (HttpOnly)
    end
```

- **Contraseñas** con **scrypt** (`node:crypto`, de memoria intensiva) y sal aleatoria; se guarda
  `scrypt$N$r$p$sal$hash`. Si el usuario no existe se compara igualmente con un hash ficticio, para no revelar
  qué usuarios existen por el tiempo de respuesta.
- **Sesiones**: el navegador guarda el token en una cookie HttpOnly y la base de datos solo su **SHA-256**: una fuga
  de la base de datos no da tokens utilizables. Caducan a los **180 días** (índice TTL).
- **Bloqueo**: tras **10** contraseñas incorrectas seguidas, la cuenta se bloquea **15 minutos**.

## Colecciones

| Colección | Un documento por | Contenido |
| --- | --- | --- |
| `users` | cuenta | usuario normalizado (único), hash de la contraseña, ajustes, fallos seguidos y bloqueo |
| `sessions` | sesión | SHA-256 del token, cuenta, creación y caducidad |
| `progress` | cuenta | XP por día, estados de repetición espaciada, lecciones, exámenes y logros |

## Sincronización del progreso

- El navegador envía los cambios **en segundo plano** y agrupados: una ráfaga de respuestas se convierte en una sola
  petición (2 s después de la última), con reintentos si falla
  ([`saver.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/account/saver.ts)).
- Solo viaja **lo que ha cambiado** (`diffProgress`).
- El servidor **combina** con lo guardado ([`mergeProgress`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/progress/model.ts)): máximo por día para
  XP, respuestas y tiempo, y el estado más reciente de cada palabra × destreza. Lo hecho en otro dispositivo nunca se
  pierde.
- **Ajustes → Copia de seguridad** exporta e importa `progress.json`.

## Configuración

| Variable | |
| --- | --- |
| `MONGODB_URI` | cadena de conexión de Atlas (**secreta**: solo en `.env.local` y en Vercel) |
| `MONGODB_DB` | nombre de la base de datos (por defecto `sinophile`; en local, `sinophile_dev`) |

En Atlas, *Network Access* debe permitir conexiones desde Vercel (IP dinámica: `0.0.0.0/0`).
