<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-selected-2ea44f?style=for-the-badge"></a>
  <a href="README.pt-BR.md"><img alt="Português" src="https://img.shields.io/badge/Portugu%C3%AAs-ler-555555?style=for-the-badge"></a>
  <a href="README.es-ES.md"><img alt="Español" src="https://img.shields.io/badge/Espa%C3%B1ol-leer-555555?style=for-the-badge"></a>
</p>

# Morse

A browser game for learning Morse code by **keying it yourself**. Tap for a dot, hold for a dash, and watch a map of the code tree light up as you go, modelled on a Morse code keychain card.

No install, no build, no dependencies: it is a single `index.html`.

## Features

- **Real keying.** Press any keyboard key or any mouse button (touch works too). A short press is a dot (`·`), a long press is a dash (`−`). Every press plays a tone for as long as you hold it.
- **A map that follows you.** The main screen is the keychain card: circles are dots, bars are dashes. The path you key lights up from the antenna. Yellow means the last symbol is still undecided (the press may yet grow into a dash); green means it is settled.
- **Continuous typing.** The end of a letter is detected automatically, like a real decoder. The game measures your speed (shown as WPM) and adapts to it, so you can key whole words without waiting.
- **Beyond A–Z.** Digits `0–9` and punctuation (`. , ? ' ! / ( ) & : ; = + - _ " $ @`) have their own map pages. A–Z is always the default; the game only switches pages when the next character is not a letter.
- **Four languages.** English (en-US), Portuguese (pt-BR), Spanish (es-ES) and Russian (ru-RU), for the interface and the practice texts. Russian uses the Cyrillic alphabet and has its own А–Я map page, with `Ё` keyed as `Е` and `Ъ` as `Ь`. The language is picked from your browser, remembered, and can be changed from the menu in the header.
- **Light and dark themes.** Yellow and black by default, with a light theme one click away in the header. Your choice is remembered.
- **A reference chart.** The home page lists the Morse code of every character the game teaches.

## Modes

| Mode | What you do |
|---|---|
| **Fundamentals** | Eight lessons: letters by depth in the tree, then digits, then punctuation. Score 90% or better to unlock the next lesson. |
| **Texts** | Key whole words and sentences. Accents are dropped (`Ã`→`A`, `Ñ`→`N`). |
| **Free** | Key anything and see it decoded. |

## Difficulties

| | Starting dot length | Letter ends after | Help on screen | Spaces |
|---|---|---|---|---|
| **Tutorial** | 200 ms | 6 dot lengths of silence | A guided 7-step walkthrough: tap, hold, mix, then a word. Each step explains what to press, with the path to follow | Automatic |
| **Easy** | 125 ms | 4 dot lengths of silence | Letters, the code, the path to follow, and a "short click / long hold" cue | Automatic |
| **Medium** | 100 ms | 2.4 | Letters; the code appears after a mistake | Automatic |
| **Hard** | 75 ms | 2 | No letters on the map | You pause for about 5 dot lengths |

The dot length adapts to how fast you key, so the table only gives the starting point. First-time visitors start in the **Tutorial**; finishing it moves you on to Easy.

## Controls

| Input | Action |
|---|---|
| Any key / mouse button / touch | Short = dot, long = dash |
| `Backspace` | Clear the code being keyed (and the decoded text in Free mode) |
| `Esc` | Back to the menu |
| `Tab`, `F1`–`F12`, and shortcuts with `Ctrl`/`Alt`/`Cmd` | Left alone, so browser shortcuts keep working |

## Run it

Open `index.html` in any modern browser. To serve it locally instead:

```sh
python -m http.server 8000
```

then visit <http://localhost:8000>.

## Notes

- The map covers the 26 letters (31 in Russian), 10 digits and 18 punctuation marks listed above; other characters are ignored in the practice texts.
- Sound uses the Web Audio API and starts after your first key press or click, as browsers require.

## License

[MIT](LICENSE)
