# Rolkan

Uma linguagem de programação normal, feita à mão.

Sem ser para IA. Sem ser de startup. Só uma linguagem — sintaxe clara,
tipos explícitos e um compilador construído peça por peça.

Site: https://csh32.github.io/rolkan-lang/

## Como ela se parece

```
const string text = "Você é feliz";
print text
```

## Documentação

Para humano, em Markdown interpretado:

- [LANGUAGE.md](LANGUAGE.md) — referência da linguagem: declaração,
  tipos, `print`, palavras e símbolos, e o que ainda não existe
- [COMPILADOR.md](COMPILADOR.md) — as três etapas: tokenizer, parser
  e interpretador
- [ARCHITECTURE.md](ARCHITECTURE.md) — o desenho do projeto e as
  decisões
- [SECURITY.md](SECURITY.md) — segurança do compilador e do repositório
- [FUTURE.md](FUTURE.md) — como a futura sintaxe e o uso devem ser
- [IA.md](IA.md) — como a IA pode utilizar a Rolkan sem precisar codar
- [docs/guia.md](docs/guia.md) — guia de uso
- [docs/arquitetura.md](docs/arquitetura.md) — arquitetura detalhada
- [docs/exemplo.md](docs/exemplo.md) — exemplo explicado linha por linha
- [docs/recomendacoes.md](docs/recomendacoes.md) — recomendações para
  o futuro

Para agente de IA, em texto puro:

- [AGENTS.md](AGENTS.md) — regras do repositório para agentes
- [docs/guia.txt](docs/guia.txt)
- [docs/arquitetura.txt](docs/arquitetura.txt)
- [docs/exemplo.txt](docs/exemplo.txt)
- [docs/recomendacoes.txt](docs/recomendacoes.txt)
- [docs/linguagem.txt](docs/linguagem.txt)
- [docs/compilador.txt](docs/compilador.txt)
- [docs/seguranca.txt](docs/seguranca.txt)
- [docs/futuro.txt](docs/futuro.txt)
- [docs/ia.txt](docs/ia.txt)

## Estado atual

Em construção. A v1 mira o caminho completo de ponta a ponta:

- [x] Tokenizer separando `const`, tipos, nomes, `=` e `print`
- [ ] String com espaço como um token só
- [ ] Parser montando a árvore do programa
- [ ] Interpretador executando `const` + `print`
- [ ] Funções

Imperfeito por enquanto, e tudo bem: primeiro funcionando, depois bonito.
