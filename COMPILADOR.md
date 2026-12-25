# Compilador da Rolkan

Como o compilador trabalha, etapa por etapa.
Versão em texto puro para agente: `docs/compilador.txt`.

## Entrada e saída

- Entrada: arquivo `.rolk`, texto puro.
- Saída da v1: o programa executado, com erro claro quando algo quebra.
- Saída futura: bytecode compacto, para um interpretador pequeno rodar
  em qualquer lugar, inclusive numa placa como a ESP32.

## Etapa 1 — Tokenizer

Fatia o código em tokens. Cada item da lista é um objeto de um campo só:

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

Regras:

- Palavra-chave e símbolo viram `{ expr }` com nome interno `__Algo`.
- Nome, número e texto entre aspas viram `{ value }`.
- Texto entre aspas é um valor só, mesmo com espaço dentro.
- Espaço, quebra de linha e tab separam, mas não viram token.
- Caractere desconhecido é erro com posição, nunca loop infinito.

Limite conhecido da v1: a primeira versão separa por espaço e quebra
string com espaço. A correção é ler caractere por caractere.

## Etapa 2 — Parser

Lê a lista de tokens e monta a árvore do programa. Cada comando é um
objeto dizendo o que é, com os pedaços dentro como objetos filhos.
Sequência que não faz sentido vira erro dizendo o que era esperado.

## Etapa 3 — Interpretador

Executa a árvore de cima para baixo: declara a constante, guarda a
função, chama, imprime. Cada instrução é um passo conhecido, então o
erro aponta o lugar exato e a memória é rastreável por escopo.

## Em que linguagem

O compilador é escrito em TypeScript, com C# como ajudante por agora
pela facilidade de manutenção. C++ entra quando a placa ou a velocidade
chamarem. Em produção, TypeScript roda como JavaScript compilado, sem
diferença de velocidade; o ganho dos tipos é no desenvolvimento, como
contrato entre as etapas.
