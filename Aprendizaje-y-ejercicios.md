## Repetición espaciada

Cada palabra se sigue por separado en **seis destrezas**: significado, escucha, pinyin, escritura, pronunciación y
frases. Cada par palabra × destreza está en una **caja de Leitner** del 0 al 6 ([`srs.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/srs.ts)):

```mermaid
stateDiagram-v2
    direction LR
    [*] --> C0
    C0 --> C1: acierto · repaso en 1 día
    C1 --> C2: acierto · 2 días
    C2 --> C3: acierto · 4 días
    C3 --> C4: acierto · 8 días
    C4 --> C5: acierto · 16 días
    C5 --> C6: acierto · 32 días
    C6 --> C6: acierto · 32 días
    C6 --> C4: fallo (baja dos cajas, repaso hoy)
    C3 --> C1: fallo
```

| Caja | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Repaso al llegar a ella | hoy | 1 día | 2 días | 4 días | 8 días | 16 días | 32 días |

- Un **acierto** sube una caja y programa el siguiente repaso; un **fallo** baja dos cajas y la deja para hoy.
- Una palabra que **no toca** repasar solo sube mientras está en las cajas de aprendizaje (0 y 1): estudiar diez veces
  el mismo día no finge un dominio a largo plazo.
- El **dominio** de una palabra en una destreza es su caja / 6; la ficha de cada palabra lo muestra por destreza.

## Sesiones

| Modo | Qué hace |
| --- | --- |
| Lección | presenta las palabras nuevas y las practica con ejercicios de todos los tipos |
| Repaso inteligente | lo que toca repasar según la repetición espaciada |
| Modo infinito | ejercicios sin fin con 3 vidas |
| Examen | nota de 0 a 10; la escritura de memoria se corrige trazo a trazo |
| Tarjetas | *flashcards* que empiezan por la cara que elijas en Practicar: el español (detrás, el hanzi, el pinyin y la pronunciación), el hanzi, el pinyin o el sonido (detrás, el resto), o una mezcla; la de sonido entrena la escucha y no sale en modo silencioso |
| Escucha · Pronunciación | solo esas destrezas (desaparecen en modo silencioso) |

La sesión es una máquina de estados en [`session.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/exercises/session.ts); el generador
([`generate.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/exercises/generate.ts)) mezcla los ejercicios escritos en `exercises.json` con los
automáticos.

## Tipos de ejercicio

| Ejercicio | Destreza | Cómo se corrige |
| --- | --- | --- |
| Significado (hanzi → español y al revés) | significado | opción correcta |
| Escucha y dictado de frases | escucha | opción o fichas |
| Pinyin y tonos (elegir y escribir) | pinyin | comparación tolerante: tonos con números o marcas, espacios, *erhua* |
| Emparejar | significado | pares |
| Rellenar huecos, traducir con fichas, diálogos, preguntas | frases | fichas o respuestas aceptadas |
| Escritura **guiada** | escritura | orden de trazos de Hanzi Writer |
| Escritura **libre** (iPad + Apple Pencil) | escritura | sin corrección: da XP, no cuenta para la precisión ni para la repetición espaciada |
| Escritura de memoria en exámenes | escritura | trazo a trazo |
| Pronunciación | pronunciación | reconocimiento de voz o grabación y comparación |

![Ficha de palabra con colores por tono y orden de trazos](https://raw.githubusercontent.com/Pablo-Caballero-Maria/sinophile/main/docs/img/palabra.webp)

## Voz y modo silencioso

- La voz china es el **TTS del navegador** ([`speech.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/speech.ts)); el reconocimiento de voz, el del
  navegador cuando existe.
- El **modo silencioso** quita los ejercicios de escucha y de pronunciación y apaga los sonidos; se guarda con los
  ajustes de la cuenta.

## Gamificación

XP por respuesta, niveles, **racha diaria**, meta diaria, combos, logros, estrellas por lección y récords. Todo se
deriva de cubos por día y de los estados de cada palabra, lo que permite combinar el progreso de dos dispositivos
sin perder nada (ver [API y cuentas](API-y-cuentas)).

## Tu vocabulario y el HSK 2

En el inicio, **Tu vocabulario** cuenta las palabras que conoces, cuántas son del **HSK 2 del HSK 3.0** y qué parte de
sus 500 palabras dominas ([`hsk.ts`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/src/lib/hsk.ts)): las
300 del nivel 1 y las 200 del nivel 2 del《HSK 考试大纲》de 2025, que se ven por nivel. Una palabra cuenta como conocida si
está en tus lecciones o dentro de otra que conoces: 书 en 本书, 月 en 一月, y 杯 cuenta por 杯子. Las que se escriben igual
pero son palabras distintas (点 clasificador y verbo, 花 «gastar» y «flor», 过 guò y guo) muestran su categoría.
