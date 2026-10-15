# Organização de projetos científicos no GitHub

**Laboratório de Imunoinflamação | UNICAMP**

## 1. Introdução

O GitHub é uma plataforma utilizada para armazenar, organizar, documentar e compartilhar códigos e materiais computacionais associados a projetos científicos.

No Laboratório de Imunoinflamação, utilizamos o GitHub principalmente para **disponibilizar os scripts e a documentação das análises computacionais associadas às nossas publicações científicas**.

O objetivo é facilitar o acesso aos métodos utilizados, promover a transparência e contribuir para a **reprodutibilidade científica**.

> **Importante:** não é necessário utilizar o GitHub durante todo o desenvolvimento da pesquisa. Este guia foi elaborado principalmente para pesquisadores que desejam organizar e disponibilizar seus códigos **ao final do projeto, quando estiverem preparando ou concluindo uma publicação**.

Não é necessário ter experiência com programação ou linha de comando para seguir estas orientações.

---

## 2. O que são Git, GitHub e repositórios?

Antes de começar, é importante compreender alguns conceitos.

- **Git:** ferramenta que registra as alterações realizadas em arquivos ao longo do tempo, permitindo recuperar versões anteriores.
- **GitHub:** plataforma online que permite armazenar e compartilhar projetos que utilizam Git.
- **Repositório (repository):** espaço que reúne os arquivos de um projeto, sua documentação e seu histórico de versões.
- **README:** arquivo de apresentação do projeto, exibido automaticamente pelo GitHub.

### Como funciona na prática?

Imagine que você concluiu as análises de um artigo científico e possui:

- Scripts Python ou R;
- Notebooks Jupyter;
- Figuras e tabelas;
- Informações sobre as amostras;
- Documentação dos métodos utilizados.

Você pode organizar esses materiais em uma pasta e disponibilizá-los em um repositório no GitHub.

Assim, outros pesquisadores poderão acessar o código, compreender como as análises foram realizadas e, quando possível, reproduzir os resultados.

**O GitHub não é um substituto para o armazenamento de dados brutos.** Arquivos de sequenciamento e outros dados volumosos devem ser armazenados em locais apropriados.

---

## 3. Como organizar um projeto?

### Um repositório por projeto ou publicação

Recomendamos criar um repositório para cada projeto científico ou publicação.

Utilize nomes curtos, descritivos e facilmente identificáveis.

Exemplos:

- `scRNA-seq_Neutrophils_Ffar2`
- `scRNA-seq_IEC_Hcar2`
- `RNA-seq_Inflammation`
- `Metagenomics_GutMicrobiota`

Não se deve necessário criar um repositório separado para cada script ou notebook. Arquivos relacionados ao mesmo estudo devem ser organizados dentro do mesmo repositório.

### Estrutura de pastas recomendada

```text
project/
├── README.md
├── .gitignore
├── environment.yml
├── scripts/
├── notebooks/
├── figures/
├── tables/
├── reports/
└── data/
    └── README.md
```

| Arquivo/Pasta | Conteúdo |
|---|---|
| `README.md` | Descrição do projeto e instruções para reproduzir as análises |
| `.gitignore` | Arquivo que indica ao Git quais arquivos devem ser ignorados |
| `environment.yml` | Bibliotecas e versões utilizadas nas análises, quando aplicável |
| `scripts/` | Scripts Python, R, Bash e outros códigos |
| `notebooks/` | Notebooks Jupyter contendo análises |
| `figures/` | Figuras relevantes do estudo |
| `tables/` | Tabelas pequenas com resultados importantes |
| `reports/` | Relatórios das análises |
| `data/README.md` | Descrição dos dados e indicação de onde encontrá-los |

**Essa estrutura é apenas uma sugestão.** Não é obrigatório criar todas as pastas. Utilize somente aquelas necessárias ao seu projeto.

### Recomendações

- Utilize nomes de arquivos claros e descritivos.
- Organize os scripts de acordo com as etapas da análise.
- Evite arquivos duplicados ou versões antigas desnecessárias.
- Mantenha os arquivos necessários para compreender e reproduzir os resultados.
- Evite enviar arquivos intermediários muito grandes.

