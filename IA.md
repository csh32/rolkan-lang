# Rolkan e inteligência artificial

Como uma IA pode utilizar a Rolkan sem precisar codar — e sem tomar o
comando de quem programa. Versão em texto puro para agente:
`docs/ia.txt`.

## A ideia

A Rolkan é uma linguagem normal, feita para humano escrever e humano
ler. Ela não foi desenhada para IA. Mas o desenho dela — tokens
estruturados, tipos explícitos, erro localizado — faz com que uma IA
consiga trabalhar com ela de forma confiável, sem precisar escrever o
programa inteiro no lugar da pessoa.

A IA ajuda em volta do código. Quem codar é o humano.

## O que a IA pode fazer sem codar

### 1. Ler o programa como estrutura, não como texto solto

O tokenizer entrega a lista de `{ expr }` / `{ value }`. A IA lê essa
lista e sabe exatamente o que cada pedaço é, sem adivinhar sintaxe:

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

Com isso ela explica o programa, resume o que ele faz e aponta onde
está cada declaração — lendo, não escrevendo.

### 2. Explicar erro no lugar exato

Cada instrução é um passo conhecido. Quando o compilador recusa algo, a
IA recebe o erro com posição e traduz para linguagem simples: o que
quebrou, onde, e o que era esperado. A correção quem digita é a pessoa.

### 3. Revisar sem reescrever

A IA lê os tokens e a árvore e aponta problema: tipo trocado, nome que
não existe, constante usada antes de declarar. Ela comenta e sugere;
não substitui o arquivo da pessoa por uma versão dela.

### 4. Gerar os tokens, não o programa

Quando a pessoa descreve o que quer, a IA pode montar a lista de
tokens estruturada e mostrar antes. A pessoa confere a estrutura,
aprova, e só então aquilo vira código `.rolk`. Estrutura conferida por
humano, não código colado sem ler.

### 5. Testar quebrando

A IA monta casos de teste: entrada vazia, string com espaço, nome
inválido, caractere desconhecido. Ela tenta quebrar o compilador para
a pessoa consertar. Testar não é codar no lugar.

### 6. Documentar junto

A documentação existe em `.md` para humano e `.txt` para agente. A IA
lê o `.txt`, entende as regras e ajuda a manter os dois lados em dia —
sempre com a pessoa aprovando o que entra.

## As regras

1. **Quem codar é o humano.** A IA lê, explica, revisa, testa e
   documenta. Não toma o projeto da mão do dono.
2. **Nada de sintaxe inventada.** Se não está em `LANGUAGE.md`, a
   linguagem não tem. Sintaxe do `FUTURE.md` é desenho, não código.
3. **Estrutura intocável.** Tokens são lista de objetos de um campo só:
   `{ expr }` ou `{ value }`. Nunca juntar os dois.
4. **Sugestão não é ordem.** A IA propõe; a pessoa decide. Recusa é
   resposta final, sem insistência.
5. **Sem hype.** Nada de vender a Rolkan como linguagem "para IA" ou
   "pós-IA". Ela é normal, e é isso que a faz boa também para IA ler.

## Por que funciona

Linguagem feita para humano ler bem é, sem querer, linguagem que IA lê
bem: tipo escrito não precisa ser adivinhado, token rotulado não
precisa ser interpretado, erro localizado não precisa ser caçado.

A Rolkan não precisa mirar na IA para a IA conseguir ajudar. Basta ser
clara para gente.
