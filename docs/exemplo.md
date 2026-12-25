# Exemplo explicado

O programa de exemplo da Rolkan, passo a passo.
A mesma documentação em texto puro está em [exemplo.txt](exemplo.txt),
para inteligência artificial ler e codar.

## O programa

Arquivo `Program/example.rolk`:

```
const string text = "Você é feliz";
print text
```

Linha por linha:

1. `const` — declara uma constante, um valor que não muda.
2. `string` — o tipo do valor: texto.
3. `text` — o nome da constante.
4. `=` — atribuição: o que vem depois é o valor.
5. `"Você é feliz"` — o texto, entre aspas. Espaço dentro das aspas
   faz parte do texto.
6. `;` — fim da declaração.
7. `print text` — mostra o valor guardado em `text`.

Resultado esperado: `Você é feliz`

## Os tokens

Arquivo `Program/example.json`. O tokenizer fatia o programa assim:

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

Cada item tem um campo só: `{ expr }` para palavra-chave e símbolo,
`{ value }` para nome e valor. O parser lê essa lista e entende:
declaração de constante de texto chamada `text`, depois um `print`
dela. O interpretador executa.

## Experimente

Na página inicial do site tem uma demo viva: escreva código `.rolk`
e veja os tokens nascerem na hora. Troque o nome da constante, o
texto, ou declare um `int`:

```
const int idade = 20;
print idade
```
