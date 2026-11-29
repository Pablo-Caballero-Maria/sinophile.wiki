<details>
<summary><b>¿Cómo elijo qué practicar?</b></summary>

En Inicio, **Elegir los ejercicios** (o el botón de una lección o de una palabra): las lecciones, palabras o frases, lo que ves (hanzi, pinyin, significado o sonido), lo que respondes y
cómo. Debajo salen los tipos de ejercicio que entran, para quitar los que no quieras. Se guarda con tu cuenta, y
**Empezar** en Inicio arranca con lo último elegido.

</details>

<details>
<summary><b>¿Por qué no hay repetición espaciada ni puntos?</b></summary>

Porque la práctica es al azar: cada ejercicio es de un tipo y de una palabra o frase cualesquiera de las elegidas, todos
igual de probables. Progreso muestra estadísticas (respuestas, aciertos, tiempo, actividad) sin puntos, rachas ni logros.

</details>

<details>
<summary><b>¿Necesito una cuenta?</b></summary>

No. El modo invitado permite usarlo todo; solo que al cerrar la app el progreso se pierde. Al crear una cuenta (o
entrar en ella) puedes añadirle lo que practicaste como invitado.

</details>

<details>
<summary><b>¿Dónde se guarda mi progreso?</b></summary>

En MongoDB Atlas, asociado a tu cuenta. El navegador solo guarda la cookie de sesión. Puedes exportarlo e importarlo
desde **Ajustes → Copia de seguridad**, y borrarlo cuando quieras.

</details>

<details>
<summary><b>He encontrado un error en una palabra o en un ejercicio</b></summary>

Abre un *issue* con la plantilla
[«Error en el vocabulario o en un ejercicio»](https://github.com/Pablo-Caballero-Maria/sinophile/issues/new?template=error_en_datos.yml)
indicando la lección y la palabra.

</details>

<details>
<summary><b>¿Por qué no oigo nada?</b></summary>

La voz es la del navegador: comprueba que tiene una voz china instalada (en Ajustes del sistema) y que el **modo
silencioso** no está marcado.

</details>

<details>
<summary><b>¿Funciona en iPad con Apple Pencil?</b></summary>

Sí: la escritura de memoria está pensada para eso. Ves la palabra en español o su pinyin (o la oyes), la dibujas en un
lienzo en blanco y se corrige trazo a trazo, o, si eliges la que no se corrige, se revela el hanzi para que compares.

</details>

<details>
<summary><b>¿Qué pasa si subo un JSON roto?</b></summary>

Si el JSON ni siquiera es válido, el build de Vercel falla y la web sigue con la versión anterior. Si es válido pero
algún ejercicio está mal, la app lo ignora y lo muestra en **Ajustes → Estado de los datos**. La CI ejecuta
`npm run validate` en cada *push* para detectarlo antes.

</details>

<details>
<summary><b>¿Puedo usarla para mis propias clases?</b></summary>

Sí: es MIT. Haz un *fork*, sustituye `data/lección N/` por tus clases, crea un clúster de MongoDB Atlas y despliega
en Vercel con `MONGODB_URI` y `MONGODB_DB`.

</details>

<details>
<summary><b>¿Funciona sin conexión?</b></summary>

Sí, tras abrirla una vez con conexión: el *service worker* guarda la app, las lecciones y los trazos. Sin conexión se
practica como invitado o con la cuenta abierta (los cambios se suben al volver la conexión); el diccionario general
solo si ya se había usado.

</details>

<details>
<summary><b>Entré antes de la versión 1.2 y me pide entrar otra vez</b></summary>

Las cuentas pasaron a Better Auth: tu cuenta, tu contraseña y tu progreso siguen, pero las sesiones abiertas no se
podían pasar. Entra una vez con tu usuario y contraseña.

</details>
