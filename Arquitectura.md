sinophile es una aplicación **Next.js 16** (App Router) en **TypeScript** desplegada en **Vercel**. Casi todo es
estático: las páginas se generan en el *build* y solo una pequeña API, con sus funciones en París, habla con
**MongoDB Atlas**.

```mermaid
flowchart TB
    subgraph Build["Build (Vercel, en cada push a main)"]
        D["data/lección N/<br/>vocab.json · exercises.json"] --> PD["scripts/prepare-data.ts<br/>valida y genera"]
        PD --> L["src/generated/lessons.json<br/>(vocabulario, dentro del JS)"]
        PD --> E["public/data/exercises.json<br/>(se descarga al usarlos)"]
        PD --> S["public/strokes/<br/>(trazos de cada carácter usado)"]
        L & E & S --> NB["next build"]
    end
    subgraph Ejecucion["En ejecución"]
        B["Navegador"] -- "páginas y datos" --> SW["Service worker<br/>(caché sin conexión)"] --> CDN["CDN de Vercel"]
        B -- "JSON, solo lo que cambia" --> API["src/app/api<br/>Better Auth y progreso<br/>funciones (cdg1)"]
        API --> M[("MongoDB Atlas<br/>europe-west1")]
    end
    NB --> CDN
```

## Capas

| Capa | Dónde | Qué hace |
| --- | --- | --- |
| Páginas | `src/app/*/page.tsx` | inicio, practicar (la pantalla de práctica), sesión, lección, diccionario, palabra, progreso, ajustes y cuenta |
| Componentes | `src/components/` | presentan la lógica, por área: `layout/` (barras y proveedores), `ui/`, `hanzi/` (caracteres y lienzo de dibujo), `home/`, `settings/`, `practice/`, `exercises/`, `session/` (un fichero por componente, en PascalCase: `UI.tsx`, `Hanzi.tsx`…) |
| Hooks | `src/hooks/` | hooks de React propios: `useDictionary.ts` (CC-CEDICT a través del worker) |
| Lógica | `src/lib/` | TypeScript sin React: el catálogo de ejercicios y su generación al azar, pinyin, corrección, sesión, estadísticas, voz, diccionario |
| Segundo plano | `src/worker/` | el Web Worker de los datos (Comlink): CC-CEDICT, ejercicios y frases |
| Servidor | `src/server/` | MongoDB con colecciones tipadas, Better Auth (cuentas y sesiones), progreso y ajustes |
| Sin conexión | `src/sw/` | el *service worker* (Serwist): qué guarda y cómo |
| API | `src/app/api/` | rutas HTTP que usan `src/server` |
| Datos | `data/` → `scripts/` | ficheros que escribo yo (y Claude), validados y transformados en el *build* |

## Decisiones

- **Estático por defecto.** El vocabulario va dentro del JavaScript; los ejercicios de todas las clases se descargan
  aparte al usarlos, y los trazos de Hanzi Writer se sirven como ficheros. No hace falta servidor para practicar.
- **El navegador no guarda datos de la app**: solo la cookie de sesión HttpOnly. El modo invitado vive en memoria.
- **Los datos se validan en el build**: un JSON con errores de contenido se ignora y se muestra en
  *Ajustes → Estado de los datos*; un JSON inválido hace fallar el build y Vercel mantiene la versión anterior.
- **Funciones junto a la base de datos**: `vercel.json` fija la región `cdg1` (París), cerca del clúster de Atlas
  (GCP europe-west1).
- **La lógica, sin React**: se prueba con Vitest sin navegador; los componentes, con Testing Library en jsdom; el
  conjunto, con Playwright contra el build.
- **Telemetría sin cookies**: Vercel Web Analytics (visitas) y Speed Insights (Core Web Vitals de visitas
  reales) se incluyen solo en el build que hace Vercel (`VERCEL=1`, ver
  [`VercelTelemetry.tsx`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/components/layout/VercelTelemetry.tsx)),
  así que ni el desarrollo local ni la CI cargan sus scripts.

## Despliegue

