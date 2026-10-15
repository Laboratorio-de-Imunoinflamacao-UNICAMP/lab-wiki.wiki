# Como preparar um README para projetos científicos

**Laboratório de Imunoinflamação | UNICAMP**

## 1. O que é um README?

O `README.md` é o arquivo de apresentação de um projeto no GitHub.

Quando alguém acessa um repositório, o GitHub exibe automaticamente o conteúdo desse arquivo na página principal, permitindo compreender o objetivo do projeto e encontrar as informações necessárias para utilizar os materiais disponibilizados.

Para projetos associados a publicações científicas, um README bem elaborado deve permitir que outros pesquisadores compreendam:

- Qual é o objetivo do estudo.
- Quais dados e amostras foram utilizados.
- Como as análises foram realizadas.
- Quais scripts e notebooks estão disponíveis.
- Quais programas, bibliotecas e parâmetros foram utilizados.
- Como acessar os dados necessários.
- Como reproduzir as principais análises.
- Qual publicação está associada ao projeto.

**O README não precisa reproduzir todo o conteúdo do artigo científico.** Sua função é apresentar o projeto e orientar o leitor na utilização dos materiais computacionais disponibilizados.

Recomendamos escrever o README em **inglês**, especialmente para projetos associados a publicações internacionais.

---

## 2. O que é Markdown?

Markdown é um formato simples de escrita utilizado para criar documentos com títulos, subtítulos, listas, tabelas, links, imagens e outras formatações.

Os arquivos Markdown possuem a extensão `.md`.

Por exemplo:

`README.md`

O GitHub interpreta automaticamente esse formato e apresenta o conteúdo de maneira organizada e visualmente agradável.

### Exemplos de formatação

| O que escrever | Resultado |
|---|---|
| `# Project title` | Título principal |
| `## Experimental design` | Subtítulo |
| `**Important information**` | Texto em negrito |
| `*Scientific analysis*` | Texto em itálico |
| `- Item` | Item de lista |
| `[GEO](https://www.ncbi.nlm.nih.gov/geo/)` | Link clicável |

Também é possível incluir tabelas, figuras e blocos de código.

**Não é necessário saber escrever em Markdown para preparar seu README.** Você pode utilizar o Microsoft Word e uma ferramenta de inteligência artificial para fazer a conversão, conforme explicado a seguir.

---

## 3. Quais informações incluir no README?

Para projetos de bioinformática e outras análises computacionais associadas a publicações científicas, recomendamos a estrutura abaixo.

As seções podem ser adaptadas conforme as características de cada estudo.

### 3.1. Project title

Inclua o título do projeto ou um nome que identifique claramente o estudo.

O nome não precisa ser idêntico ao título do artigo, mas deve permitir reconhecer o assunto investigado.

### 3.2. Overview

Apresente brevemente:

- O contexto científico.
- A pergunta ou hipótese investigada.
- O objetivo principal das análises.
- Uma descrição geral das abordagens computacionais utilizadas.

Essa seção deve ser curta e informativa.

### 3.3. Experimental design

Descreva o desenho experimental utilizado no estudo.

Quando aplicável, informe:

- Organismo ou modelo experimental.
- Tipo de amostras ou tecidos.
- Grupos experimentais.
- Número de amostras ou réplicas.
- Condições ou tratamentos investigados.
- Principais comparações realizadas.
- Tecnologia utilizada para gerar os dados.

O objetivo é permitir que o leitor compreenda como os dados foram produzidos e organizados.

### 3.4. Data availability

Informe a origem dos dados utilizados.

Se os dados estiverem depositados em repositórios públicos, inclua os respectivos números de acesso e links.

Exemplos:

- GEO — Gene Expression Omnibus.
- SRA — Sequence Read Archive.
- ENA — European Nucleotide Archive.
- Zenodo.
- Outros repositórios apropriados ao estudo.

Se os dados ainda não estiverem disponíveis publicamente, indique essa condição sem divulgar informações restritas.

**Não é necessário disponibilizar arquivos de sequenciamento diretamente no GitHub.** O README pode indicar onde obtê-los.

### 3.5. Repository structure

Explique como os materiais estão organizados dentro do repositório.

Por exemplo:

```text
project/
├── README.md
├── scripts/
├── notebooks/
├── figures/
├── tables/
└── reports/
```

Descreva brevemente a finalidade das principais pastas e, quando necessário, dos arquivos mais importantes.

Isso ajuda o leitor a identificar rapidamente onde encontrar determinada análise.

### 3.6. Computational analysis

Descreva as principais etapas computacionais realizadas.

Quando aplicável, inclua:

- Controle de qualidade e critérios de filtragem.
- Processamento e normalização dos dados.
- Métodos estatísticos.
- Ferramentas de integração ou correção de efeitos de lote.
- Análises de expressão diferencial.
- Análises de enriquecimento funcional.
- Métodos de construção de redes e outras análises.
- Parâmetros relevantes para a reprodução dos resultados.

