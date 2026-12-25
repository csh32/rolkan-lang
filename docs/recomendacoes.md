# Recomendações para o futuro

Para onde a Rolkan pode ir, na ordem que faz sentido.
A mesma documentação em texto puro está em [recomendacoes.txt](recomendacoes.txt).

## Curto prazo — fechar a v1

1. **String com espaço como um token só** — trocar o `split` por leitura
   caractere por caractere: ao encontrar `"`, ler até a próxima `"`.
2. **Parser** — transformar a lista de `{ expr }` / `{ value }` na árvore
   do programa, com erro claro quando a sequência não faz sentido.
3. **Interpretador** — executar `const` + `print` de ponta a ponta.
   Essa é a linha de chegada da v1.
4. **Erro com posição** — cada token guardar onde nasceu no código
   (linha e coluna), para o erro apontar o lugar exato.

## Médio prazo — a linguagem cresce

5. **Funções** — declaração, parâmetros com tipo, chamada e retorno.
6. **Variável mutável** — algo como `let`, para o que muda.
7. **Condições e repetição** — `if`, `else`, `while`, com bloco `{ }`.
8. **Operações** — soma, comparação e concatenação de texto, com tipo
   conferido antes de executar.
9. **Testes do compilador** — casos fixos de entrada e saída para cada
   etapa, rodando a cada mudança.

## Longo prazo — quando a base estiver firme

10. **Módulos** — um arquivo `.rolk` importar outro.
11. **Biblioteca padrão pequena** — texto, número, arquivo e tempo,
    só o essencial.
12. **Bytecode** — compilar a árvore para uma forma compacta que um
    interpretador pequeno executa em qualquer lugar, inclusive numa
    placa como a ESP32.
13. **Editor** — destaque de sintaxe para `.rolk` nos editores comuns.

## O que não fazer

- Não virar linguagem "para IA" nem seguir hype: a Rolkan é normal,
  feita para humano escrever e humano ler.
- Não adicionar recurso antes da v1 fechar. Primeiro funcionando,
  depois bonito.
- Não quebrar a estrutura de tokens sem motivo forte: `{ expr }` e
  `{ value }`, um campo por objeto, é a identidade do desenho.
