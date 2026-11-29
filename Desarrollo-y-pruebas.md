## Entorno

Requisitos: **Node.js 24** y, para los tests de la API, conexión a internet la primera vez (se descarga un `mongod`).

```bash
git clone https://github.com/Pablo-Caballero-Maria/sinophile.git
cd sinophile
npm install
cp .env.example .env.local   # y rellena MONGODB_URI (solo para usar cuentas en local)
npm run dev                  # http://localhost:3000
```

| Orden | Qué hace |
| --- | --- |
| `npm run dev` | servidor de desarrollo (antes ejecuta `prepare-data`) |
| `npm run check` | tipos, lint, formato y tests: lo que comprueba la CI salvo el build |
| `npm test` | tests con Vitest |
| `npm run test:coverage` | tests con cobertura (`coverage/`, informe HTML incluido) |
| `npm run test:e2e` | tests de extremo a extremo con Playwright (antes, `npm run build`) |
| `npm run lint` | ESLint con las reglas de Next.js |
| `npm run typecheck` | TypeScript |
| `npm run format` | Prettier, 110 columnas y las clases de Tailwind ordenadas (`format:check` solo comprueba; `data/` queda fuera) |
| `npm run validate` | valida todas las carpetas de `data/` |
| `npm run build` · `npm start` | build de producción y servidor |
| `npm run dictionary` · `npm run hsk` | regeneran `data/cedict.json` y `data/hsk2.json` |

## Tests

**265 tests** en 27 ficheros, junto al código que prueban:

| Fichero | Qué prueba |
| --- | --- |
| `src/lib/data/data.test.ts` | las lecciones reales de `data/`, su validación y las palabras corregidas |
| `src/lib/core.test.ts` | utilidades de texto, el azar (uniforme, con `crypto.getRandomValues`) y las estadísticas del progreso |
| `src/lib/pinyin.test.ts` | tonos, comparación tolerante y división en sílabas con *erhua* |
| `src/lib/exercises/exercises.test.ts` | los 53 tipos de ejercicio con los datos reales, qué incluye cada elección, el modo silencioso, que el azar no pese nada, las opciones incorrectas, las frases, la corrección, la sesión, las URL y los ajustes |
| `src/lib/progress/progress.test.ts` | progreso desde JSON no fiable (también el de las versiones con XP y cajas), tiempo sin nota y guardados parciales |
| `src/lib/account/account.test.ts` | credenciales, ajustes y guardado en segundo plano |
| `src/server/api.test.ts` | **Better Auth y la API contra un MongoDB en memoria** (mongodb-memory-server): registro, entrada, salida, bloqueo, borrar la cuenta y la migración de las cuentas de antes |
| `src/server/passwords.test.ts` | los hashes de Better Auth y los de antes |
| `src/sw/requests.test.ts` · `src/lib/settings/theme.test.ts` | qué cachea el *service worker* y el tema |
| `src/lib/drawing.test.ts` | trazos a SVG, corrección de la escritura de memoria y búsqueda en el diccionario |
| `src/worker/worker.test.ts` | **el Web Worker de los datos**: CC-CEDICT (descarga única, búsqueda, entradas, segmentación, reintento tras un fallo), ejercicios y frases, y lo mismo a través de Comlink sobre un `MessageChannel` |
| `src/lib/hsk.test.ts` · `speech.test.ts` · `silent-audio.test.ts` · `tone-colors.test.ts` | la lista del HSK 2 (HSK 3.0), puntuación de la pronunciación, sonidos y modo silencioso, colores por tono |
| `src/lib/store.test.tsx` · `src/lib/remote-data.test.ts` | los stores de zustand (cambios locales y cargas, selectores) y lo que se descarga y se valida con zod |
| `src/lib/security-headers.test.ts` · `src/server/env.test.ts` | las cabeceras de seguridad y el CSP, y las variables de entorno del servidor |
| `src/components/layout/Shell.test.tsx` · `src/components/ui/UI.test.tsx` · `src/components/exercises/Cards.test.tsx` · `src/components/practice/Practice.test.tsx` | **componentes con Testing Library** (jsdom, `user-event`, `jest-dom`): las tres secciones de la navegación y el engranaje de los ajustes, el control segmentado, el interruptor, la casilla del modo silencioso, las tarjetas con cada cara, la pantalla de práctica (lo que entra, lo que se guarda, la lección de partida) y una sesión entera hasta su resumen |

