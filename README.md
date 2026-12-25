# Rolkan

Uma linguagem **normal**, feita à mão, para humano escrever e humano ler.

Sem ser para IA. Sem ser de startup. Só uma linguagem — com um compilador
construído peça por peça.

Site: https://csh32.github.io/rolkan-lang/

## Como ela é

```text
const string text = "Você é feliz";
print text
```

O tipo vem escrito, a constante se declara, o `print` mostra. Nada
escondido, nada adivinhado.

```text
const string nome = "Biel";
const int idade = 20;
const bool programador = true;

print nome
print idade
print programador
```

Três tipos: `string`, `int` e `bool`. Cada comando fecha com `;`, cada
bloco com `{ }`.

## Por que Rolkan

**Tipos explícitos.** O tipo vem escrito na declaração. Nada muda de
tipo escondido, nada é inferido por trás.

**Tokens estruturados.** Por baixo, o programa vira uma lista de
objetos de um campo só — `{ expr }` para palavra-chave e símbolo,
`{ value }` para nome e valor:

```json
[
  { "expr": "__Const" },
  { "expr": "__String" },
  { "value": "text" },
  { "expr": "__Equal" },
  { "value": "Você é feliz" },
  { "expr": "__Semicolon" },
  { "expr": "__Print" },
  { "value": "text" }
]
```

Quem lê a lista entende sem manual — humano ou máquina.

**Erro localizado.** Cada instrução é um passo conhecido. Quando
quebra, o erro aponta o lugar exato, não três linhas depois.

**Memória previsível.** Valor nasce num passo conhecido e morre no fim
do bloco. O programa gasta a memória que promete, nem um byte a mais.
Cabe num microcontrolador, e continua cabendo depois de mil horas
rodando.

**Pequena de verdade.** Um programa inteiro compilado em tokens pesa
centenas de bytes. Compilar é trabalho de uma vez; rodar é leve sempre.

## Como o compilador é construído

Três etapas separadas, cada uma testável sozinha:

1. **Tokenizer** — texto vira lista de `{ expr }` / `{ value }`
2. **Parser** — tokens viram árvore, comando por comando, fechando no `;`
3. **Interpretador** — a árvore executa, com erro localizado e memória
   rastreável

TypeScript no cérebro, C# ajudante por agora pela facilidade de
manutenção, C++ quando a placa ou a velocidade chamarem.

## Estado atual

- [x] Tokenizer separando `const`, tipos, nomes, `=` e `print`
- [ ] String com espaço como um token só
- [ ] Parser montando a árvore
- [ ] Interpretador executando `const` + `print`
- [ ] Funções

Primeiro funcionando, depois bonito. A v1 fecha quando `const` +
`print` rodar de ponta a ponta.

## A ideia

Num mundo onde a IA escreve cada vez mais código, o humano ainda
precisa ler o que foi escrito — e entender sem adivinhar. A Rolkan é
feita para isso.

A IA pode ajudar em volta: ler a estrutura, explicar o erro, revisar,
testar quebrando. Mas quem codar é o humano.

Isso é a Rolkan — e nada além disso.