Não é necessário explicar detalhadamente cada linha de código. O objetivo é apresentar as principais decisões metodológicas e indicar onde estão implementadas.

### 3.7. Software and dependencies

Informe os principais softwares, linguagens e bibliotecas utilizados, preferencialmente com suas versões.

Por exemplo:

- Python.
- R.
- Scanpy.
- Seurat.
- DESeq2.
- Outras ferramentas relevantes.

Quando disponível, inclua arquivos de configuração de ambiente, como `environment.yml` ou `requirements.txt`.

### 3.8. Reproducibility

Explique como outro pesquisador poderá executar as análises.

Sempre que possível, inclua:

- Ordem recomendada de execução dos scripts ou notebooks.
- Arquivos necessários como entrada.
- Local onde os dados podem ser obtidos.
- Dependências necessárias.
- Instruções ou comandos relevantes.
- Resultados esperados das principais etapas.

Se alguma etapa depender de infraestrutura específica, como um cluster computacional, isso também pode ser informado.

### 3.9. Publication

Inclua a referência do artigo associado ao projeto, quando disponível.

Preferencialmente, forneça:

- Título da publicação.
- Autores.
- Periódico.
- Ano.
- DOI ou link para a publicação.

Se o artigo ainda não estiver publicado, você pode deixar essa seção preparada para atualização posterior.

### 3.10. Contact

Identifique o pesquisador responsável pelas análises ou pela manutenção do repositório.

Inclua nome, instituição e um endereço de e-mail para contato.

---

## 4. Como preparar o README utilizando Word e inteligência artificial?

**Essa é a opção recomendada para pesquisadores que não possuem familiaridade com Markdown.**

Você pode escrever o documento normalmente no Microsoft Word e depois utilizar uma ferramenta de IA, como o ChatGPT, para transformá-lo em Markdown.

### Passo 1 — Escreva o documento no Word

Abra o Microsoft Word e organize as informações do projeto.

Utilize os títulos sugeridos na seção anterior:

1. Project title
2. Overview
3. Experimental design
4. Data availability
5. Repository structure
6. Computational analysis
7. Software and dependencies
8. Reproducibility
9. Publication
10. Contact

Você pode escrever normalmente, utilizando títulos, subtítulos, tabelas e listas.

Não precisa se preocupar com a formatação Markdown nesse momento.

### Passo 2 — Utilize uma ferramenta de IA

Depois de concluir o texto:

1. Selecione e copie o conteúdo do Word.
2. Abra o ChatGPT ou outra ferramenta de IA.
3. Solicite que o conteúdo seja convertido para Markdown.
4. Cole o texto do seu documento na conversa.

### Exemplo de prompt para utilizar no ChatGPT

Copie e adapte o texto abaixo:

> Converta o conteúdo a seguir para Markdown, de forma que ele possa ser utilizado como README de um repositório científico no GitHub.
>
> Mantenha todas as informações científicas originais, incluindo métodos, parâmetros, nomes de genes, bibliotecas, tabelas, referências e links.
>
> Organize o documento utilizando títulos, subtítulos, listas, tabelas e blocos de código quando apropriado, garantindo uma apresentação clara e profissional.
>
> Não invente informações, não adicione resultados e não modifique o significado técnico do conteúdo.
>
> Retorne o Markdown completo em um único bloco de código, pronto para copiar e colar no arquivo README.md.
>
> Texto para converter:
>
> [Cole aqui o conteúdo do seu documento.]

**Importante:** revise o resultado, especialmente nomes de genes, parâmetros, métodos, referências e links. A IA deve ajudar na organização e formatação, não modificar o conteúdo científico.

Não forneça dados confidenciais ou informações restritas a ferramentas externas de IA sem autorização.

### Passo 3 — Copie o Markdown gerado

O ChatGPT retornará um texto contendo marcações como:

```markdown
# Project title

## Overview

This repository contains scripts and notebooks used in the study.

## Experimental design

The analysis includes the following experimental groups:

- Group 1
- Group 2

## Data availability

Data are available through [GEO](https://www.ncbi.nlm.nih.gov/geo/).
```

**Copie somente o conteúdo Markdown.**

Se a resposta estiver dentro de um bloco de código, não copie as linhas de abertura e fechamento do bloco (as marcações com três crases).

Você utilizará esse conteúdo para preencher o README no GitHub.

---

## 5. Como adicionar o README ao GitHub?

Depois de preparar o conteúdo em Markdown, é possível inseri-lo diretamente pela interface web do GitHub, sem utilizar o terminal.

### Passo 1 — Abra o repositório

Acesse:

https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP

Abra o repositório correspondente ao seu projeto.

### Passo 2 — Localize o README

