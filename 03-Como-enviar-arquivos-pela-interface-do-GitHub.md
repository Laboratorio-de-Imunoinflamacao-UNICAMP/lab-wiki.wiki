# Como disponibilizar um projeto no GitHub pelo navegador

**Laboratório de Imunoinflamação | UNICAMP**

Este tutorial explica como disponibilizar scripts, notebooks e documentos associados a uma publicação científica utilizando diretamente o site do GitHub.

**Não é necessário utilizar o terminal, instalar programas ou conhecer comandos de Git.**

O objetivo é realizar o envio final dos materiais computacionais de um projeto de pesquisa, de maneira simples e organizada.

---

## 1. Acessar o GitHub

Abra seu navegador e acesse:

**https://github.com**

Entre com sua conta pessoal do GitHub.

Mesmo que o repositório pertença à organização do laboratório, você deve utilizar sua própria conta para realizar as operações.

### Acessar a organização do laboratório

Entre em:

https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP

Você encontrará os repositórios da organização aos quais possui acesso.

Se não conseguir acessar a organização ou criar repositórios, entre em contato com os responsáveis.

---

## 2. Criar um novo repositório

Na página da organização:

1. Clique na aba **Repositories**.
2. Clique no botão **New** ou **New repository**.
3. Será aberta a página de criação do repositório.

Preencha os campos:

### Owner

Selecione:

`Laboratorio-de-Imunoinflamacao-UNICAMP`

**Atenção:** confira se selecionou a organização do laboratório, e não sua conta pessoal.

### Repository name

Escolha um nome curto e descritivo para o projeto.

Exemplos:

- `scRNA-seq_Neutrophils_Ffar2`
- `scRNA-seq_IEC_Hcar2`
- `RNA-seq_Inflammation`

### Description

Escreva uma breve descrição do estudo.

Exemplo:

`Scripts, notebooks and analysis workflows associated with the study of intestinal epithelial cells.`

### Visibility

Selecione:

**Private**

Isso permite organizar e revisar os materiais antes de sua divulgação pública.

### Initialize repository

Marque a opção:

**Add a README file**

O README será utilizado posteriormente para apresentar o projeto (veja na página ["Como preparar um README para projetos científicos"](https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP/lab-wiki/wiki/02-Como-preparar-um-README-para-projetos-cientificos) ).

Finalmente, clique em:

**Create repository**

Pronto! O repositório foi criado na organização do laboratório.

---

## 3. E se o repositório já existir?

Se outra pessoa já criou o repositório, não é necessário criar outro.

1. Acesse a organização do laboratório.
2. Abra a aba **Repositories**.
3. Localize o repositório desejado.
4. Clique em seu nome.

Você verá a página principal, contendo os arquivos e a documentação do projeto.

Se o repositório for privado, será necessário ter autorização para acessá-lo.

---

## 4. Preparar os arquivos para envio

Antes de enviar os materiais, recomendamos organizá-los em pastas no computador.

Por exemplo:

```text
MeuProjeto/
├── scripts/
├── notebooks/
├── figures/
├── tables/
└── reports/
```

Você pode organizar esses arquivos normalmente pelo gerenciador de arquivos do Windows ou Linux.

### O que enviar?

Priorize:

- Scripts relacionados às análises do artigo.
- Notebooks relevantes.
- Códigos utilizados na geração das figuras.
- Figuras e tabelas importantes.
- Arquivos com informações sobre bibliotecas e programas utilizados.
- Documentos que expliquem o projeto.

### O que evitar?

Não envie:

- Dados brutos de sequenciamento;
- Arquivos muito grandes;
- Arquivos intermediários desnecessários;
- Cópias duplicadas;
- Senhas, tokens ou credenciais;
- Dados confidenciais sem autorização.

**Importante:** mantenha uma cópia dos arquivos originais no computador ou no sistema de armazenamento utilizado pelo laboratório.

---

## 5. Criar pastas no GitHub

Se o repositório ainda não possui a estrutura desejada, você pode criar pastas diretamente pelo site.

O GitHub não armazena pastas completamente vazias. Para criar uma pasta, é necessário criar pelo menos um arquivo dentro dela.

### Exemplo: criar uma pasta scripts

1. Abra o repositório.
2. Clique em **Add file**.
3. Selecione **Create new file**.
4. No campo do nome do arquivo, escreva:

`scripts/README.md`

5. Escreva uma breve descrição, por exemplo:

`Scripts used in the computational analyses.`

6. Clique em **Commit changes**.
7. Confirme a criação.

O GitHub criará automaticamente a pasta `scripts/` contendo o arquivo `README.md`.

Repita o procedimento para outras pastas, se necessário.

**Dica:** também é possível enviar arquivos para pastas existentes ou, em muitos navegadores, arrastar pastas contendo arquivos diretamente para a área de upload.

---

## 6. Enviar scripts, notebooks e documentos

Esta é a principal etapa do tutorial.

### Passo a passo

1. Abra o repositório no GitHub.
2. Entre na pasta onde deseja colocar os arquivos, se aplicável.
3. Clique em **Add file**.
4. Selecione **Upload files**.
5. Arraste os arquivos para a janela ou clique em **choose your files**.
6. Selecione os arquivos desejados no computador.
7. Aguarde o carregamento.
8. Confira a lista dos arquivos selecionados.

### Registrar o envio

Na parte inferior da página, haverá um campo chamado:

**Commit message**