Por exemplo, os notebooks podem ser organizados assim:

```text
notebooks/
├── 01_quality_control.ipynb
├── 02_preprocessing.ipynb
├── 03_integration.ipynb
├── 04_annotation.ipynb
└── 05_differential_expression.ipynb
```

---

## 4. O que deve ser disponibilizado?

O principal objetivo de disponibilizar os códigos de uma publicação é permitir que outros pesquisadores compreendam como os resultados foram obtidos.

### Arquivos recomendados

- Scripts utilizados nas análises apresentadas no artigo.
- Notebooks com as principais etapas de processamento.
- Códigos utilizados na geração das figuras.
- Arquivos que documentem parâmetros e critérios de análise.
- Informações sobre as bibliotecas e softwares utilizados.
- Pequenas tabelas de resultados, quando relevantes.
- Documentação das amostras e grupos experimentais.
- Referências aos dados utilizados.

### Dados científicos

Não é necessário enviar dados brutos diretamente para o GitHub.

Quando os dados estiverem disponíveis em repositórios científicos, indique seus identificadores no README.

Exemplos:

- **GEO:** dados de expressão gênica.
- **SRA / ENA:** dados de sequenciamento.
- **Zenodo:** códigos, materiais e conjuntos de dados.
- Outros repositórios apropriados à área.

Sempre que possível, informe o número de acesso e o endereço correspondente.

### O que não deve ser enviado?

Evite incluir:

- Arquivos FASTQ, BAM e SAM;
- Objetos de análise muito grandes, como H5AD e RDS;
- Arquivos temporários e intermediários desnecessários;
- Backups duplicados;
- Senhas, tokens e credenciais;
- Dados confidenciais ou identificáveis;
- Dados ou resultados sem autorização para divulgação.

> **Atenção:** antes de tornar o repositório público, confira se todos os materiais podem ser compartilhados e se a divulgação foi autorizada pelos responsáveis pelo estudo.

---

## 5. Como preparar o README?

O `README.md` é um dos arquivos mais importantes do repositório.

Ele funciona como a **página de apresentação do projeto no GitHub**.

Quando alguém abre o repositório, o GitHub exibe automaticamente o conteúdo do README, permitindo apresentar o estudo de maneira organizada, com títulos, tabelas, links e imagens.

### O que é Markdown?

**Markdown** é um formato simples de escrita utilizado para produzir documentos organizados.

Arquivos Markdown utilizam a extensão `.md`, por exemplo:

`README.md`

O GitHub interpreta esse formato e apresenta o conteúdo visualmente, com:

- Títulos e subtítulos;
- Textos em negrito;
- Listas;
- Tabelas;
- Links;
- Imagens;
- Blocos de código.

### Não sabe escrever em Markdown? Não tem problema!

**Você pode escrever o README no Microsoft Word e utilizar uma ferramenta de inteligência artificial para convertê-lo em Markdown.**

Essa é uma alternativa simples para quem não conhece o formato.

#### Passo a passo

1. Abra o Microsoft Word.
2. Escreva a apresentação do projeto normalmente.
3. Organize as informações com títulos, subtítulos e tabelas, se necessário.
4. Copie o texto do documento.
5. Abra uma ferramenta de IA, como o ChatGPT.
6. Peça para converter o conteúdo para Markdown.
7. Copie o resultado e salve-o no arquivo `README.md` do repositório.
8. Confira a visualização do documento no GitHub.

**Exemplo de solicitação para a IA:**

> Converta o texto abaixo para Markdown, mantendo todas as informações científicas, títulos, tabelas e links. Organize o conteúdo para que fique bem apresentado em um README do GitHub. Não modifique as informações técnicas nem invente informações. Retorne o código Markdown completo para que eu possa copiar e colar no arquivo README.md.

**Importante:** sempre revise o resultado da conversão, principalmente nomes de genes, métodos, parâmetros, referências e links. A IA deve ajudar na formatação, não modificar o conteúdo científico.

