**Português** | [English](README.en.md)

# Jogos de console em C

<p><img alt="C11" src="https://img.shields.io/badge/language-C11-00599C?style=flat-square&labelColor=1B2632&logo=c&logoColor=white"></p>

Dois jogos de terminal em C puro, feitos em dupla nas disciplinas de Algoritmos 1 e 2 para praticar laços, condicionais, strings e números aleatórios. Eu fiz a Corrida de Cavalos e meu colega fez o Jogo da Forca.

## Os jogos

- **Corrida de Cavalos**: você escolhe um de 3 cavalos e a distância (20, 35 ou 50); a cada rodada cada cavalo anda de 1 a 3 casas, até um cruzar a linha. O placar de vitórias fica na tela entre uma partida e outra, com cores no terminal.
- **Jogo da Forca**: adivinhar a palavra com tentativas limitadas, com o desenho da forca atualizado a cada erro.

Tecnologias: C | biblioteca padrão (stdio, stdlib, string, time)

## Como rodar

**Corrida de Cavalos**
```bash
gcc c-console-games/horse-race/corridadecavalos.c -o corrida
./corrida
```

**Jogo da Forca**
```bash
gcc c-console-games/hangman/jogodaforca.c -o forca
./forca
```

## Estrutura

```text
c-console-games/
|-- horse-race/
|   `-- corridadecavalos.c
`-- hangman/
    `-- jogodaforca.c
```

Corrida de Cavalos feita por [Daniel Augusto Silva](https://github.com/danidds07).
