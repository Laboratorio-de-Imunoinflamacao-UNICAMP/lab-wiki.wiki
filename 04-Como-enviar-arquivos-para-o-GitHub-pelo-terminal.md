# Como enviar arquivos para o GitHub pelo terminal

**Laboratório de Imunoinflamação | UNICAMP**

## 1. Introdução

Este tutorial explica como disponibilizar scripts, notebooks e outros materiais computacionais associados a uma publicação científica no GitHub, utilizando a linha de comando (terminal).

O procedimento é destinado a pesquisadores com pouca ou nenhuma experiência com Git.

**O objetivo é realizar o envio final dos arquivos de um projeto para o GitHub.** Não é necessário utilizar Git durante todo o desenvolvimento da pesquisa ou aprender ferramentas avançadas de controle de versões.

Ao final deste tutorial, você terá criado um repositório, enviado seus arquivos e poderá disponibilizá-los publicamente quando a divulgação for autorizada.

---

## 2. O que é o terminal?

O **terminal** é uma ferramenta que permite executar instruções no computador por meio de comandos escritos.

No Ubuntu (Linux), você pode abri-lo pressionando:

**Ctrl + Alt + T**

Uma janela semelhante a esta será exibida:

```text
usuario@computador:~$
```

É nessa janela que você deve digitar os comandos apresentados neste tutorial.

### Comandos básicos

Antes de começar, conheça alguns comandos úteis:

| Comando | O que faz |
|---|---|
| `pwd` | Mostra em qual pasta você está |
| `ls` | Mostra os arquivos e pastas do local atual |
| `ls -la` | Mostra também arquivos ocultos |
| `cd nome_da_pasta` | Entra em uma pasta |
| `cd ..` | Volta para a pasta anterior |
| `cd ~` | Retorna à sua pasta pessoal |
| `mkdir nome` | Cria uma pasta |

Por exemplo:

```bash
pwd
```

Mostra a localização atual.

```bash
ls
```

Lista os arquivos presentes naquela pasta.

```bash
cd ~/Documents
```

Entra na pasta `Documents`, se ela existir.

**Dica:** pressione `Tab` ao digitar o nome de um arquivo ou pasta para tentar completá-lo automaticamente.

---

## 3. Verificar se Git e GitHub CLI estão instalados

Utilizaremos dois programas:

- **Git:** responsável por registrar os arquivos e suas versões.
- **GitHub CLI (`gh`):** permite criar e acessar repositórios do GitHub pelo terminal.

Para verificar se estão disponíveis, execute:

```bash
git --version
gh --version
```

Se aparecerem números de versão, você pode continuar.

Se aparecer a mensagem `command not found`, significa que o programa correspondente não está instalado ou não está disponível no terminal.

Nesse caso, solicite orientação antes de instalar programas em computadores institucionais.

---

## 4. Conectar sua conta ao GitHub

Cada pesquisador deve utilizar sua própria conta GitHub, mesmo quando estiver enviando arquivos para a organização do laboratório.

### Passo 1 — Verificar se já está conectado

Execute:

```bash
gh auth status
```

Se o terminal indicar que você já está autenticado, continue para a próxima etapa.

### Passo 2 — Fazer login

Caso ainda não esteja conectado, execute:

```bash
gh auth login
```

O programa apresentará algumas perguntas. Selecione:

1. `GitHub.com`
2. `HTTPS`
3. `Login with a web browser`

Siga as instruções para abrir o navegador e autorizar o acesso.

Ao terminar, confirme:

```bash
gh auth status
```

**Importante:** não compartilhe suas senhas, tokens ou códigos de autenticação.

---

## 5. Criar um repositório no GitHub

Um **repositório** é o espaço onde ficarão armazenados os arquivos do projeto.

Recomendamos utilizar um repositório por projeto científico ou publicação.

### Passo 1 — Escolher uma pasta no computador

Vamos utilizar uma pasta chamada `github` dentro da sua pasta pessoal.

Execute:

```bash
mkdir -p ~/github
```

Esse comando cria a pasta, caso ela ainda não exista.

Agora entre nela:

```bash
cd ~/github
```

### Passo 2 — Criar o repositório na organização

Execute:

```bash
gh repo create Laboratorio-de-Imunoinflamacao-UNICAMP/NOME_DO_REPOSITORIO --private --add-readme --clone
```

Substitua `NOME_DO_REPOSITORIO` pelo nome do projeto.

**Exemplo:**

```bash
gh repo create Laboratorio-de-Imunoinflamacao-UNICAMP/scRNA-seq_Example --private --add-readme --clone
```

Esse comando realiza três operações:

