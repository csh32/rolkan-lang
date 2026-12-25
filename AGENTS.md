# AGENTS.md — Rolkan

Instruções para agentes de IA trabalhando neste repositório.
A documentação completa em texto puro está em `docs/guia.txt` e
`docs/recomendacoes.txt`. Leia as duas antes de codar.

## O projeto

Rolkan é uma linguagem de programação normal, feita à mão, em TypeScript.
Sem ser para IA. Sem ser de startup. Sintaxe clara, tipos explícitos.

Programa de exemplo (`Program/example.rolk`):

```
const string text = "Você é feliz";
print text
```

## Estrutura do repositório

- `Program/` — programas de exemplo `.rolk` e os tokens em `.json`
- `docs/` — site e documentação
  - `docs/index.html` + `docs/theme.css` — site (visual só no theme.css)
  - `docs/guia.md` / `docs/recomendacoes.md` — documentação para humano
  - `docs/guia.txt` / `docs/recomendacoes.txt` — a mesma documentação
    em texto puro, para agente ler e codar
- `README.md` — apresentação
- `ARCHITECTURE.md` — desenho do compilador

## Regras

1. **Estrutura de tokens é identidade do desenho**: lista de objetos de
   um campo só — `{ expr }` para palavra-chave e símbolo, `{ value }`
   para nome e valor. Nunca junte os dois campos num objeto.
2. **Não invente sintaxe**. Se não está no guia, a linguagem não tem.
   Palavras atuais: `const`, `print`, `string`, `int`, `bool`.
   Símbolos atuais: `=`, `;`, `(`, `)`, `{`, `}`.
3. **Primeiro funcionando, depois bonito**. A v1 fecha com `const` +
   `print` de ponta a ponta antes de qualquer recurso novo.
4. **Documentação em duas versões**: mudou a linguagem, atualize o
   `.md` para humano e o `.txt` para agente na mesma mudança.
5. **Site sem emoji e sem hype**: fundo branco meio amarelado, fonte
   limpa, botões em vermelho escuro com borda de 4px. Visual só no
   `docs/theme.css`.
6. **O dono conduz**. Quem decide o desenho é o Biel. Agente revisa,
   testa e propõe — não toma o projeto da mão dele.

## Estado atual

- [x] Tokenizer separando `const`, tipos, nomes, `=` e `print`
- [ ] String com espaço como um token só
- [ ] Parser montando a árvore do programa
- [ ] Interpretador executando `const` + `print`
- [ ] Funções
