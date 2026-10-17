# Como compartilhar códigos com revisores antes da publicação (Anonymous GitHub)

**Laboratório de Imunoinflamação | UNICAMP**

## 1. Introdução

Durante a submissão de artigos científicos, algumas revistas solicitam que os autores disponibilizem os códigos e materiais computacionais utilizados no estudo para avaliação pelos revisores.

Entretanto, muitas vezes o artigo ainda não foi publicado, e os pesquisadores não desejam tornar o repositório do GitHub público nesse momento.

**É possível compartilhar os códigos com os revisores sem tornar o repositório original público.**

Para isso, podemos utilizar uma ferramenta chamada **Anonymous GitHub**, desenvolvida especificamente para facilitar o compartilhamento de repositórios durante a revisão científica.

Neste tutorial, explicamos como gerar um link para incluir no manuscrito e disponibilizar os códigos para avaliação.

**Não é necessário transferir o repositório para uma conta pessoal nem alterar sua propriedade dentro da organização do laboratório.**

---

## 2. O que é o Anonymous GitHub?

O [Anonymous GitHub](https://anonymous.4open.science/) é uma ferramenta gratuita e de código aberto que permite criar uma versão de consulta de um repositório GitHub.

Essa versão possui um link próprio e pode ser utilizada por revisores científicos.

A ferramenta oferece algumas funcionalidades importantes:

- **Repositório original privado:** não é necessário tornar o repositório público no GitHub.
- **Acesso somente para leitura:** os revisores podem consultar os arquivos, mas não modificar o repositório original.
- **Anonimização:** é possível ocultar nomes de autores, instituições e outras informações identificadoras.
- **Link para o manuscrito:** o endereço gerado pode ser incluído na seção *Code Availability* do artigo.
- **Controle de disponibilidade:** é possível configurar a expiração do link e atualizar ou remover a versão compartilhada.

O Anonymous GitHub cria uma versão de visualização dos arquivos, sem modificar o repositório original.

**Importante:** o link gerado não é exclusivo dos revisores. Qualquer pessoa que tenha acesso a esse endereço poderá visualizar os arquivos disponibilizados.

Portanto, compartilhe somente materiais que possam ser consultados por terceiros durante a avaliação científica.

---

## 3. Antes de começar

Certifique-se de que:

1. Você possui uma conta no GitHub.
2. Seu projeto está armazenado em um repositório GitHub.
3. Você possui permissão administrativa sobre o repositório ou autorização para utilizar o aplicativo.
4. Os arquivos estão organizados e revisados.
5. O README apresenta adequadamente o estudo e as análises.

### Atenção aos arquivos compartilhados

Antes de gerar o link, confira se o repositório contém apenas os materiais apropriados para avaliação.

**O Anonymous GitHub anonimiza arquivos de texto, mas não garante a anonimização de arquivos binários, imagens ou PDFs.**

Além disso, arquivos maiores que 8 MB não são suportados pelo serviço.

Se o repositório contiver materiais que não devem ser compartilhados, prepare uma versão separada contendo somente os arquivos necessários para avaliação.

### Prepare também o README

Recomendamos que o repositório contenha um README que explique o objetivo do projeto, os métodos utilizados e como reproduzir as análises.

Consulte nosso tutorial:

**[Como preparar um README para projetos científicos](https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP/lab-wiki/wiki/02-Como-preparar-um-README-para-projetos-cientificos)**


---

## 4. Como gerar o link anônimo?

### Passo 1 — Acessar o Anonymous GitHub

Abra o endereço:

**https://anonymous.4open.science/**

Clique em **Sign in with GitHub** e siga as instruções para conectar sua conta.

O GitHub poderá solicitar autorização para que a ferramenta acesse seus repositórios.

### Passo 2 — Autorizar o acesso ao repositório

O Anonymous GitHub utiliza uma integração com o GitHub para acessar os arquivos que serão disponibilizados aos revisores.

Quando aparecer a opção de instalação do aplicativo, escolha a conta ou organização em que o repositório está armazenado.

Para projetos pertencentes ao laboratório, selecione:

`Laboratorio-de-Imunoinflamacao-UNICAMP`

Se o GitHub apresentar a opção:

**Only select repositories**

Selecione essa opção e escolha somente o repositório que deseja compartilhar.

**Não é necessário conceder acesso a todos os repositórios da organização.**

Revise as permissões solicitadas antes de confirmar.

### E se o repositório pertence à organização do laboratório?

Pesquisadores que possuem permissão **Admin** sobre um repositório podem, em determinadas condições, instalar aplicativos para aquele repositório.

Entretanto, a organização pode restringir a instalação de aplicativos externos.

Nesse caso, o GitHub poderá apresentar opções como:

- `Request`
- `Request installation`
- `Install and request`

Se isso acontecer, solicite a autorização de um dos responsáveis pela organização.

**Não é necessário transferir o repositório para uma conta pessoal nem tornar o pesquisador Owner da organização.**

---
## Contato

**Tahila Andrighetti**  
Pesquisadora de Pós-Doutorado | Bioinformática  
Laboratório de Imunoinflamação | UNICAMP

**E-mail:** [tahila@unicamp.br](mailto:tahila@unicamp.br)  
**E-mail alternativo:** [tahilaandrighetti@gmail.com](mailto:tahilaandrighetti@gmail.com)

*Este guia foi elaborado por Tahila Andrighetti com o auxílio do ChatGPT (OpenAI), e seu conteúdo foi revisado e adaptado pela autora.*