# Futuro da Rolkan

Como a sintaxe e o uso da Rolkan devem ser quando ela crescer.
Isto é desenho, não promessa: nada aqui existe ainda. O que existe
está em [LANGUAGE.md](LANGUAGE.md). Versão em texto puro para agente:
`docs/futuro.txt`.

## Princípios que não mudam

- Tipo explícito sempre. Nada de adivinhar o que a variável guarda.
- Sintaxe clara para humano ler em voz alta e entender.
- Erro localizado: o compilador diz onde quebrou e o que esperava.
- Estrutura de tokens `{ expr }` / `{ value }`, um campo por objeto.
- Primeiro funcionando, depois bonito. Recurso novo só depois da v1.

## Variável que muda

Hoje só existe `const`. O futuro traz `let` para o que muda:

```
let int contador = 0;
contador = contador + 1;
print contador
```

`const` continua sendo o padrão recomendado: muda só quem precisa mudar.

## Operações

Conta e comparação com tipo conferido antes de executar:

```
const int preco = 10;
const int total = preco * 3;
print total
```

Somar texto com número é erro de tipo, apontado no lugar exato —
nunca resultado estranho em silêncio.

## Condição

```
const int idade = 20;

if idade >= 18 {
    print "maior de idade"
} else {
    print "menor de idade"
}
```

Sem parênteses obrigatórios na condição. Bloco sempre com `{ }`.

## Repetição

```
let int i = 0;

while i < 3 {
    print i
    i = i + 1;
}
```

## Função

Parâmetro com tipo, retorno com tipo, chamada pelo nome:

```
function saudar(string quem): string {
    return "Ola, " + quem
}

const string mensagem = saudar("Biel");
print mensagem
```

Função que não devolve nada não declara retorno:

```
function avisar(string texto) {
    print texto
}

avisar("comecou")
```

## Lista

```
const list<string> nomes = ["Ana", "Biel", "Caio"];
print nomes[1]
```

Tipo da lista diz o tipo de dentro: `list<string>`, `list<int>`.

## Módulo

Um arquivo `.rolk` usa outro pelo nome, sem caminho gigante:

```
import "saudacao"

print saudar("Biel")
```

## Biblioteca padrão pequena

Só o essencial, com nome claro:

```
const string nome = texto.maiusculo("biel");
const int tamanho = texto.tamanho(nome);
print nome
print tamanho
```

Texto, número, arquivo e tempo. Nada de biblioteca gigante que ninguém
conhece inteira.

## Programa completo do futuro

Juntando tudo, um programa Rolkan maduro se parece com isto:

```
function dobro(int numero): int {
    return numero * 2
}

const list<int> valores = [1, 2, 3];
let int soma = 0;
let int i = 0;

while i < 3 {
    soma = soma + dobro(valores[i]);
    i = i + 1;
}

if soma > 10 {
    print "passou de dez"
}

print soma
```

## Uso no dia a dia

- **Script pequeno**: um arquivo `.rolk`, roda direto, sem projeto.
- **Programa maior**: vários arquivos com `import`, um `main.rolk`
  como entrada.
- **Na placa**: o compilador gera bytecode compacto e um interpretador
  pequeno executa na ESP32. Cérebro fora, placa executando.
- **Com agente de IA**: a documentação `.txt` e o `AGENTS.md` dizem as
  regras; o agente escreve Rolkan respeitando o desenho, e o humano
  continua lendo e mandando.

## Ordem de chegada

1. `let` e operações
2. `if` / `else` e `while`
3. Função com retorno
4. Lista
5. Módulo com `import`
6. Biblioteca padrão pequena
7. Bytecode para placa

Cada passo só entra quando o anterior estiver funcionando e testado.
