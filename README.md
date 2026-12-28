# Gerador de Tabuada

Exercício inicial em Java que monta a tabuada de um número até o multiplicador escolhido.

![Java](https://img.shields.io/badge/Java-17%2B-orange)

## Contexto

Um dos primeiros exercícios da disciplina **Programação Orientada a Objetos I** (Ciência da Computação, IFC Campus Rio do Sul). O projeto do IntelliJ se chama `CalculadoraOrientada`.

## Como funciona

1. Lê o número da tabuada e até qual multiplicador ela deve ir
2. Se o primeiro valor for maior que o segundo, troca os dois e avisa
3. Mostra as linhas de `n x 1` até `n x limite`, no formato `n x i = resultado`

Exemplo: entradas `7` e `5` mostram `7 x 1 = 7` até `7 x 5 = 35`. Entradas `9` e `3` são trocadas e mostram a tabuada do 3 até 9.

## Pré-requisitos

- JDK 17 ou superior (testado com JDK 21)

## Como rodar

```bash
cd CalculadoraOrientada
javac -encoding UTF-8 -d out src/Main.java
java -cp out Main
```

## Estrutura

```
CalculadoraOrientada/
└── src/Main.java
```

## Status e próximos passos

Concluído. Ideias:

- Validar entrada não numérica e valores negativos
- Separar o cálculo num método `gerarTabuada(n, limite)` que devolve as linhas, e testar com JUnit

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
