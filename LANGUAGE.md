# A linguagem Rolkan

Referência da linguagem: o que existe, como se escreve e o que ainda
não existe. Versão em texto puro para agente: `docs/linguagem.txt`.
Guia de uso em `docs/guia.md`.

## Programa mínimo

```
const string text = "Você é feliz";
print text
```

Arquivos usam a extensão `.rolk`.

## Declaração

```
const <tipo> <nome> = <valor>;
```

- `const` declara uma constante: o valor não muda depois.
- O tipo é explícito e obrigatório.
- O nome segue a regra: letra ou `_` no início, depois letra, número
  ou `_`.

## Tipos

| Tipo | O que guarda | Exemplo |
|---|---|---|
| `string` | texto entre aspas | `"Você é feliz"` |
| `int` | número inteiro | `20` |
| `bool` | verdadeiro ou falso | `true` / `false` |

## Mostrar valor

```
print <nome>
```

`print` mostra o valor guardado na constante.

## Palavras e símbolos

| Escrito | Token interno |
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

Nome e valor não têm token próprio: viram `{ value }` na lista.

## O que ainda não existe

Não invente sintaxe. Ainda não há: variável mutável, função, condição,
repetição, operação matemática, módulo nem biblioteca padrão. A ordem
de chegada está em `docs/recomendacoes.md`. A v1 fecha com `const` +
`print` de ponta a ponta.
