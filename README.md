# Rolkan

Uma linguagem de programação normal, feita à mão.

Sem ser para IA. Sem ser de startup. Só uma linguagem — sintaxe clara, tipos explícitos e um compilador que eu mesmo estou construindo, peça por peça.

## Como ela se parece

```
const string text = "Você é feliz";
print text
```

- `const` declara uma constante
- o tipo vem explícito: `string`, `int`, `bool`
- `print` mostra o valor

## Como funciona por dentro

O compilador é escrito em TypeScript e trabalha em etapas:

1. **Tokenizer** — lê o código e fatia em tokens. Cada item da lista é um objeto com um campo só: `{ expr }` para palavra-chave e símbolo, `{ value }` para nome e valor:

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

2. **Parser** — lê os tokens e monta a árvore do programa
3. **Interpretador** — executa a árvore, sabendo exatamente onde cada erro acontece

Trabalhar com tokens estruturados deixa o erro fácil de localizar e a memória fácil de rastrear: cada valor nasce num passo conhecido.

Detalhes em [ARCHITECTURE.md](ARCHITECTURE.md).

## Estado atual

Em construção. A v1 mira o caminho completo de ponta a ponta:

- [x] Tokenizer separando `const`, tipos, nomes, `=` e `print`
- [ ] String com espaço como um token só
- [ ] Parser montando a árvore do programa
- [ ] Interpretador executando `const` + `print`
- [ ] Funções

Imperfeito por enquanto, e tudo bem: primeiro funcionando, depois bonito.
