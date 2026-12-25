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
    │  Token[]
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

Lê o código fonte e devolve uma lista plana de tokens, na ordem em que aparecem:

```ts
const tokens: Token[] = []
tokens.push({ type: "__Const" })
tokens.push({ type: "__String" })
tokens.push({ type: "__Identifier", value: "text" })
tokens.push({ type: "__Equal" })
```

Token é sequência, então é lista — não Map. Com Map, duas declarações com a mesma chave se apagariam; com lista, cada token é um item e a ordem se mantém.

O tokenizer não entende significado. Ele só fatia: palavra-chave, tipo, nome, símbolo, literal. Quem entende é o parser.

### Limite conhecido da v1

A primeira versão separa por espaço (`split`), então uma string com espaço dentro quebra em pedaços:

```
"Você é feliz"  →  '"Você'  'é'  'feliz";'
```

A correção é ler caractere por caractere: ao encontrar `"`, ler até a próxima `"` como um token só. Fica para depois que o caminho completo funcionar de ponta a ponta.

## 2. Parser

Lê a lista de tokens e monta a árvore do programa. É aqui que `{` e `}` deixam de ser só símbolos e viram "corpo da função", e que `const string text = ...` vira uma declaração com tipo, nome e valor.

```json
{
  "type": "Program",
  "body": [
    {
      "type": "ConstDeclaration",
      "dataType": "string",
      "key": "text",
      "value": { "type": "StringLiteral", "value": "Você é feliz" }
    },
    {
      "type": "Print",
      "value": { "type": "Identifier", "name": "text" }
    }
  ]
}
```

Cada comando é um objeto com `type` dizendo o que ele é, e os pedaços dentro dele são objetos filhos. Função guarda nome, parâmetros e corpo como lista de comandos — o mesmo formato do programa inteiro, aninhado.

## 3. Interpretador

Executa a árvore de cima para baixo: declara a constante, guarda a função, chama, imprime.

Trabalhar com uma forma estruturada no meio (tokens e árvore) tem duas vantagens:

- **Erro localizado** — cada instrução é um passo conhecido, então dá para dizer onde quebrou, em vez de um erro genérico no meio do texto
- **Memória rastreável** — cada valor nasce num passo conhecido e morre quando sai de escopo, então dá para saber quem alocou e quem não liberou

## Por que TypeScript

O compilador é escrito em TypeScript. Em produção roda o JavaScript compilado, sem diferença de velocidade — os tipos somem na compilação.

O ganho é durante o desenvolvimento: o formato do token é um contrato entre as etapas. Se o tokenizer mudar o que devolve, o parser reclama na hora de escrever, não na mão de quem usa.

Tipo não verifica o que vem de fora. Código fonte escrito pelo usuário é entrada externa, então cada etapa valida o que recebe com `if` comum.

## Decisões

- **Linguagem normal** — sem ser para IA, sem ser de startup. Sintaxe clara e tipos explícitos.
- **Primeiro funcionando, depois bonito** — a v1 mira `const` + `print` de ponta a ponta, mesmo imperfeita.
- **Tudo num compilador só por enquanto** — separar em lexer/parser/interpretador como módulos vem quando o projeto pedir, não antes.