Na aba **Code**, procure o arquivo:

`README.md`

Se você marcou **Add a README file** durante a criação do repositório, esse arquivo já estará disponível.

Clique nele para abrir seu conteúdo.

### Passo 3 — Edite o arquivo

1. Clique no ícone de lápis (**Edit this file**).
2. Apague o conteúdo inicial, se necessário.
3. Cole o Markdown preparado anteriormente.

### Passo 4 — Confira a formatação

Clique na aba **Preview**, localizada acima do editor, quando disponível.

O GitHub mostrará como o documento será apresentado.

Confira:

- Os títulos e subtítulos.
- A organização das listas.
- A aparência das tabelas.
- O funcionamento dos links.
- Os blocos de código.
- A integridade das informações científicas.

Se necessário, volte à aba **Edit** para fazer correções.

### Passo 5 — Salve as alterações

Quando estiver satisfeito com o resultado:

1. Clique em **Commit changes**, normalmente no canto superior direito.
2. Escreva uma mensagem descrevendo a alteração.

Por exemplo:

`Add project README`

3. Selecione a opção para salvar diretamente na branch `main`, se estiver disponível e permitido.
4. Confirme em **Commit changes**.

**Pronto!** O README estará salvo no repositório e será exibido automaticamente em sua página principal.

Se o GitHub exigir a criação de uma branch ou Pull Request, siga as opções apresentadas ou solicite orientação ao responsável pelo repositório.

### E se eu quiser modificar o README depois?

Basta repetir o procedimento:

1. Abra o arquivo `README.md`.
2. Clique em **Edit this file**.
3. Faça as modificações.
4. Confira em **Preview**.
5. Clique em **Commit changes**.

Não é necessário criar outro README.

---

## 6. Modelo básico de README

O exemplo abaixo pode ser utilizado como ponto de partida.

Copie o modelo, substitua as informações entre colchetes e remova as seções que não se aplicarem ao seu estudo.

```markdown
# [Project Title]

## Overview

[Brief description of the scientific background, research question,
and main objectives of the study.]

## Experimental Design

[Describe the experimental model, samples, groups, treatments,
and main comparisons.]

## Data Availability

The datasets used in this study are available at:

- **Repository:** [GEO / SRA / ENA / Other]
- **Accession number:** [Accession number]
- **Link:** [Dataset URL]

## Repository Structure

The repository is organized as follows:

- `scripts/`: Scripts used for computational analyses.
- `notebooks/`: Jupyter notebooks documenting the analysis workflow.
- `figures/`: Figures associated with the study.
- `tables/`: Relevant analysis results.
- `reports/`: Computational analysis reports.

## Computational Analysis

[Describe the main computational steps, methods, and relevant parameters.]

## Software and Dependencies

The analyses were performed using:

- [Software or library and version]
- [Software or library and version]
- [Software or library and version]

## Reproducibility

[Provide instructions for reproducing the analyses, including
the required input data, dependencies, and recommended execution order.]

## Publication

[Article title, authors, journal, year, DOI or preprint link.]

## Contact

**[Researcher's name]**

Laboratory of Immunoinflammation  
University of Campinas (UNICAMP), Brazil

Email: [email address]
```

**Esse modelo é apenas uma referência.** O README deve refletir as particularidades do projeto e conter informações suficientes para que um pesquisador externo compreenda as análises disponibilizadas.

---

## 7. Revisão final do README

Antes de tornar o repositório público, recomendamos conferir:

- [ ] O título identifica claramente o projeto.
- [ ] O objetivo científico está explicado.
- [ ] O desenho experimental está documentado.
- [ ] A origem dos dados está informada.
- [ ] Os principais scripts e notebooks estão descritos.
- [ ] As ferramentas e métodos estão identificados.
- [ ] As instruções de reprodução estão claras.
- [ ] Os links estão funcionando.
- [ ] As informações científicas foram revisadas.
- [ ] A referência da publicação foi incluída, quando disponível.
- [ ] O contato do responsável está atualizado.
- [ ] Não existem dados confidenciais ou informações não autorizadas.

**Lembre-se:** um bom README não precisa ser extenso, mas deve ser claro, organizado e suficiente para orientar um pesquisador que não participou do estudo.

---

## Contato

Para dúvidas sobre a preparação do README ou a documentação de projetos científicos:

**Tahila Andrighetti**  
Postdoctoral Researcher · Bioinformatician  
Laboratório de Imunoinflamação · UNICAMP

Email: [tahilaandrighetti@gmail.com](mailto:tahilaandrighetti@gmail.com)  
Email: [tahila@unicamp.br](mailto:tahila@unicamp.br)

---

*Um README bem elaborado facilita a compreensão, a utilização e a reprodutibilidade dos códigos disponibilizados em uma publicação científica.*

Obs.: página criada com o auxílio de ChatGPT e revisada pela autora.