Escreva uma mensagem curta indicando o que está sendo enviado.

Exemplos:

`Add scripts for publication`

`Add quality control notebooks`

`Add final analysis files`

Essa mensagem será registrada no histórico do repositório.

### Confirmar

Se a página oferecer as opções, selecione:

**Commit directly to the main branch**

Depois clique em:

**Commit changes**

Se o repositório exigir revisão, pode ser necessário criar uma branch e um Pull Request. Nesse caso, solicite orientação ao responsável.

**Pronto! Os arquivos foram adicionados ao repositório.**

### Limitações

O envio pelo navegador possui limites de quantidade e tamanho de arquivos.

O GitHub permite enviar até 100 arquivos por operação pela interface web, com limite de 25 MiB por arquivo.

Para arquivos maiores ou muitos arquivos, recomenda-se utilizar o terminal ou solicitar orientação.

Consulte: [04. Como enviar arquivos para o GitHub pelo terminal](https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP/lab-wiki/wiki/04-Como-enviar-arquivos-para-o-GitHub-pelo-terminal)

---

## 7. Criar e editar o README

O README é o documento exibido automaticamente na página inicial do repositório.

Ele deve apresentar o projeto e explicar como utilizar os materiais disponibilizados.

Veja a página ["Como preparar um README para projetos científicos"](https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP/lab-wiki/wiki/02-Como-preparar-um-README-para-projetos-cientificos) para preparar seu README.

---

## 9. Como corrigir ou substituir um arquivo enviado?

Se você perceber um erro em algum script ou documento, pode enviar uma versão corrigida.

### Arquivos de texto e README

1. Abra o arquivo no repositório.
2. Clique em **Edit this file**, se a edição estiver disponível.
3. Faça a correção.
4. Clique em **Commit changes**.
5. Confirme.

### Scripts ou notebooks editados no computador

1. Abra o arquivo original no computador.
2. Faça as correções.
3. Salve a versão atualizada.
4. No GitHub, abra a pasta em que o arquivo está.
5. Selecione **Add file → Upload files**.
6. Envie o arquivo corrigido mantendo exatamente o mesmo nome e caminho.
7. Confira a substituição.
8. Clique em **Commit changes** e confirme.

O GitHub registrará uma nova versão do arquivo.

**Importante:** se o nome do arquivo for diferente, o GitHub poderá tratá-lo como um novo arquivo, deixando as duas versões no repositório.

Antes de substituir arquivos, confira se a versão corrigida é realmente a desejada.

---

## 10. Revisar o repositório antes da publicação

Depois de enviar os materiais, confira como o projeto aparece para um pesquisador que não participou do estudo.

### Checklist

- [ ] O README apresenta o projeto.
- [ ] Os scripts e notebooks estão organizados.
- [ ] Os arquivos possuem nomes claros.
- [ ] Os métodos e parâmetros relevantes estão documentados.
- [ ] As versões das ferramentas estão indicadas, quando necessário.
- [ ] Os dados utilizados possuem referências ou instruções de acesso.
- [ ] Não existem arquivos temporários ou desnecessários.
- [ ] Não existem senhas, tokens ou informações confidenciais.
- [ ] Os responsáveis pelo estudo autorizaram a divulgação.
- [ ] O repositório está pronto para acompanhar a publicação.

---

## 11. Tornar o repositório público

Inicialmente, recomendamos manter o repositório privado.

Após a revisão e autorização dos responsáveis pelo estudo, ele poderá ser disponibilizado publicamente.

### Passo a passo

1. Abra o repositório no GitHub.
2. Clique em **Settings**.
3. Acesse a seção **General**, se necessário.
4. Role a página até **Danger Zone**.
5. Procure **Change repository visibility**.
6. Selecione **Change visibility**.
7. Escolha **Public**.
8. Leia os avisos apresentados.
9. Confirme a alteração seguindo as instruções do GitHub.

É necessário possuir as permissões adequadas para modificar a visibilidade.

**Atenção:** tornar um repositório público disponibiliza seus arquivos e histórico para qualquer pessoa. Torná-lo privado novamente não impede que conteúdos anteriormente públicos já tenham sido copiados por terceiros.

Se houver qualquer dúvida sobre a divulgação, consulte os responsáveis pelo projeto antes de continuar.

---

## 12. Finalizando

Depois de concluir essas etapas, seu repositório terá:

- Uma apresentação do projeto;
- Os scripts e notebooks relevantes;
- Uma estrutura organizada de arquivos;
- Informações sobre os métodos utilizados;
- Referências aos dados e à publicação;
- Materiais disponíveis para consulta e reprodução das análises.

O objetivo não é armazenar todos os arquivos produzidos durante a pesquisa, mas disponibilizar **os materiais necessários para compreender e reproduzir os resultados científicos apresentados na publicação**.

---

## Precisa de ajuda?

Para dúvidas sobre criação de repositórios, organização dos arquivos ou disponibilização de projetos:

**Tahila Andrighetti**  
Postdoctoral Researcher · Bioinformatician  
Laboratório de Imunoinflamação · UNICAMP

Email: [tahilaandrighetti@gmail.com](mailto:tahilaandrighetti@gmail.com)  
Email: [tahila@unicamp.br](mailto:tahila@unicamp.br)

---

*Um repositório científico bem organizado facilita a compreensão, a reutilização e a reprodutibilidade dos resultados de uma publicação.*

Obs.: página criada com o auxílio de ChatGPT e revisada pela autora.