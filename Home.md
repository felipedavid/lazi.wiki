# Introduction

Linguagem destinada ao desenvolvimento de aplicações eficientes com possibilidade de expressão clara e sucinta dos seguintes conceitos:

  + C style (gerenciamento de memória manual)
  + Algoritmos não determinísticos (simulação, e.g. Monte Carlo)
  + Compilação não determinística
  + VM baseada em pilha
  + Runtime environment com personalidade
  + Aplicação em avaliação dinâmica de programa (espaço e tempo)

## Típos primitivos

  1. 

## Operadores nativos

  1. 

## Exemplo

```
define fibonacci(n: integer): integer as
    if (n < 2) then
        return 1
    return fibonacci(n - 1) + fibonacci(n - 2)

define start(argc: integer, argv: array): integer as
    n: integer
    r: integer
    if (argc > 1) then
        n <- argv[1] as integer
        r <- fibonacci(n)
        output(r)
```

O compilador, ou o ambiente de tempo de execução, deve detectar que a quantidade de chamadas recursivas derivadas da definição da função `fibonacci()` é ineficiente.
A partir dessa inferencia, deve apresentar ao usuário uma estimativa da complexidade em tempo e em memória e, possivelmente, sugerir uma técnica de projeto de algoritmos adequada para tornar a função mais eficiente.

## Inspirações

  1. https://github.com/pervognsen/bitwise