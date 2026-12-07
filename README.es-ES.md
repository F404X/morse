<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-read-555555?style=for-the-badge"></a>
  <a href="README.pt-BR.md"><img alt="Português" src="https://img.shields.io/badge/Portugu%C3%AAs-ler-555555?style=for-the-badge"></a>
  <a href="README.es-ES.md"><img alt="Español" src="https://img.shields.io/badge/Espa%C3%B1ol-seleccionado-2ea44f?style=for-the-badge"></a>
</p>

# Morse

Un juego para el navegador que enseña código Morse haciéndote **teclearlo de verdad**. Toca para un punto, mantén para una raya y mira cómo se ilumina un mapa del árbol del Morse mientras tecleas, inspirado en un llavero de código Morse.

Sin instalación, sin compilación, sin dependencias: es un único archivo `index.html`.

## Características

- **Tecleo real.** Pulsa cualquier tecla del teclado o cualquier botón del ratón (también funciona con la pantalla táctil). Una pulsación corta es un punto (`·`) y una larga es una raya (`−`). Cada pulsación emite un sonido mientras la mantienes.
- **Un mapa que te sigue.** La pantalla principal es la tarjeta del llavero: los círculos son puntos y las barras son rayas. El camino que tecleas se ilumina desde la antena. Amarillo significa que el último símbolo aún no está decidido (la pulsación todavía puede convertirse en raya); verde significa que ya está definido.
- **Tecleo continuo.** El final de cada letra se detecta automáticamente, como en un decodificador real. El juego mide tu velocidad (se muestra en WPM) y se adapta a ella, así que puedes teclear palabras enteras sin esperar.
- **Más allá de la A–Z.** Los números `0–9` y la puntuación (`. , ? ' ! / ( ) & : ; = + - _ " $ @`) tienen sus propias páginas en el mapa. La A–Z es siempre la predeterminada; el juego solo cambia de página cuando el siguiente carácter no es una letra.
- **Cuatro idiomas.** Inglés (en-US), portugués (pt-BR), español (es-ES) y ruso (ru-RU), tanto en la interfaz como en los textos de práctica. El ruso usa el alfabeto cirílico y tiene su propia página А–Я en el mapa, con `Ё` tecleada como `Е` y `Ъ` como `Ь`. El idioma se elige según tu navegador, se recuerda y se puede cambiar desde el menú de la cabecera.
- **Temas claro y oscuro.** Amarillo y negro por defecto, con un tema claro a un clic en la cabecera. Tu elección se recuerda.
- **Una tabla de referencia.** La página de inicio lista el código Morse de todos los caracteres que enseña el juego.

## Modos

| Modo | Qué haces |
|---|---|
| **Fundamentos** | Ocho lecciones: letras por profundidad en el árbol, después números y después puntuación. Acierta el 90 % o más para desbloquear la siguiente lección. |
| **Textos** | Teclea palabras y frases enteras. Los acentos se eliminan (`Ã`→`A`, `Ñ`→`N`). |
| **Libre** | Teclea lo que quieras y mira la traducción. |

## Dificultades

| | Duración inicial del punto | La letra termina tras | Ayuda en pantalla | Espacios |
|---|---|---|---|---|
| **Tutorial** | 200 ms | 6 duraciones de punto en silencio | Un recorrido guiado de 7 pasos: pulsar, mantener, mezclar y, al final, una palabra. Cada paso explica qué pulsar, con el camino a seguir | Automáticos |
| **Fácil** | 125 ms | 4 duraciones de punto en silencio | Letras, el código, el camino a seguir y la indicación «toque corto / mantén largo» | Automáticos |
| **Medio** | 100 ms | 2,4 | Letras; el código aparece tras un error | Automáticos |
| **Difícil** | 75 ms | 2 | Sin letras en el mapa | Haces una pausa de unas 5 duraciones de punto |

La duración del punto se adapta a lo rápido que tecleas, así que la tabla solo muestra el punto de partida. Quien llega por primera vez empieza en el **Tutorial**; al terminarlo pasa a Fácil.

## Controles

| Entrada | Acción |
|---|---|
| Cualquier tecla / botón del ratón / toque | Corto = punto, largo = raya |
| `Backspace` | Borra el código que estás tecleando (y el texto traducido en el modo Libre) |
| `Esc` | Vuelve al menú |
| `Tab`, `F1`–`F12` y atajos con `Ctrl`/`Alt`/`Cmd` | El juego no los usa, así que los atajos del navegador siguen funcionando |

## Cómo ejecutarlo

Abre `index.html` en cualquier navegador moderno. Para servirlo en local:

```sh
python -m http.server 8000
```

y visita <http://localhost:8000>.

## Notas

- El mapa cubre las 26 letras (31 en ruso), los 10 números y los 18 signos de puntuación indicados arriba; los demás caracteres se ignoran en los textos de práctica.
- El sonido usa la Web Audio API y empieza tras tu primera tecla o clic, como exigen los navegadores.

## Licencia

[MIT](LICENSE)
