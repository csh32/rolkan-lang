# Arquitetura da Rolkan

Como o compilador é organizado por dentro, e por quê.
Documentação detalhada em `docs/arquitetura.md` (humano) e
`docs/arquitetura.txt` (agente).

## Visão geral

```
código fonte (.rolk)
    |
    v
[ Tokenizer ]     fatia o texto em tokens
    |  lista de { expr } / { value }
    v
[ Parser ]        monta a árvore do programa
    |  árvore
    v
[ Interpretador ] executa a árvore
```

Cada etapa recebe o resultado da anterior e não conhece as outras.
Dá para testar cada uma sozinha.

## As peças

- **Tokenizer** — lista plana de objetos de um campo só: `{ expr }`
  para palavra-chave e símbolo, `{ value }` para nome e valor. Lista,
  não Map, porque token é sequência e ordem importa.
- **Parser** — lê os tokens e monta a árvore: declaração, função,
  chamada, cada comando um objeto com os pedaços dentro.
- **Interpretador** — executa a árvore de cima para baixo, com erro
  localizado e memória rastreável.

## Linguagens do projeto

- **TypeScript** — o cérebro: tokenizer, parser, checagem e erro claro.
- **C#** — ajudante por agora, pela facilidade de manutenção.
- **C++** — entra quando a placa (ESP32) ou a velocidade chamarem.

## Decisões

- Linguagem normal: sem ser para IA, sem ser de startup.
- Primeiro funcionando, depois bonito: v1 é `const` + `print` de ponta
  a ponta.
- Documentação em duas versões: `.md` para humano, `.txt` para agente.
- Site em `docs/`, visual concentrado em `docs/theme.css`.
