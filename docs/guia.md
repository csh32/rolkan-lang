# Guia da Rolkan

Documentação da linguagem Rolkan, escrita para humano ler.
A mesma documentação em texto puro está em [guia.txt](guia.txt), para inteligência artificial ler e codar.

## O que é

Rolkan é uma linguagem de programação normal, feita à mão.
Sem ser para IA. Sem ser de startup. Só uma linguagem — sintaxe clara,
tipos explícitos e um compilador construído peça por peça em TypeScript.

## Primeiro programa

```
const string text = "Você é feliz";
print text
```

- `const` declara uma constante
- o tipo vem explícito: `string`, `int`, `bool`
- `print` mostra o valor
- arquivos da linguagem usam a extensão `.rolk`

## Como o compilador funciona

Três etapas, cada uma recebendo o resultado da anterior:

1. **Tokenizer** — fatia o código em tokens. Cada item da lista é um
   objeto de um campo só: `{ expr }` para palavra-chave e símbolo,
   `{ value }` para nome e valor.
2. **Parser** — lê os tokens e monta a árvore do programa.
3. **Interpretador** — executa a árvore, sabendo exatamente onde cada
   erro acontece.

Tokens do primeiro programa:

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

## Palavras e símbolos

| Escrito | Token |
|---|---|
| `const` | `__Const` |
| `print` | `__Print` |
| `string` | `__String` |
| `int` | `__Int` |
| `bool` | `__Bool` |
| `=` | `__Equal` |
| `;` | `__Semicolon` |
| `(` | `__OpenParen` |
| `)` | `__CloseParen` |
| `{` | `__OpenBrace` |
| `}` | `__CloseBrace` |

Nome e valor viram `{ value }`. Texto entre aspas é um valor só,
mesmo com espaço dentro.

## Estado atual

- [x] Tokenizer separando `const`, tipos, nomes, `=` e `print`
- [ ] String com espaço como um token só
- [ ] Parser montando a árvore do programa
- [ ] Interpretador executando `const` + `print`
- [ ] Funções

Detalhes de desenho em [ARCHITECTURE.md](../ARCHITECTURE.md).
Recomendações para o futuro em [recomendacoes.md](recomendacoes.md).
