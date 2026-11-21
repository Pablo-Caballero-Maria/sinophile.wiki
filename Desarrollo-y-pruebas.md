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
| `npm test` | tests con Vitest |
| `npm run test:coverage` | tests con cobertura (`coverage/`, informe HTML incluido) |
| `npm run lint` | ESLint con las reglas de Next.js |
| `npm run typecheck` | TypeScript |
| `npm run validate` | valida todas las carpetas de `data/` |
| `npm run build` · `npm start` | build de producción y servidor |
| `npm run dictionary` · `npm run hsk` | regeneran `data/cedict.json` y `data/hsk1.json` |

## Tests

**115 tests** en 12 ficheros, junto al código que prueban:

| Fichero | Qué prueba |
| --- | --- |
| `src/lib/data/data.test.ts` | las lecciones reales de `data/`, su validación y las palabras corregidas |
| `src/lib/core.test.ts` | utilidades de texto, repetición espaciada y modelo de progreso |
| `src/lib/pinyin.test.ts` | tonos, comparación tolerante y división en sílabas con *erhua* |
| `src/lib/exercises/exercises.test.ts` | generación de sesiones, modo silencioso, escritura, corrección y máquina de estados |
| `src/lib/progress/progress.test.ts` | progreso desde JSON no fiable, práctica sin nota y guardados parciales |
| `src/lib/account/account.test.ts` | credenciales, ajustes y guardado en segundo plano |
| `src/server/api.test.ts` | **la API de cuentas contra un MongoDB en memoria** (mongodb-memory-server) |
| `src/lib/drawing.test.ts` | trazos a SVG, nota de la escritura y búsqueda en el diccionario |
| `src/lib/hsk.test.ts` · `speech.test.ts` · `silent-audio.test.ts` · `tone-colors.test.ts` | HSK 1, puntuación de la pronunciación, sonidos y modo silencioso, colores por tono |

La cobertura se mide con `@vitest/coverage-v8` sobre `src/lib`, `src/server`, `src/app/api` y `scripts`; las
páginas y los componentes de React no tienen tests unitarios.

## Integración continua

```mermaid
flowchart LR
    P(["push / PR"]) --> Q["Datos, lint y tipos"]
    P --> T["Tests y cobertura"]
    P --> B["Build de Next.js"]
    P --> C["CodeQL"]
    Q & T & B --> I["Insignia de cobertura<br/>rama badges"]
```

- [`ci.yml`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/.github/workflows/ci.yml) valida `data/`, pasa ESLint y TypeScript, ejecuta los tests con cobertura
  (resumen en la página de cada ejecución y el informe como artefacto) y hace el build. En `main` publica la insignia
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
