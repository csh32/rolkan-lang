# Segurança da Rolkan

Como a Rolkan trata segurança — do código de quem usa a linguagem e do
repositório. Versão em texto puro para agente: `docs/seguranca.txt`.

## Princípios

1. **Código fonte é entrada externa.** O compilador nunca confia no que
   recebe: cada etapa valida o que chegou antes de usar. Tipo em
   TypeScript não verifica dado de fora; a validação é com `if` comum.
2. **Erro claro, nunca silêncio.** Entrada inválida vira erro dizendo
   onde quebrou. Nada de travar em loop, nada de aceitar calado.
3. **Sem execução escondida.** A linguagem só faz o que o programa
   escreve. Nada de rede, arquivo ou sistema sem o programa pedir
   explicitamente — e quando esses recursos existirem, serão pedidos
   de forma visível no código.
4. **Memória rastreável.** Cada valor nasce num passo conhecido e morre
   quando sai de escopo. Vazamento tem que ser achável, não mistério.

## No compilador

- O tokenizer sempre avança: nenhum caractere pode prender o loop.
  Caractere desconhecido é erro com posição, não travamento.
- String sem fechar aspas é erro, não leitura até o fim do arquivo.
- Nome de variável segue regra fixa: letra ou `_` no início, depois
  letra, número ou `_`. O resto é recusado.
- Tamanho de entrada tem limite razoável; programa gigante não pode
  derrubar o compilador sem mensagem.

## No repositório

- Nenhum segredo no GitHub: sem token, senha, `.env` ou chave, em
  nenhum arquivo, em nenhum commit.
- Dependência nova só com motivo claro. Pouca dependência, menos
  superfície de ataque.
- Quem contribui segue o `AGENTS.md`: estrutura de tokens intocável,
  nada de sintaxe inventada, documentação `.md` e `.txt` juntas.

## Achou um problema de segurança?

Não abra issue pública com o detalhe explorável. Fale direto com o dono
do repositório, descreva o problema e como reproduzir. Correção vem
antes de divulgação.
