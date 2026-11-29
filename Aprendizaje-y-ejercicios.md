## Un solo modo de práctica

sinophile tiene **un único modo de práctica**: infinito y sin vidas. Los ejercicios llegan uno tras otro hasta que
lo terminas (la ✕ de arriba o Esc), y entonces un resumen muestra las respuestas, los aciertos, el tiempo, los dibujos
sin corrección y los fallos para repasar. No hay puntos, niveles, rachas, logros ni récords: Progreso solo enseña
estadísticas de lo practicado.

```mermaid
flowchart LR
    A["Inicio · lección · palabra"] --> P["/practicar<br/>qué entra"]
    P -- "Empezar" --> S["/sesion?…<br/>un ejercicio al azar"]
    S -- "respuesta" --> F["corrección"]
    F -- "Continuar" --> S
    S -- "✕ Terminar" --> R["resumen"]
    R -- "Seguir practicando" --> S
    R -- "Cambiar ejercicios" --> P
```

## La pantalla de práctica

`/practicar` (**Elegir los ejercicios** en Inicio, el botón de cada lección y el de cada palabra) decide qué entra antes de
empezar ([`config.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/exercises/config.ts)). Lo
elegido se guarda con los ajustes de la cuenta y viaja en la URL de la sesión (`/sesion?l=3&ves=pinyin&…`: solo lo que
cambia respecto a lo de por defecto).

| Apartado | Opciones |
| --- | --- |
| Lecciones | todas o las que marques (o la palabra de una ficha) |
| Qué practicar | **palabras** y/o **frases** (las de ejemplo y los ejercicios de las clases, y las frases reales) |
| Lo que ves u oyes | el **hanzi** (leer), el **pinyin**, el **significado** o el **sonido** (escuchar) |
| Lo que respondes | el **hanzi** (escribir o reconocer), el **pinyin** y los tonos, el **significado** (traducir) o la **pronunciación** (hablar) |
| Cómo respondes | elegir entre opciones, teclear, ordenar fichas, emparejar, tarjetas (te autoevalúas), trazar (escritura guiada), escribir de memoria con corrección, dibujar de memoria sin corrección |

Un tipo de ejercicio entra si **lo que muestra, lo que pide y cómo** están marcados (la pronunciación se responde
siempre hablando, así que solo depende de «lo que respondes»). Debajo, la lista de los tipos que entran permite quitar
cualquiera por separado, y dice por qué no saldrá alguno: el modo silencioso (los de sonido), un navegador sin
micrófono (los de hablar) o que esas lecciones no tienen nada de ese tipo. Por defecto entra todo menos la
pronunciación, que necesita el micrófono.

## Los 53 tipos de ejercicio

El catálogo está en [`kinds.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/exercises/kinds.ts):
cada tipo es una combinación de lo que muestra, lo que pide y cómo, y sabe construirse a partir de las palabras y frases
de la sesión ([`words.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/exercises/words.ts),
[`sentences.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/exercises/sentences.ts),
[`curated.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/exercises/curated.ts)).

| De una **palabra**, viendo… | se pide… |
| --- | --- |
| el hanzi | el significado (elegir, teclear, emparejar), el pinyin (elegir los tonos, teclear, emparejar), una tarjeta, trazarlo o leerlo en voz alta |
| el significado | el hanzi (elegir, escribirlo de memoria con o sin corrección), el pinyin (elegir, teclear), una tarjeta o decirlo en chino |
| el pinyin | el hanzi (elegir, escribirlo de memoria con o sin corrección), el significado (elegir, teclear), una tarjeta o leerlo en voz alta |
| el sonido | el hanzi (elegir, dictado a mano con o sin corrección), el significado (elegir, teclear), el pinyin (elegir, teclear), una tarjeta o repetirlo |

| De una **frase**, viendo… | se pide… |
| --- | --- |
| el hanzi | qué significa (elegir), traducirla con fichas (al español o, si solo hay traducción inglesa, al inglés), su pinyin, una tarjeta o leerla en voz alta; y los huecos y los diálogos de las clases |
| la traducción | la frase en chino (elegir o montarla con fichas) o una tarjeta; y las preguntas de las clases |
| el pinyin | la frase en hanzi (elegir o montarla con fichas), qué significa, una tarjeta o leerla en voz alta |
| el sonido | cuál es (elegir), dictado con fichas, qué significa, una tarjeta o repetirla |

Las **frases** son las de ejemplo de `exercises.json` y las **frases reales** de `phrases.json`
([`pool.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/exercises/pool.ts)). Las traducciones
escritas en `exercises.json` dan a su frase las respuestas alternativas («星期一我有考试» y «我星期一有考试») y las fichas
de más. Las opciones incorrectas nunca comparten un significado con la correcta (孩子 / 子女), ni suenan igual cuando se
pregunta de oído o por el pinyin, y las de las frases están en el idioma de la buena.

## Aleatoriedad, sin repetición espaciada

No hay cajas de Leitner ni nada que pese lo que sabes: cada ejercicio es de **un tipo al azar** entre los elegidos,
todos con la misma probabilidad, sobre **una palabra o frase al azar** de la sesión
([`generate.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/exercises/generate.ts)). Solo se
evita repetir la palabra o frase del ejercicio anterior cuando hay otras. Si las lecciones no tienen nada de un tipo
(por ejemplo, frases), sale otro. Los números vienen del generador criptográfico del navegador, `crypto.getRandomValues`
([`random.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/random.ts)); los tests usan uno con
semilla.

La sesión es una máquina de estados pura
([`session.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/exercises/session.ts)): respuesta →
corrección → siguiente, hasta terminar.

## Corrección

| Ejercicio | Cómo se corrige |
| --- | --- |
| Elegir, emparejar | la opción o los pares correctos |
| Teclear el pinyin | comparación tolerante: tonos con números o marcas, espacios, *erhua*; avisa si solo fallan los tonos |
| Teclear el significado | sin tildes ni artículos, con una errata permitida |
| Fichas | la frase entera, o cualquiera de las alternativas de la clase |
| Trazar | el orden de trazos de Hanzi Writer, en vivo |
| Escribir de memoria | al terminar, trazo a trazo contra los del carácter ([`drawing.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/drawing.ts)): normaliza el dibujo y compara posición, dirección y forma; «Creo que estaba bien» lo da por bueno |
| Dibujar de memoria sin corrección | ninguna: se revela el hanzi para compararlo, y no cuenta como respuesta |
| Pronunciación | reconocimiento de voz (coincidencia de sílabas) o grabación y comparación con el modelo |
| Tarjetas | te autoevalúas: «Me la sabía» o «No me la sabía» |

Cada respuesta cuenta para la **destreza** del ejercicio (significado, escucha, pinyin, escritura, pronunciación o
frases) de cada palabra que practica; la ficha de la palabra y Progreso muestran los aciertos.

![Ficha de palabra con colores por tono y los botones para practicarla](https://raw.githubusercontent.com/Pablo-Caballero-Maria/sinophile/main/docs/img/palabra.webp)

## Voz y modo silencioso

- La voz china es el **TTS del navegador** ([`speech.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/speech.ts)); el reconocimiento de voz, el del
  navegador cuando existe.
- El **modo silencioso** quita los ejercicios de escucha y de pronunciación y apaga los sonidos; se guarda con los
  ajustes de la cuenta.

## Tu vocabulario y el HSK 2

En el inicio, **Tu vocabulario** cuenta las palabras que conoces, cuántas son del **HSK 2 del HSK 3.0** y qué parte de
sus 500 palabras dominas ([`hsk.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/hsk.ts)): las
300 del nivel 1 y las 200 del nivel 2 del《HSK 考试大纲》de 2025, que se ven por nivel. Una palabra cuenta como conocida si
está en tus lecciones o dentro de otra que conoces: 书 en 本书, 月 en 一月, y 杯 cuenta por 杯子. Las que se escriben igual
pero son palabras distintas (点 clasificador y verbo, 花 «gastar» y «flor», 过 guò y guo) muestran su categoría.
