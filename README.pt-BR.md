<p align="center">
  <a href="README.md"><img alt="English" src="https://img.shields.io/badge/English-read-555555?style=for-the-badge"></a>
  <a href="README.pt-BR.md"><img alt="Português" src="https://img.shields.io/badge/Portugu%C3%AAs-selecionado-2ea44f?style=for-the-badge"></a>
  <a href="README.es-ES.md"><img alt="Español" src="https://img.shields.io/badge/Espa%C3%B1ol-leer-555555?style=for-the-badge"></a>
</p>

# Morse

Um jogo para o navegador que ensina código Morse fazendo você **digitá-lo de verdade**. Toque para um ponto, segure para um traço e veja um mapa da árvore do Morse se acender conforme você digita, inspirado em um chaveiro de código Morse.

Sem instalação, sem build, sem dependências: é um único arquivo `index.html`.

## Recursos

- **Digitação de verdade.** Pressione qualquer tecla do teclado ou qualquer botão do mouse (toque na tela também funciona). Um toque curto é um ponto (`·`) e um toque longo é um traço (`−`). Cada toque emite um som enquanto você o mantém.
- **Um mapa que acompanha você.** A tela principal é o cartão do chaveiro: círculos são pontos, barras são traços. O caminho que você digita se acende a partir da antena. Amarelo significa que o último símbolo ainda não foi decidido (o toque ainda pode virar traço); verde significa que ele está definido.
- **Digitação contínua.** O fim de cada letra é detectado automaticamente, como num decodificador de verdade. O jogo mede a sua velocidade (exibida em WPM) e se adapta a ela, então você pode digitar palavras inteiras sem esperar.
- **Além do A–Z.** Números `0–9` e pontuação (`. , ? ' ! / ( ) & : ; = + - _ " $ @`) têm páginas próprias no mapa. O A–Z é sempre o padrão; o jogo só troca de página quando o próximo caractere não é uma letra.
- **Quatro idiomas.** Inglês (en-US), português (pt-BR), espanhol (es-ES) e russo (ru-RU), na interface e nos textos de prática. O russo usa o alfabeto cirílico e tem uma página própria А–Я no mapa, com `Ё` digitado como `Е` e `Ъ` como `Ь`. O idioma é escolhido pelo seu navegador, lembrado e pode ser trocado no menu do cabeçalho.
- **Temas claro e escuro.** Amarelo e preto por padrão, com um tema claro a um clique no cabeçalho. Sua escolha é lembrada.
- **Uma tabela de referência.** A página inicial lista o código Morse de todos os caracteres que o jogo ensina.

## Modos

| Modo | O que você faz |
|---|---|
| **Fundamentos** | Oito lições: letras por profundidade na árvore, depois números, depois pontuação. Acerte 90% ou mais para liberar a próxima lição. |
| **Textos** | Digite palavras e frases inteiras. Os acentos são removidos (`Ã`→`A`, `Ñ`→`N`). |
| **Livre** | Digite qualquer coisa e veja a tradução. |

## Dificuldades

| | Duração inicial do ponto | A letra termina após | Ajuda na tela | Espaços |
|---|---|---|---|---|
| **Tutorial** | 200 ms | 6 durações de ponto em silêncio | Um passo a passo guiado de 7 etapas: tocar, segurar, misturar e, por fim, uma palavra. Cada etapa explica o que pressionar, com o caminho a seguir | Automáticos |
| **Fácil** | 125 ms | 4 durações de ponto em silêncio | Letras, o código, o caminho a seguir e a indicação "toque curto / segurar longo" | Automáticos |
| **Médio** | 100 ms | 2,4 | Letras; o código aparece após um erro | Automáticos |
| **Difícil** | 75 ms | 2 | Sem letras no mapa | Você faz uma pausa de cerca de 5 durações de ponto |

A duração do ponto se adapta à sua velocidade, então a tabela mostra apenas o ponto de partida. Quem chega pela primeira vez começa no **Tutorial**; ao terminá-lo, passa para o Fácil.

## Controles

| Entrada | Ação |
|---|---|
| Qualquer tecla / botão do mouse / toque | Curto = ponto, longo = traço |
| `Backspace` | Apaga o código que está sendo digitado (e o texto traduzido no modo Livre) |
| `Esc` | Volta ao menu |
| `Tab`, `F1`–`F12` e atalhos com `Ctrl`/`Alt`/`Cmd` | Não são usados pelo jogo, então os atalhos do navegador continuam funcionando |

## Como executar

Abra o `index.html` em qualquer navegador moderno. Para servir localmente:

```sh
python -m http.server 8000
```

e acesse <http://localhost:8000>.

## Observações

- O mapa cobre as 26 letras (31 em russo), os 10 números e as 18 pontuações listadas acima; outros caracteres são ignorados nos textos de prática.
- O som usa a Web Audio API e só começa depois da sua primeira tecla ou clique, como os navegadores exigem.

## Licença

[MIT](LICENSE)
