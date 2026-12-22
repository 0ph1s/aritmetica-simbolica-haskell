# Aritmética Simbólica em Haskell

Soma de números decimais feita **apenas com símbolos**: os dígitos são tratados como caracteres e nunca são convertidos para `Int` ou `Integer`. O resultado de cada par de dígitos vem de uma tabela de regras escrita à mão, e o "vai-um" é o estado de uma máquina.

Projeto acadêmico desenvolvido a partir de desafios propostos pelo professor João Paulo.

> **Status atual:** a **soma** está implementada. Subtração, multiplicação e divisão são próximos passos.

## A ideia

É a conta de somar feita no papel:

1. Alinhe os números pela direita.
2. Some uma coluna de cada vez, começando pelas unidades.
3. Anote um dígito e, se passar de 9, leve um para a coluna seguinte.
4. Se sobrar um no final, escreva-o à esquerda.

A diferença é que o computador não "soma": ele só consulta, para cada combinação `(dígito, dígito, vai-um)`, qual dígito escrever e qual é o novo vai-um. Como os números são texto, o tamanho deles é limitado apenas pela memória.

## Máquina de estados

O algoritmo é uma **Máquina de Mealy**: a saída de cada passo depende do estado atual e da entrada.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> SemVaiUm
    SemVaiUm --> SemVaiUm : (1) d1+d2 < 10 / d1+d2
    SemVaiUm --> ComVaiUm : (2) d1+d2 ≥ 10 / d1+d2−10
    ComVaiUm --> ComVaiUm : (3) d1+d2+1 ≥ 10 / d1+d2+1−10
    ComVaiUm --> SemVaiUm : (4) d1+d2+1 < 10 / d1+d2+1
    SemVaiUm --> [*] : fim da entrada / nada
    ComVaiUm --> [*] : fim da entrada / 1
```

Cada seta é lida como `condição / dígito emitido`. As fórmulas descrevem o comportamento; no código, cada resultado está escrito na tabela.

| Elemento | No projeto |
| --- | --- |
| Estados | `SemVaiUm` (inicial) e `ComVaiUm` |
| Alfabeto de entrada | pares de dígitos da mesma coluna |
| Alfabeto de saída | dígitos de `0` a `9` |
| Transição e saída | tabela `sd` (ou `transicaoMealy` no protótipo) |

### Exemplo: 478 + 56

| Coluna | Estado | Entrada | Escreve | Próximo estado |
| --- | --- | --- | --- | --- |
| unidades | `SemVaiUm` | (8, 6) | 4 | `ComVaiUm` |
| dezenas | `ComVaiUm` | (7, 5) | 3 | `ComVaiUm` |
| centenas | `ComVaiUm` | (4, 0) | 5 | `SemVaiUm` |
| fim | `SemVaiUm` | | nada | |

Os dígitos saem da direita para a esquerda (4, 3, 5); invertendo, o resultado é **534**.

## Implementação principal

Arquivo: [`SomaSimbolicaFormal/somaSimbolica.hs`](SomaSimbolicaFormal/somaSimbolica.hs)

| Função | Responsabilidade |
| --- | --- |
| `sd` | Tabela: recebe dois dígitos e o vai-um (`'0'` ou `'1'`) e devolve o dígito e o novo vai-um. |
| `sa` | Percorre recursivamente as duas sequências, carregando o vai-um. Dígito ausente vale `'0'`. |
| `s` | Soma duas strings: inverte as entradas, chama `sa` e inverte o resultado. |
| `sl` | Soma uma lista de strings com `foldl1 s`. Lista vazia resulta em `"0"`. |

A tabela só precisa listar cada par uma vez: a última equação, `sd a b v = sd b a v`, aproveita que a soma é comutativa.

## Protótipo com estruturas funcionais

Arquivo: [`SomaSimbolicaFormal/AbordagemAvançada/Prototipo.hs`](SomaSimbolicaFormal/AbordagemAvançada/Prototipo.hs)

Refaz a mesma máquina com mais garantias de tipo:

- **Tipos algébricos:** `Digito` (`D0` a `D9`) e `VaiUm` substituem os caracteres, que só aparecem na entrada e na saída.
- **Máquina de Mealy explícita:** `transicaoMealy` recebe o par de dígitos e o estado e devolve o dígito e o novo estado.
- **State Monad própria:** `ST`, com instâncias de `Functor`, `Applicative` e `Monad`, transporta o vai-um entre os passos.
- **Composição de Kleisli:** `kleisliComp` mostra como compor dois passos monádicos.
- **Interface:** `somaDois` e `somaLista`.

A teoria está em [`docTecnica.pdf`](SomaSimbolicaFormal/AbordagemAvançada/docTecnica.pdf).

## Como executar

É preciso ter o [GHC](https://www.haskell.org/ghc/). Não há bibliotecas externas. Na raiz do repositório:

```bash
ghci SomaSimbolicaFormal/somaSimbolica.hs
```

```haskell
s "478" "56"          -- "534"
s "999" "1"           -- "1000"
sl ["10", "20", "3"]  -- "33"
```

Para o protótipo:

```bash
ghci SomaSimbolicaFormal/AbordagemAvançada/Prototipo.hs
```

```haskell
somaDois "478" "56"          -- "534"
somaLista ["10", "20", "3"]  -- "33"
```

## Limitações

- Só há soma, de números inteiros sem sinal.
- As entradas não são validadas. Com um caractere que não é dígito, `s` entra em laço sem fim e `somaDois` encerra com erro.
- Zeros à esquerda são mantidos (`s "007" "1"` resulta em `"008"`).

## Próximos passos

- [x] Soma simbólica
- [ ] Subtração simbólica
- [ ] Multiplicação simbólica
- [ ] Divisão simbólica
- [ ] Testes automatizados
- [ ] Validação de entradas

## Estrutura do repositório

```text
aritmetica-simbolica-haskell/
├── README.md
└── SomaSimbolicaFormal/
    ├── somaSimbolica.hs       # Implementação principal
    ├── AbordagemAvançada/
    │   ├── Prototipo.hs       # Máquina de Mealy com State Monad
    │   └── docTecnica.pdf     # Formalização teórica
    └── docs/                  # Documentação, apresentação e áudio explicativo
```

## Referências

- Graham Hutton, *Programming in Haskell*.
- Bartosz Milewski, *Category Theory for Programmers*.
- Philip Wadler, *Comprehending Monads*.
- Alexandre Garcia de Oliveira, *Haskell: uma introdução à programação funcional*.
- Robert L. Bocchino Jr., *Monads, Categories, and Computation*.
- Marvin Jah, *Monads and their Applications in Haskell*.
- *Applied Category Theory: Monads and Haskell*.
- *Composable Representable* (série Crème de la Crem).
- *A Survey of Automated Techniques for Formal Software Verification*.
- *Máquinas de estados finitos em linguagens de programação funcional pura*.
- *Maximal-Munch Tokenization*.
- *Neuro-Symbolic Proof Generation for Scaling*.

## Contexto acadêmico

Projeto relacionado a desafios não triviais propostos pelo professor João Paulo.
