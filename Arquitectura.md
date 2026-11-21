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
        B["Navegador"] -- "páginas y datos" --> CDN["CDN de Vercel"]
        B -- "JSON, solo lo que cambia" --> API["src/app/api<br/>funciones (cdg1)"]
        API --> M[("MongoDB Atlas<br/>europe-west1")]
    end
    NB --> CDN
```

## Capas

| Capa | Dónde | Qué hace |
| --- | --- | --- |
| Páginas | `src/app/*/page.tsx` | inicio, lección, practicar, sesión, diccionario, palabra, progreso, ajustes y cuenta |
| Componentes | `src/components/` | presentan la lógica: ejercicios, sesión, hanzi, lienzo de dibujo (un fichero por componente, en PascalCase: `UI.tsx`, `Hanzi.tsx`…) |
| Lógica | `src/lib/` | TypeScript sin React: repetición espaciada, pinyin, corrección, sesiones, progreso, voz, diccionario |
| Servidor | `src/server/` | MongoDB, contraseñas y sesiones, operaciones de cuenta |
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
  [`VercelTelemetry.tsx`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/components/VercelTelemetry.tsx)),
  así que ni el desarrollo local ni la CI cargan sus scripts.

## Despliegue

| Rama | Resultado |
| --- | --- |
| `main` | producción en [sinophile.vercel.app](https://sinophile.vercel.app) |
| otras ramas | vista previa de Vercel |
| `badges` | solo guarda la insignia de cobertura; Vercel no la despliega |

Variables de entorno en Vercel: `MONGODB_URI` (secreta) y `MONGODB_DB`. Node.js 24.x.
