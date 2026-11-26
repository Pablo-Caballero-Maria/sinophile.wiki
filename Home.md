<p align="center">
  <img src="https://raw.githubusercontent.com/Pablo-Caballero-Maria/sinophile/main/public/icon.svg" alt="" width="72">
</p>

<p align="center">
  <a href="https://sinophile.vercel.app"><img src="https://img.shields.io/badge/abrir-la_app-c32f37?logo=vercel" alt="Abrir la app"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/sinophile/actions/workflows/ci.yml"><img src="https://github.com/Pablo-Caballero-Maria/sinophile/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/Pablo-Caballero-Maria/sinophile/releases"><img src="https://img.shields.io/github/v/release/Pablo-Caballero-Maria/sinophile?label=versi%C3%B3n" alt="Versión"></a>
</p>

Bienvenido a la wiki de **sinophile 汉**, la app web con la que estudio el vocabulario de chino mandarín de cada clase.
El [README](https://github.com/Pablo-Caballero-Maria/sinophile#readme) cuenta qué hace; aquí se explica **cómo está
hecha** y **cómo se mantiene**.

![Inicio de sinophile](https://raw.githubusercontent.com/Pablo-Caballero-Maria/sinophile/main/docs/img/inicio.webp)

## Páginas

| | Página | De qué trata |
| :---: | --- | --- |
| 🏗️ | [Arquitectura](Arquitectura) | páginas estáticas, API, datos generados, despliegue en Vercel |
| 🗂️ | [Datos y lecciones](Datos-y-lecciones) | formato de `vocab.json` y `exercises.json`, validación, cómo añadir una clase |
| 🧠 | [Aprendizaje y ejercicios](Aprendizaje-y-ejercicios) | repetición espaciada, sesiones, corrección, escritura y voz |
| 🔐 | [API y cuentas](API-y-cuentas) | Better Auth, rutas, contraseñas, sesiones y sincronización del progreso |
| 🛠️ | [Desarrollo y pruebas](Desarrollo-y-pruebas) | entorno local, tests, cobertura, CI y versiones |
| ❓ | [Preguntas frecuentes](Preguntas-frecuentes) | dudas habituales |

## En cifras

| | |
| --- | --- |
| Lecciones | **7** (205 palabras) |
| Tipos de ejercicio | **más de 12** (significado, escucha, dictado, pinyin y tonos, emparejar, huecos, traducción con fichas, diálogos, preguntas, escritura guiada y libre, pronunciación…) |
| Diccionario | **CC-CEDICT**, 108 563 entradas |
| Destrezas por palabra | **6**: significado, escucha, pinyin, escritura, pronunciación y frases |
| De la clase a la web | **1-2 min** |
| Tests | **166** unitarios, de integración y de componentes (Vitest y Testing Library) y **23** de extremo a extremo (Playwright) |

```mermaid
mindmap
  root((sinophile))
    Aprender
      Lecciones
      Repetición espaciada
      Exámenes 0-10
      Modo infinito
    Practicar
      Escucha y dictado
      Pinyin y tonos
      Escritura de hanzi
      Pronunciación
    Consultar
      Diccionario CC-CEDICT
      Traductor
      Ficha de palabra
    Motivación
      XP y niveles
      Rachas y meta diaria
      Logros
      Tu vocabulario · HSK 2 (HSK 3.0)
```

Resumen en inglés en mi [portfolio](https://pablo-caballero.vercel.app/projects/sinophile).
