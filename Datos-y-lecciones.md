Todo el contenido vive en [`data/`](https://github.com/Pablo-Caballero-Maria/sinophile/tree/main/data). Cada clase
es una carpeta `data/lección N/`; el número del nombre marca el orden.

| Lección | Palabras |
| :---: | :---: |
| 1 | 23 |
| 2 | 67 |
| 3 | 21 |
| 4 | 25 |
| 5 | 27 |
| 6 | 19 |
| 7 | 23 |
| **Total** | **205** |

## `vocab.json`: las palabras de la clase

```json
[
  { "id": "ni-hao", "hanzi": "你好", "pinyin": "nǐ hǎo", "es": "hola" },
  { "id": "zaoshanghao", "hanzi": "早上好", "pinyin": "zǎoshang hǎo", "es": "buenos días" }
]
```

| Campo | Regla |
| --- | --- |
| `id` | único entre **todas** las clases; solo letras sin tildes, números, `-` y `_` |
| `hanzi` | caracteres chinos |
| `pinyin` | con marcas de tono (`nǐ hǎo`) |
| `es` | traducción al español |

En cuanto una palabra está en `vocab.json` ya se puede practicar con los ejercicios automáticos.

## `exercises.json`: notas, ejemplos y ejercicios

Lo escribe Claude siguiendo [`instructions.txt`](https://github.com/Pablo-Caballero-Maria/sinophile/blob/main/data/instructions.txt). Por cada palabra hay una nota, frases de
ejemplo segmentadas en palabras y ejercicios que las usan:

```json
{
  "version": 1,
  "words": {
    "zaoshanghao": {
      "note": "«Buenos días». Se forma como 你好 y 大家好: algo + 好…",
      "examples": [
        { "zh": ["早上好", "，", "老师", "！"], "pinyin": "Zǎoshang hǎo, lǎoshī!", "es": "¡Buenos días, profesor!" }
      ],
      "exercises": [
        { "type": "fill", "example": 1, "distractors": ["你好", "大家好"] },
        { "type": "translate", "example": 2, "direction": "es-zh", "distractors": ["他们", "也"] }
      ]
    }
  }
}
```

Tipos de ejercicio que se escriben a mano en `exercises.json` (en la lección 6, por ejemplo: 31 traducciones,
19 huecos, 10 preguntas de elección y 3 diálogos):

| `type` | Qué pide |
| --- | --- |
| `fill` | completar el hueco de una frase de ejemplo |
| `translate` | traducir una frase con fichas (`es-zh` o `zh-es`) |
| `choice` | una pregunta con opciones |
| `dialogue` | responder en una conversación |

El resto (significado, escucha, pinyin, tonos, emparejar, escritura, pronunciación, tarjetas) se genera solo a
partir de `vocab.json`.

## Añadir una clase

```mermaid
sequenceDiagram
    actor Yo
    participant GH as GitHub
    participant C as Claude
    participant V as Vercel
    Yo->>GH: data/lección 7/vocab.json
    GH->>V: push → build
    V-->>Yo: palabras ya practicables (1-2 min)
    Yo->>C: instructions.txt + vocab.json de todas las clases
    C-->>Yo: exercises.json de la lección 7
    Yo->>GH: data/lección 7/exercises.json
    GH->>V: push → build
    V-->>Yo: ejercicios publicados
```

> [!TIP]
> Antes de subir nada, `npm run validate` comprueba todas las carpetas de `data/` igual que el build. La CI lo
> ejecuta en cada *push*.

## Otros ficheros

| Fichero | Origen | Para qué |
| --- | --- | --- |
| `cedict.json` | `npm run dictionary` (CC-CEDICT, CC BY-SA 4.0) | diccionario y traductor (108 563 entradas) |
| `hsk2.json` | `npm run hsk` ([ofou/hsk](https://github.com/ofou/hsk), MIT) | las 500 palabras del HSK 2 del HSK 3.0 (temario de 2025: 300 del nivel 1 y 200 del nivel 2) para **Tu vocabulario**; cada una con su pinyin, su nivel y su categoría gramatical |
| `instructions.txt` | a mano | cómo debe escribir Claude el `exercises.json` de una clase |