La cobertura se mide con `@vitest/coverage-v8` sobre `src/lib`, `src/hooks`, `src/server`, `src/app/api`, `src/sw`, `src/worker` y `scripts`; las
páginas y los componentes de React quedan fuera. Los tests se ejecutan en Node; los de componentes piden jsdom con
`// @vitest-environment jsdom` (`vitest.setup.ts` carga los *matchers* de jest-dom y limpia la página tras cada test).

## Tests de extremo a extremo

**25 tests de Playwright** en [`e2e/`](https://github.com/Pablo-Caballero-Maria/sinophile/tree/main/e2e) contra el
build de producción servido con `next start`, con la API real y MongoDB (`mongodb://127.0.0.1:27017` y la base de
datos `sinophile_e2e`, o `MONGODB_URI` y `MONGODB_DB`). Cualquier error en la consola del navegador hace fallar el
test, y los fixtures convierten cada violación del CSP en un error.

| Fichero | Qué recorre |
| --- | --- |
| `inicio.spec.ts` | el inicio como invitado, su único modo de práctica (sin puntos, rachas ni logros), el resumen del HSK 2 (300 + 200 palabras) y la navegación (tres secciones, en el ordenador y en el móvil, y el engranaje de los ajustes) |
| `practicar.spec.ts` | que **cada lección de `data/`** tenga su página con todas sus palabras, que lleve a la pantalla de práctica, que la sesión dé solo lo elegido y sin fin, el modo silencioso y la escritura de memoria corregida |
| `diccionario.spec.ts` | búsqueda por español, por pinyin sin tonos y en CC-CEDICT, la ficha de palabra y el traductor |
| `cuenta.spec.ts` | crear una cuenta, cerrar sesión y volver a entrar, una contraseña incorrecta, que los ajustes (también lo elegido para practicar) se guarden y que el formulario explique lo que falta sin enviar nada |
| `seguridad.spec.ts` | las cabeceras de seguridad en páginas, datos y API, y que el CSP bloquee un script de otro sitio |
| `offline.spec.ts` | abrir sin conexión páginas que no se habían visitado y practicar (el Web Worker descarga los ejercicios a través del *service worker*), y el botón del tema |

Better Auth recibe en los tests de extremo a extremo un secreto de prueba y sin su límite por IP
(`AUTH_RATE_LIMIT=off`): todos los navegadores de los tests salen de la misma IP.

```bash
npm run build
npx playwright install chromium     # la primera vez
npm run test:e2e                    # o PW_EXECUTABLE_PATH=/ruta/a/chrome npm run test:e2e
```

## Integración continua

```mermaid
flowchart LR
    P(["push / PR"]) --> Q["Datos, lint, formato y tipos"]
    P --> T["Tests y cobertura"]
    P --> B["Build y Playwright<br/>servicio mongo:8"]
    P --> C["CodeQL"]
    Q & T & B --> I["Insignia de cobertura<br/>rama badges"]
```

- [`ci.yml`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/.github/workflows/ci.yml) valida `data/`, pasa ESLint, Prettier y TypeScript, ejecuta los tests con cobertura
  (resumen en la página de cada ejecución y el informe como artefacto), hace el build y ejecuta los tests de
  Playwright contra un servicio `mongo:8`. En `main` publica la insignia
  del README en la rama `badges`, que Vercel no despliega.
- [`codeql.yml`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/.github/workflows/codeql.yml) analiza el TypeScript y los *workflows*.
- [Dependabot](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/.github/dependabot.yml) propone cada lunes las actualizaciones de npm y de las Actions.
- El escaneo de secretos bloquea un *push* con una cadena de conexión o un token conocidos.

## Versiones

[Versionado semántico](https://semver.org/lang/es/) y [registro de cambios](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/CHANGELOG.md). Una clase nueva es una
versión menor (por ejemplo, la lección 6 fue la 0.6.0). Para publicar:

1. mueve lo de *Sin publicar* a una sección con la versión y la fecha, y actualiza los enlaces del final;
2. sube la versión en `package.json` y `CITATION.cff`;
3. `git tag -a vX.Y.Z -m "vX.Y.Z" && git push --tags` y crea la *release* con las notas del registro de cambios.