1. Cria um repositório **privado** na organização do laboratório.
2. Adiciona um arquivo `README.md` inicial.
3. Baixa uma cópia do repositório para seu computador.

**Atenção:** o comando cria um repositório no GitHub e uma pasta no computador. Confira o nome e a organização antes de executá-lo. Para desfazer a criação, será necessário excluir o repositório pelo GitHub, operação que exige cuidado para não perder arquivos.

É necessário ter permissão para criar repositórios na organização.

### Passo 3 — Entrar na pasta criada

Execute:

```bash
cd scRNA-seq_Example
```

Substitua pelo nome do seu repositório.

Confira sua localização:

```bash
pwd
```

E veja os arquivos presentes:

```bash
ls -la
```

O repositório já estará conectado ao GitHub. **Não é necessário executar `git init` ou configurar manualmente o endereço remoto.**

---

## 6. E se o repositório já existir?

Se outra pessoa já criou o repositório no GitHub, não é necessário criar outro.

Você pode baixar uma cópia utilizando o comando `clone`.

Primeiro, entre na pasta onde deseja armazená-lo:

```bash
cd ~/github
```

Depois execute:

```bash
gh repo clone Laboratorio-de-Imunoinflamacao-UNICAMP/NOME_DO_REPOSITORIO
```

Substitua pelo nome do repositório existente.

Entre na pasta baixada:

```bash
cd NOME_DO_REPOSITORIO
```

**Importante:** se você já possui uma cópia desse repositório no computador, não precisa cloná-lo novamente.

---

## 7. Organizar e copiar os arquivos do projeto

Agora você pode adicionar os materiais que deseja disponibilizar.

**A maneira mais simples é utilizar o gerenciador de arquivos do computador**, normalmente, com o mouse.

1. Abra a pasta original do seu projeto.
2. Selecione os scripts, notebooks e documentos que deseja compartilhar.
3. Copie os arquivos.
4. Abra a pasta do repositório criada anteriormente, por exemplo, `~/github/scRNA-seq_Example`.
5. Cole os arquivos dentro das pastas correspondentes.

Exemplo de organização:

```text
scRNA-seq_Example/
├── README.md
├── scripts/
├── notebooks/
├── figures/
├── tables/
└── reports/
```

Não é necessário utilizar todas essas pastas. Adapte a estrutura às necessidades do projeto.

### Quais arquivos incluir?

Priorize os materiais necessários para compreender e reproduzir as análises da publicação:

- Scripts Python, R ou outras linguagens.
- Notebooks Jupyter.
- Códigos utilizados para gerar figuras e tabelas.
- Arquivos de configuração de ambiente.
- Documentação das análises.
- Pequenas tabelas de resultados relevantes.

### Quais arquivos evitar?

Não envie:

- Dados brutos de sequenciamento, como FASTQ e BAM.
- Objetos muito grandes, como H5AD e RDS, salvo necessidade justificada.
- Arquivos intermediários e temporários.
- Arquivos duplicados desnecessários.
- Senhas, tokens ou credenciais.
- Informações confidenciais ou dados sem autorização para divulgação.

**Recomendação:** copie os arquivos em vez de movê-los, preservando os originais na pasta de trabalho.

---

## 8. Criar o arquivo .gitignore

O `.gitignore` informa ao Git quais arquivos devem ser ignorados.

Ele ajuda a evitar o envio acidental de arquivos grandes, temporários ou desnecessários.

### Passo 1 — Abrir o editor de texto

Dentro da pasta do repositório, execute:

```bash
nano .gitignore
```

O comando abre um editor de texto dentro do terminal.

### Passo 2 — Adicionar o conteúdo

Cole o exemplo abaixo:

```gitignore
# Raw sequencing data
*.fastq
*.fastq.gz
*.fq
*.fq.gz
*.bam
*.sam
*.cram

# Large analysis objects
*.h5ad
*.h5
*.loom
*.rds
*.RData

# Python and Jupyter
__pycache__/
.ipynb_checkpoints/
*.pyc

# Temporary files
*.log
*.tmp

# Credentials
.env
.env.*
*.pem
*.key
```

Esse é um modelo básico, que pode ser adaptado conforme os arquivos utilizados no projeto.

### Passo 3 — Salvar

No editor `nano`:

1. Pressione `Ctrl + O` para salvar.
2. Pressione `Enter` para confirmar.
3. Pressione `Ctrl + X` para sair.

**Importante:** o `.gitignore` ajuda a evitar o rastreamento de determinados arquivos, mas não substitui a conferência dos materiais. Arquivos já registrados anteriormente no Git não são removidos automaticamente por essas regras.

---

## 9. Preparar o README

O `README.md` é o arquivo de apresentação do repositório, exibido automaticamente pelo GitHub.