| Rama | Resultado |
| --- | --- |
| `main` | producción en [sinophile.vercel.app](https://sinophile.vercel.app) |
| otras ramas | vista previa de Vercel |
| `badges` | solo guarda la insignia de cobertura; Vercel no la despliega |

Variables de entorno en Vercel: `MONGODB_URI` (secreta) y `MONGODB_DB`. Node.js 24.x.

## Sin conexión, tema y carga

- Un ***service worker*** construido con [Serwist](https://serwist.pages.dev)
  ([`src/sw/worker.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/sw/worker.ts), servido en
  `/serwist/sw.js`) precachea al instalarse el build, las lecciones, los ejercicios y los trazos, y descarga todas las
  páginas: tras la primera visita la app abre y se practica **sin conexión**. Las páginas van primero a la red (con
  conexión siempre se ve la última versión), la API nunca se cachea (el modo invitado funciona sin red y los cambios de
  una cuenta esperan a la conexión) y CC-CEDICT, de 7 MB, se guarda tras su primer uso. Lo que no esté guardado
  muestra `/~offline`.
- **Tema** claro por defecto (ya no sigue al sistema) u oscuro, con el botón de la barra superior o en Ajustes; es uno
  de los ajustes de la cuenta.
- **Esqueletos de carga**: cada página muestra el suyo mientras carga (`loading.tsx`, y los de cada componente
  mientras llega la cuenta, los ejercicios o el diccionario).

## El Web Worker de los datos

Lo pesado no se hace en el hilo de la página. Un **Web Worker** ([`src/worker/`](https://github.com/Pablo-Caballero-Maria/sinophile/tree/main/src/worker))
descarga CC-CEDICT (7 MB, 108 563 entradas), lo valida con zod, lo indexa (pinyin canónico, glosas normalizadas, un
índice por entrada) y busca en él a cada tecla; parte en palabras las frases del traductor; y descarga y valida los
ejercicios y las frases de todas las lecciones. [Comlink](https://github.com/GoogleChromeLabs/comlink) hace que la
página llame a esas funciones como si fueran suyas y reciba promesas, y TanStack Query guarda cada respuesta
(`src/lib/data/remote.ts`, `src/hooks/useDictionary.ts`).

```mermaid
sequenceDiagram
    participant P as Página (React)
    participant Q as TanStack Query
    participant W as Web Worker
    participant SW as Service worker
    P->>Q: useDictionarySearch("电脑")
    Q->>W: searchDictionary("电脑") (Comlink)
    W->>SW: fetch /data/cedict.json (la primera vez)
    SW-->>W: CC-CEDICT
    W-->>Q: entradas
    Q-->>P: resultados
```

El worker se crea la primera vez que hace falta y dura toda la visita. Los tests lo prueban sin navegador: un
`MessageChannel` hace de hilo del worker. El *service worker* sirve su script con la URL con la que se pide, porque
Turbopack lleva en ella (`#params=…`) la configuración del worker.

## Estado, datos, formularios y animaciones

| Pieza | Dónde | Para qué |
| --- | --- | --- |
| **Zustand** | `src/lib/store.ts` | los stores de ajustes, progreso y cuenta. Distingue un cambio del alumno (`set`, que se sube a su cuenta) de una carga desde el servidor (`load`); los componentes leen con selectores |
| **TanStack Query** | `src/lib/query.ts` | ejercicios, frases y CC-CEDICT (que contesta el Web Worker), trazos y traducciones, una vez por recurso y compartidos por toda la app (también por Hanzi Writer, fuera de React); las acciones de la cuenta son mutaciones |
| **React Hook Form** + **Zod** | `src/app/cuenta`, `src/app/diccionario` | los formularios de la cuenta y el traductor, con los esquemas de `src/lib/account/types.ts`, los mismos que usa Better Auth en el servidor |
| **Zod** | `src/lib/zod.ts` | además, los cuerpos de la API, las variables de entorno (`src/server/env.ts`) y todo lo descargado (ejercicios, diccionario, trazos, respuestas de los traductores). Va sin `eval`, como exige el CSP |
| **Motion** | `src/lib/motion.ts` | la hoja de corrección tras cada respuesta y los errores de los formularios; ninguna animación si el sistema pide reducir el movimiento |

## Seguridad

- **Cabeceras** (`src/lib/security-headers.ts`, aplicadas en `next.config.ts`): Content Security Policy, HSTS,
  `nosniff`, `X-Frame-Options` y `frame-ancestors 'none'`, `Referrer-Policy`, `Cross-Origin-Opener-Policy` y
  `Permissions-Policy` (el micrófono, solo para la propia web). El CSP deja conectar solo con la propia web, el
  traductor de Google, MyMemory y jsDelivr (trazos que no están en `public/strokes/`), y en las vistas previas,
  con la barra de Vercel.
- Los scripts admiten `'unsafe-inline'`: las páginas son estáticas y Next.js pone datos en `<script>` en línea que
  solo un *nonce* por petición podría autorizar (lo que obligaría a renderizar cada visita en el servidor).
- **Firewall de Vercel**: mitigación DDoS, una regla que registra las sondas de escáneres (WordPress, `.env`,
  `.git`…) y *Bot Protection* y *AI Bots* en modo registro. El límite de intentos por IP es el de Better Auth.
