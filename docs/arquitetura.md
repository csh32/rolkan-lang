# Arquitetura da Rolkan

Como o compilador é organizado por dentro, e por quê.
A mesma documentação em texto puro está em [arquitetura.txt](arquitetura.txt),
para inteligência artificial ler e codar.

## Visão geral

```
código fonte
    |
    v
[ Tokenizer ]    fatia o texto em tokens
    |  lista de { expr } / { value }
    v
[ Parser ]       monta a árvore do programa
    |  árvore
    v
[ Interpretador ] executa a árvore
```

Cada etapa recebe o resultado da anterior e não conhece as outras.
Dá para testar cada uma sozinha.

## 1. Tokenizer

Lê o código fonte e devolve uma lista plana de objetos, na ordem em que
aparecem. Cada item tem um campo só:

- `{ expr }` — palavra-chave ou símbolo: `__Const`, `__String`,
  `__Equal`, `__Print`
- `{ value }` — nome ou valor: `"text"`, `"Você é feliz"`

Token é sequência, então é lista — não Map. Com Map, duas declarações
com a mesma chave se apagariam; com lista, cada item fica na ordem em
que apareceu. O tokenizer não entende significado, só fatia.

Limite conhecido da v1: a primeira versão separa por espaço, então
string com espaço dentro quebra em pedaços. A correção é ler caractere
por caractere, do `"` inicial até o próximo `"`.

## 2. Parser

Lê a lista de `{ expr }` / `{ value }` e monta a árvore do programa.
É aqui que `__Const` + `__String` + nome + `__Equal` + valor viram uma
declaração, e que o corpo de uma função vira lista de comandos aninhada.

## 3. Interpretador

Executa a árvore de cima para baixo. Trabalhar com forma estruturada no
meio tem duas vantagens:

- **Erro localizado** — cada instrução é um passo conhecido, então dá
  para dizer onde quebrou.
- **Memória rastreável** — cada valor nasce num passo conhecido e morre
  quando sai de escopo.

## Por que TypeScript

Em produção roda o JavaScript compilado, sem diferença de velocidade.
O ganho é no desenvolvimento: o formato de cada etapa é um contrato, e
se o tokenizer mudar o que devolve, o parser reclama na hora de escrever.
Código fonte do usuário é entrada externa, então cada etapa valida o
que recebe com `if` comum.

## Decisões

- Linguagem normal: sem ser para IA, sem ser de startup.
- Primeiro funcionando, depois bonito.
- Tudo num compilador só por enquanto; separar em módulos vem quando o
  projeto pedir.