Ele deve explicar o objetivo do projeto, quais dados foram utilizados e como as análises podem ser compreendidas ou reproduzidas.

**Criamos um tutorial específico para essa etapa:**

**[Como preparar um README para projetos científicos](https://github.com/Laboratorio-de-Imunoinflamacao-UNICAMP/lab-wiki/wiki/02-Como-preparar-um-README-para-projetos-cientificos)**

O tutorial apresenta:

- Quais informações devem constar no README.
- Como organizar a documentação científica.
- Como escrever o texto no Microsoft Word.
- Como utilizar uma ferramenta de IA para converter o documento para Markdown.
- Como inserir e formatar o README no GitHub.

### Como colocar o conteúdo no arquivo?

Depois de preparar o Markdown, você pode editar o arquivo localmente:

```bash
nano README.md
```

Apague o conteúdo inicial, cole o Markdown e salve utilizando:

1. `Ctrl + O`
2. `Enter`
3. `Ctrl + X`

**Alternativa:** você também pode editar o README diretamente pelo navegador, depois de concluir o envio dos demais arquivos. O tutorial indicado acima explica o procedimento.

---

## 10. Verificar os arquivos antes do envio

Antes de enviar os arquivos, precisamos verificar se o Git reconheceu as alterações.

Execute:

```bash
git status
```

O terminal poderá mostrar diferentes informações:

| Mensagem | Significado |
|---|---|
| `Untracked files` | Arquivos novos que ainda não foram registrados |
| `Modified` | Arquivos já registrados que foram alterados |
| `Deleted` | Arquivos que foram removidos |
| `Changes to be committed` | Alterações selecionadas para o próximo registro |
| `Working tree clean` | Nenhuma alteração local pendente |

**O comando `git status` não modifica nada no computador.** Ele apenas apresenta informações.

Confira se os arquivos que você deseja disponibilizar estão presentes.

---

## 11. Adicionar os arquivos ao Git

Depois de conferir os materiais, precisamos selecioná-los para o envio.

Execute:

```bash
git add -A
```

Esse comando prepara todas as alterações não ignoradas do repositório, incluindo arquivos novos, modificados ou excluídos.

**Atenção:** o comando não envia os arquivos imediatamente, mas pode selecionar exclusões e modificações que você não pretendia incluir. É importante conferir antes de continuar.

### Confira os arquivos selecionados

Execute:

```bash
git status
```

Os arquivos preparados deverão aparecer na seção:

`Changes to be committed`

Para visualizar um resumo:

```bash
git diff --cached --stat
```

### E se eu adicionar algo por engano?

Você pode retirar os arquivos da seleção, sem apagá-los do computador:

```bash
git restore --staged .
```

Depois, revise os arquivos e repita o procedimento.

---

## 12. Registrar os arquivos com um commit

Agora vamos registrar os arquivos selecionados.

Esse registro é chamado de **commit**.

Execute:

```bash
git commit -m "Add scripts and notebooks for publication"
```

A mensagem entre aspas é uma descrição do conteúdo adicionado.

Você pode modificá-la conforme o projeto.

Exemplos:

```bash
git commit -m "Add publication analysis files"
```

```bash
git commit -m "Add computational analysis scripts"
```

**Importante:** o commit registra as alterações no computador. Os arquivos ainda não foram enviados ao GitHub.

### Se o Git pedir seu nome e e-mail

Execute:

```bash
git config user.name "Seu Nome"
git config user.email "seu.email@exemplo.com"
```

Substitua pelos seus dados.

Esses comandos configuram o nome e e-mail associados aos commits desse repositório, sem alterar os arquivos do projeto. Para desfazer, utilize `git config --unset user.name` e `git config --unset user.email`.

Depois, repita o comando `git commit`.

---

## 13. Enviar os arquivos para o GitHub

Agora vamos enviar os arquivos registrados para o repositório online.

Execute:

```bash
git push
```

Esse comando envia os commits para o GitHub.

**Atenção:** esta operação altera o conteúdo do repositório online. Certifique-se de que os arquivos foram revisados e podem ser compartilhados.

Se o terminal indicar que a branch ainda não possui uma conexão configurada, e você estiver trabalhando na branch `main`, utilize:

```bash
git push -u origin main
```

O comando estabelece a conexão com a branch principal do repositório e envia os arquivos.

### Como conferir se funcionou?

Execute:

```bash
git status
```

Se não houver alterações locais pendentes, poderá aparecer:

`nothing to commit, working tree clean`

Para abrir o repositório diretamente no navegador:

```bash
gh repo view --web
```

Confira se os arquivos estão presentes.

**Pronto! Os scripts e demais materiais foram enviados ao GitHub.**

---

## 14. Como corrigir um arquivo depois do envio?

Mesmo quando o repositório é preparado apenas para uma publicação, pode ser necessário corrigir ou acrescentar algum arquivo.

Nesse caso, não é necessário criar outro repositório.

1. Abra a pasta local do repositório.
2. Modifique ou substitua o arquivo desejado.
3. Abra o terminal nessa pasta.
4. Execute:

```bash
git status
git add -A
git status
git commit -m "Correct publication files"
git push
```

O GitHub será atualizado com as novas alterações.

Se outra pessoa também tiver modificado o repositório, o envio poderá exigir sincronização. Nesse caso, consulte a seção de problemas comuns antes de continuar.

---

## 15. Tornar o repositório público

Recomendamos criar inicialmente o repositório como **privado**.

Antes de disponibilizá-lo publicamente, obtenha autorização dos responsáveis pelo estudo e confira se não há informações confidenciais.

A alteração pode ser feita diretamente pela interface do GitHub:

1. Abra o repositório no navegador.
2. Clique em **Settings**.
3. Na seção **General**, procure **Danger Zone**, ao final da página.
4. Clique em **Change repository visibility**.
5. Selecione **Public**.
6. Leia os avisos apresentados pelo GitHub.
7. Confirme a alteração seguindo as instruções.

É necessário possuir permissão para modificar a visibilidade do repositório.

**Atenção:** tornar um repositório público permite que qualquer pessoa acesse seus arquivos e histórico. Torná-lo privado novamente não impede que conteúdos anteriormente públicos já tenham sido copiados.

---

## 16. Problemas comuns

### "not a git repository"

Significa que você provavelmente está executando comandos Git fora da pasta do repositório.

Confira:

```bash
pwd
```

Entre na pasta correta utilizando `cd`.

### "nothing to commit, working tree clean"

O Git não encontrou alterações pendentes.

Isso normalmente significa que os arquivos já foram registrados ou não houve modificações desde o último commit.

### "src refspec main does not match any"

Pode indicar que ainda não existe um commit ou que o nome da branch está incorreto.

Confira:

```bash
git status
git branch
```

### "remote origin already exists"

Significa que o repositório remoto já foi configurado.

Confira:

```bash
git remote -v
```

Não é necessário adicionar novamente o mesmo endereço.

### "rejected (fetch first)" ou "non-fast-forward"

Significa que o GitHub possui alterações que ainda não estão presentes na sua cópia local.

Isso pode ocorrer quando arquivos são modificados diretamente pelo navegador ou por outros pesquisadores.

**Não utilize `git push --force` para tentar resolver esse problema.**

Se não souber como sincronizar as versões, peça orientação antes de continuar.

### "Authentication failed" ou "Permission denied"

Pode indicar problemas de autenticação ou de permissão no repositório.

Confira:

```bash
gh auth status
```

Se necessário, solicite ajuda para verificar o acesso à organização.

### Arquivo muito grande

O GitHub recomenda manter arquivos individuais abaixo de 50 MiB e geralmente bloqueia arquivos acima de 100 MiB no Git convencional.

Notebooks Jupyter podem ficar grandes quando armazenam muitas figuras e resultados.

Se o envio for recusado por tamanho, verifique os arquivos incluídos. Pode ser necessário reduzir o conteúdo ou retirar arquivos grandes antes de tentar novamente.

Não basta excluir um arquivo grande da pasta se ele já estiver registrado em um commit: nesse caso, ele poderá continuar presente no histórico e exigir outro procedimento.

---

## 17. Resumo rápido

Depois de criar o repositório, organizar os arquivos e preparar o README, os principais comandos são:

**Verificar os arquivos:**

```bash
git status
```

**Selecionar os arquivos:**

```bash
git add -A
```

**Conferir a seleção:**

```bash
git status
```

**Registrar o conteúdo:**

```bash
git commit -m "Add publication files"
```

**Enviar para o GitHub:**

```bash
git push
```

**Abrir o repositório no navegador:**

```bash
gh repo view --web
```

Não é necessário memorizar todos os comandos. Basta seguir as etapas na ordem apresentada.

---

## 18. Contato

Para dúvidas sobre criação de repositórios, envio de arquivos ou organização de materiais científicos:

**Tahila Andrighetti**  
Postdoctoral Researcher · Bioinformatician  
Laboratório de Imunoinflamação · UNICAMP

Email: [tahilaandrighetti@gmail.com](mailto:tahilaandrighetti@gmail.com)  
Email: [tahila@unicamp.br](mailto:tahila@unicamp.br)

---

*Obs.: página criada com o auxílio de ChatGPT e revisada pela autora.*