### O que colocar no README?

Recomendamos incluir as seguintes seções:

#### 1. Project title

Nome do projeto ou título do estudo.

#### 2. Overview

Breve descrição do contexto científico e dos objetivos da pesquisa.

#### 3. Experimental design

Descrição das amostras, grupos experimentais e comparações realizadas.

#### 4. Data availability

Origem dos dados e números de acesso, quando disponíveis.

#### 5. Repository structure

Descrição das pastas e arquivos disponibilizados.

#### 6. Computational analysis

Resumo das etapas de análise, métodos, ferramentas e parâmetros relevantes.

#### 7. Reproducibility

Instruções para executar os scripts ou notebooks, incluindo dependências e ordem de execução, quando aplicável.

#### 8. Publication

Referência do artigo, preprint ou DOI, quando disponível.

#### 9. Contact

Nome e contato do pesquisador responsável pelas análises.

### Idioma

Para projetos associados a publicações científicas internacionais, recomendamos preparar o README em **inglês**, facilitando sua compreensão e utilização por pesquisadores de outros países.

---

## 6. Preparando o repositório para publicação

Antes de tornar um repositório público, recomendamos realizar uma revisão final.

### Checklist

- [ ] O README descreve o projeto adequadamente.
- [ ] Os scripts e notebooks relevantes estão presentes.
- [ ] Os arquivos estão organizados em pastas claras.
- [ ] Os métodos e parâmetros principais estão documentados.
- [ ] As versões das ferramentas utilizadas estão informadas, quando relevante.
- [ ] Os dados possuem referências ou instruções de acesso.
- [ ] Os códigos necessários para reproduzir os resultados foram identificados.
- [ ] Não existem arquivos temporários ou dados desnecessários.
- [ ] Não existem senhas, tokens ou informações confidenciais.
- [ ] Os responsáveis pelo estudo autorizaram a divulgação.
- [ ] O repositório está associado à publicação correspondente.

### Repositório privado ou público?

O GitHub permite configurar os repositórios como:

- **Private:** acessível somente para pessoas autorizadas.
- **Public:** acessível para qualquer pessoa.

**Recomendamos manter o repositório privado até que sua divulgação seja autorizada pelos responsáveis pelo projeto.**

Quando o estudo estiver pronto para divulgação, o repositório poderá ser tornado público.

### DOI e versão associada à publicação

Quando apropriado, pode-se criar uma **Release** no GitHub e integrar o repositório ao Zenodo para gerar um DOI.

Isso permite identificar e citar uma versão específica dos códigos associados à publicação.

Esse procedimento é recomendado, mas não é necessário para começar a utilizar o GitHub.

---

## 7. Como colocar os arquivos no GitHub?

Existem duas formas principais.

### Opção A — Pela interface do GitHub

Indicada para pessoas que desejam enviar arquivos diretamente pelo navegador, sem utilizar comandos.

Consulte a página:

**[[[Como enviar arquivos pela interface do GitHub](https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP/lab-wiki/wiki/Como-enviar-arquivos-pela-interface-do-GitHub)]]**

### Opção B — Pelo terminal

Indicada para quem deseja utilizar os comandos do Git e GitHub CLI para enviar os materiais.

Consulte a página:

**[[02-Guia-Terminal]]**

**Ambas as opções permitem disponibilizar os scripts e documentos associados à publicação.**

---

## 8. Contato

Para dúvidas sobre organização de repositórios, acesso ao GitHub ou disponibilização de materiais científicos:

**Tahila Andrighetti**  
Postdoctoral Researcher · Bioinformatician  
Laboratório de Imunoinflamação · UNICAMP

Email: [tahilaandrighetti@gmail.com](mailto:tahilaandrighetti@gmail.com)  
Email: [tahila@unicamp.br](mailto:tahila@unicamp.br)

---

*O objetivo é disponibilizar os materiais computacionais de cada publicação de forma organizada, acessível e suficiente para que outros pesquisadores compreendam e reproduzam as análises.*