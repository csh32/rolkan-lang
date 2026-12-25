# Arquitetura da Rolkan

Como o compilador é organizado por dentro, e por quê.

## Visão geral

```
código fonte
    │
    ▼
┌─────────────┐
│  Tokenizer  │  fatia o texto em tokens
└─────────────┘
    │  lista de { expr } / { value }
    ▼
┌─────────────┐
│   Parser    │  monta a árvore do programa (AST)
└─────────────┘
    │  árvore
    ▼
┌─────────────┐
│Interpretador│  executa a árvore
└─────────────┘
```

Cada etapa recebe o resultado da anterior e não conhece as outras. Dá para testar cada uma sozinha.

## 1. Tokenizer

Lê o código fonte e devolve uma lista plana de objetos, na ordem em que aparecem. Cada item tem um campo só:

- `{ expr }` — palavra-chave ou símbolo: `__Const`, `__String`, `__Equal`, `__Print`
- `{ value }` — nome ou valor: `"text"`, `"Você é feliz"`

```json
[
  { "expr": "__Const" },
  { "expr": "__String" },
  { "value": "text" },
  { "expr": "__Equal" },
  { "value": "Você é feliz" },
  { "expr": "__Print" },
  { "value": "text" }
]
```

Token é sequência, então é lista — não Map. Com Map, duas declarações com a mesma chave se apagariam; com lista, cada item fica na ordem em que apareceu.

O tokenizer não entende significado. Ele só fatia. Quem entende é o parser.

### Limite conhecido da v1

A primeira versão separa por espaço (`split`), então uma string com espaço dentro quebra em pedaços:

```
"Você é feliz"  →  '"Você'  'é'  'feliz";'
```

A correção é ler caractere por caractere: ao encontrar `"`, ler até a próxima `"` como um item só. Fica para depois que o caminho completo funcionar de ponta a ponta.

## 2. Parser

Lê a lista de `{ expr }` / `{ value }` e monta a árvore do programa. É aqui que `__Const` + `__String` + nome + `__Equal` + valor viram uma declaração, e que o corpo de uma função vira lista de comandos aninhada.

Cada comando da árvore é um objeto dizendo o que ele é, com os pedaços dentro dele como objetos filhos.

## 3. Interpretador

Executa a árvore de cima para baixo: declara a constante, guarda a função, chama, imprime.

Trabalhar com uma forma estruturada no meio (tokens e árvore) tem duas vantagens:

- **Erro localizado** — cada instrução é um passo conhecido, então dá para dizer onde quebrou, em vez de um erro genérico no meio do texto
- **Memória rastreável** — cada valor nasce num passo conhecido e morre quando sai de escopo, então dá para saber quem alocou e quem não liberou

## Por que TypeScript

O compilador é escrito em TypeScript. Em produção roda o JavaScript compilado, sem diferença de velocidade — os tipos somem na compilação.

O ganho é durante o desenvolvimento: o formato de cada etapa é um contrato. Se o tokenizer mudar o que devolve, o parser reclama na hora de escrever, não na mão de quem usa.

Tipo não verifica o que vem de fora. Código fonte escrito pelo usuário é entrada externa, então cada etapa valida o que recebe com `if` comum.

## Decisões

- **Linguagem normal** — sem ser para IA, sem ser de startup. Sintaxe clara e tipos explícitos.
- **Primeiro funcionando, depois bonito** — a v1 mira `const` + `print` de ponta a ponta, mesmo imperfeita.
- **Tudo num compilador só por enquanto** — separar em módulos vem quando o projeto pedir, não antes.
