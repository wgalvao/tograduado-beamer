# Template LaTeX — Projeto TO Graduado / UNITINS

Tema Beamer que reproduz o arquivo **"Base de slides do Projeto TO Graduado - Azul.pptx"**
em LaTeX, com a estrutura de **agenda** e **telas de transição entre tópicos**
inspirada no [UFGTeX-Presentation](https://github.com/deuslirio/UFGTeX-Presentation).

Motor alvo: **pdfLaTeX** (roda em qualquer TeX Live / MiKTeX / Overleaf, sem fontes do sistema).

---

## Estrutura de arquivos

```
.
├── beamerthemeTOgraduado.sty   # o tema
├── apresentacao.tex            # modelo de aula pronto para editar
├── apresentacao.pdf            # demonstração compilada
└── lib/
    ├── backgrounds/
    │   ├── fundo-capa.jpg      # foto da capa (extraída do .pptx)
    │   └── fundo-conteudo.png  # fundo claro: pontos + marca d'água + logo UNITINS
    └── logos/
        ├── tograduado-branco.png
        └── unitins-cor.png
```

## Como compilar

```bash
pdflatex apresentacao.tex && pdflatex apresentacao.tex
```

A segunda passada é necessária: as telas de seção e a agenda usam
`remember picture` do TikZ. No Overleaf, basta enviar a pasta inteira e
selecionar **pdfLaTeX** nas configurações do projeto.

---

## Uso básico

```latex
\documentclass[aspectratio=169, 11pt, t]{beamer}
\usepackage[utf8]{inputenc}
\usepackage[brazil]{babel}
\usetheme{TOgraduado}
\telasdesecao          % gera uma tela de transição a cada \section

% A capa reúne tudo em um slide só:
\title{Estruturas de Dados}                                 % disciplina
\subtitle{Aula 04 --- Listas encadeadas}                    % tema da aula
\author{Prof. Fulano de Tal}                                % professor(a)
\institute{Tecnologia em Análise e Desenvolvimento de Sistemas}  % curso
\date{2026}

\begin{document}
\framecapa
\frameagenda

\section{Introdução}
\begin{frame}{Insira o título aqui}
  Insira aqui o seu texto, figuras, etc.
\end{frame}

\frameencerramento
\end{document}
```

### Opções do tema

| Opção | Padrão | Efeito |
|---|---|---|
| `libdir=<pasta>` | `lib` | Caminho da pasta com `backgrounds/` e `logos/` |
| `numerarslides=false` | ligado | Remove a numeração do rodapé |
| `secaocolorida=false` | ligado | Usa sempre azul nas seções (em vez da cor cíclica) |

```latex
\usetheme[libdir=recursos, numerarslides=false]{TOgraduado}
```

---

## Quadros prontos

| Comando | O que gera |
|---|---|
| `\framecapa` | Capa: foto em sangria, logomarca e identificação completa da aula |
| `\frameagenda[Título]` | Sumário numerado e colorido |
| `\frameagendaatual[Título]` | Sumário com a seção corrente destacada |
| `\frameencerramento[Texto]` | "BONS ESTUDOS!" |

A capa monta a identificação a partir dos comandos padrão do Beamer:

| Comando | Papel na capa |
|---|---|
| `\title` | Disciplina (linha principal) |
| `\subtitle` | Tema da aula |
| `\author` | Professor(a) |
| `\institute` | Curso |
| `\date` | Semestre / ano |

Se algum deles não for definido, a linha correspondente simplesmente não aparece.

### Quadros opcionais (fidelidade ao .pptx)

O PowerPoint original gastava três slides no que a capa agora resolve em um:
capa, "CURSO SUPERIOR DE TECNOLOGIA EM …" e Disciplina/Tema/Professor(a).
Se você precisar reproduzir essa sequência, os dois quadros continuam
disponíveis — mas o padrão é não usá-los:

```latex
\framecurso{Análise e Desenvolvimento de Sistemas}
\frameaula{Estruturas de Dados}{Listas encadeadas}{Fulano de Tal}
```

## Layouts

Trocam o fundo do slide a partir do ponto em que são chamados —
valem para todos os quadros seguintes, até a próxima chamada.

```latex
\setLayout{conteudo}   % padrão: marca d'água + logo UNITINS
\setLayout{limpo}      % branco total, só os três pontos (figuras e código)
\setLayout{escuro}     % azul-marinho cheio, texto branco (pausa visual)
\setLayout{capa}       % foto em sangria
\setLayout{secao}      % usado internamente pelas telas de transição
```

Após um `\setLayout{escuro}` ou `\setLayout{limpo}`, volte com
`\setLayout{conteudo}`. As telas de seção geradas por `\telasdesecao`
já restauram o layout de conteúdo sozinhas.

## Telas de transição entre tópicos

`\telasdesecao` no preâmbulo insere automaticamente, antes de cada `\section`,
uma tela azul-marinho em sangria com o número da seção, uma barra colorida e o
título. A cor gira entre azul, laranja, verde-água e ouro — e é a **mesma cor**
do círculo daquela seção na agenda, o que dá ao aluno uma pista visual de onde
ele está na aula.

Para inserir uma tela avulsa, sem passar por `\section`, chame `\TOGsectionframe`.

## Elementos de conteúdo

```latex
\begin{block}{Definição} ... \end{block}          % barra azul
\begin{alertblock}{Atenção} ... \end{alertblock}  % barra ouro
\begin{exampleblock}{Exemplo} ... \end{exampleblock} % barra verde-água

\destaque{termo importante}          % negrito em ouro
\dado{$O(1)$}{custo de inserção}     % número grande + legenda (use em coluna)
\citacao{texto da citação}{Autor}    % citação com barra laranja
\logounitins[2cm] \logotograduado[4cm]
```

Quadros com `lstlisting`, `verbatim` ou `minted` precisam da opção `fragile`:

```latex
\begin{frame}[fragile]{Código}
```

## Paleta

| Cor | Hex | Uso |
|---|---|---|
| `TOGazul` | `#102749` | Títulos e texto principal |
| `TOGciano` | `#216FB1` | Marcadores, estrutura, primeira cor de seção |
| `TOGlaranja` | `#EEA22D` | Detalhes, segundo nível |
| `TOGverde` | `#6FD0C6` | Detalhes, subtítulo da capa |
| `TOGouro` | `#D08D00` | `\destaque`, texto alertado |
| `TOGcinza` | `#6E7A8A` | Texto secundário, legendas |
| `TOGcapa` | `#001B34` | Fundo da capa |

Todas estão disponíveis como cores do `xcolor`: `\textcolor{TOGciano}{...}`.

---

## Notas de fidelidade ao .pptx

- Proporção 16:9 (16 cm × 9 cm), margens laterais de 1,1 cm e título do quadro
  a ~1,25 cm do topo — as mesmas medidas do arquivo original.
- A abertura foi condensada: os três primeiros slides do `.pptx` (capa, curso e
  identificação da aula) repetiam a mesma informação e viraram uma capa única,
  no espírito do UFGTeX. Os quadros originais seguem disponíveis como opcionais.
- Arial é substituída por **Helvetica** (`helvet`, escala 0,92), métrica
  praticamente idêntica e disponível em qualquer instalação TeX.
- Os fundos e logos foram extraídos das mídias embutidas no `.pptx`
  (`ppt/media/`) e recompostos na mesma posição definida pelo slide mestre.
- Os três pontos (azul, laranja, verde-água), a marca d'água do canto inferior
  direito e a logo UNITINS no topo fazem parte da imagem de fundo, exatamente
  como no PowerPoint.

## Limitações conhecidas

- Nos slides `escuro` e `secao`, os `block` continuam com fundo cinza-claro;
  se precisar de blocos nesse layout, prefira texto simples ou redefina
  `\tcbset{TOGbloco/.style={...}}` localmente.
- O tema redefine `block`, `alertblock` e `exampleblock` via `tcolorbox`;
  carregue o `tcolorbox` com outras bibliotecas *depois* do `\usetheme` se
  precisar de recursos adicionais.
