<div align="center">

# 🐙 Introdução ao GitHub

Laboratório prático do GitHub Skills para aprender repositórios, branches, commits, pull requests e merge.

![GitHub](https://img.shields.io/badge/GitHub-Fundamentos-181717?style=for-the-badge\&logo=github\&logoColor=white)
![Git](https://img.shields.io/badge/Git-Controle_de_Versão-F05032?style=for-the-badge\&logo=git\&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Automação-2088FF?style=for-the-badge\&logo=githubactions\&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-Documentação-000000?style=for-the-badge\&logo=markdown\&logoColor=white)
![Status](https://img.shields.io/badge/Status-Curso_em_andamento-yellow?style=for-the-badge)

</div>

---

## 📌 Sobre o repositório

Este repositório foi criado a partir do curso **Introduction to GitHub**, disponibilizado pelo GitHub Skills.

O laboratório apresenta, de maneira prática e guiada, alguns dos principais recursos utilizados na colaboração e no versionamento de projetos:

* repositórios;
* branches;
* commits;
* pull requests;
* revisão de alterações;
* merge;
* Markdown;
* automações com GitHub Actions.

As atividades são acompanhadas automaticamente por workflows configurados no próprio repositório. Quando uma etapa é concluída corretamente, o GitHub Actions atualiza as instruções e libera o próximo exercício.

> Este repositório representa a realização de um curso oficial do GitHub Skills. Ele não deve ser apresentado como um projeto de software autoral.

---

## 🎯 Objetivos

Os principais objetivos deste laboratório são:

* compreender o que é um repositório;
* aprender a criar branches;
* realizar alterações sem afetar a branch principal;
* criar commits;
* abrir pull requests;
* revisar mudanças;
* realizar merge;
* utilizar Markdown;
* compreender um fluxo básico de colaboração;
* conhecer automações com GitHub Actions.

---

## 🧠 Conceitos estudados

### Repositório

Um repositório é o local onde os arquivos e o histórico de alterações de um projeto são armazenados.

Ele pode conter:

* código-fonte;
* documentação;
* imagens;
* arquivos de configuração;
* histórico de commits;
* issues;
* pull requests;
* workflows.

---

### Branch

Uma branch representa uma linha de desenvolvimento paralela.

A branch principal do repositório é:

```text
main
```

Novas branches permitem realizar alterações sem modificar imediatamente a versão principal.

Exemplo utilizado no curso:

```text
my-first-branch
```

---

### Commit

Um commit registra uma alteração no histórico do projeto.

Um bom commit deve possuir uma mensagem objetiva, como:

```text
Adiciona apresentação ao arquivo do perfil
```

Cada commit registra:

* arquivos alterados;
* autor;
* data;
* mensagem;
* estado do projeto naquele momento.

---

### Pull request

Uma pull request propõe que as alterações de uma branch sejam integradas a outra.

Ela permite:

* apresentar as mudanças;
* discutir a implementação;
* revisar arquivos;
* solicitar ajustes;
* aprovar o trabalho;
* realizar o merge.

---

### Merge

O merge integra as alterações de uma branch na branch de destino.

No fluxo deste curso, normalmente ocorre da seguinte forma:

```text
branch de atividade
        ↓
pull request
        ↓
revisão
        ↓
merge na main
```

---

## 🔄 Fluxo estudado

```mermaid
flowchart LR
    A[Repositório] --> B[Criar branch]
    B --> C[Alterar arquivo]
    C --> D[Criar commit]
    D --> E[Abrir pull request]
    E --> F[Revisar alterações]
    F --> G[Realizar merge]
    G --> H[Atualizar branch main]
```

---

## 📚 Etapas do curso

O curso original trabalha um fluxo semelhante ao seguinte:

| Etapa | Atividade                  |
| ----: | -------------------------- |
|     1 | Criar uma branch           |
|     2 | Criar ou editar um arquivo |
|     3 | Realizar um commit         |
|     4 | Abrir uma pull request     |
|     5 | Fazer merge das alterações |

A progressão pode variar conforme a versão do template disponibilizada pelo GitHub Skills.

---

## 🚧 Progresso atual

No estado atual do repositório, o curso está apresentando a atividade:

```text
Step 1: Create a branch
```

A branch solicitada pelo workflow é:

```text
my-first-branch
```

Portanto, o laboratório ainda não apresenta evidência de conclusão das etapas de:

* edição de arquivo;
* commit autoral;
* abertura de pull request;
* revisão;
* merge final.

---

## 🤖 GitHub Actions

O curso utiliza GitHub Actions para acompanhar automaticamente o progresso.

Quando uma atividade é realizada, um workflow verifica se a ação atende aos requisitos definidos pelo curso.

Exemplo conceitual:

```mermaid
flowchart TD
    A[Aluno realiza atividade] --> B[Workflow é executado]
    B --> C{Atividade correta?}
    C -->|Sim| D[Atualizar instruções]
    C -->|Não| E[Manter etapa atual]
    D --> F[Liberar próxima etapa]
```

Essa automação permite que o curso funcione diretamente dentro do GitHub.

---

## 🛠️ Tecnologias e ferramentas

| Tecnologia     | Aplicação                        |
| -------------- | -------------------------------- |
| GitHub         | Hospedagem e colaboração         |
| Git            | Controle de versão               |
| GitHub Actions | Validação automática das etapas  |
| Markdown       | Escrita da documentação          |
| Branches       | Isolamento das alterações        |
| Pull requests  | Proposição e revisão de mudanças |

---

## 📁 Estrutura geral

```text
skills-introduction-to-github/
│
├── .github/
│   ├── steps/
│   └── workflows/
│
├── images/
│
├── README.md
└── LICENSE
```

A estrutura pode variar conforme a versão do template do GitHub Skills.

### Diretórios principais

| Diretório            | Finalidade                        |
| -------------------- | --------------------------------- |
| `.github/workflows/` | Automações do curso               |
| `.github/steps/`     | Controle interno da etapa atual   |
| `images/`            | Imagens utilizadas nas instruções |
| `README.md`          | Conteúdo e orientações do curso   |

---

## 🚀 Como continuar o curso

### 1. Abra o repositório no GitHub

Acesse a aba:

```text
Code
```

### 2. Abra o seletor de branches

Clique sobre o nome:

```text
main
```

### 3. Crie a branch solicitada

Digite exatamente:

```text
my-first-branch
```

### 4. Crie a branch

Selecione a opção:

```text
Create branch: my-first-branch
```

### 5. Aguarde o workflow

Após a criação da branch, o GitHub Actions deve executar automaticamente.

Depois da conclusão do workflow, atualize a página do repositório para visualizar a próxima atividade.

---

## 💻 Fluxo equivalente pelo terminal

A mesma operação pode ser realizada localmente.

### Clone o repositório

```bash
git clone https://github.com/ONestoDev/skills-introduction-to-github.git
```

### Acesse a pasta

```bash
cd skills-introduction-to-github
```

### Crie a branch

```bash
git switch -c my-first-branch
```

Alternativamente:

```bash
git checkout -b my-first-branch
```

### Envie a branch para o GitHub

```bash
git push -u origin my-first-branch
```

> Como o curso utiliza workflows específicos, algumas etapas podem exigir que a atividade seja realizada exatamente da forma indicada pelo README original.

---

## 📝 Comandos Git fundamentais

### Verificar o estado

```bash
git status
```

### Consultar branches

```bash
git branch
```

### Criar e acessar uma branch

```bash
git switch -c nome-da-branch
```

### Adicionar alterações

```bash
git add .
```

### Criar commit

```bash
git commit -m "Descrição da alteração"
```

### Enviar alterações

```bash
git push
```

### Atualizar o repositório local

```bash
git pull
```

---

## ✅ Boas práticas

### Utilizar nomes claros para branches

Exemplos:

```text
feature/profile-readme
fix/corrige-documentacao
docs/atualiza-readme
```

### Criar commits pequenos

Cada commit deve representar uma alteração lógica e compreensível.

Evite mensagens como:

```text
alterações
teste
coisas
update
```

Prefira:

```text
Adiciona descrição profissional ao perfil
Corrige instruções de instalação
Organiza exemplos do curso
```

### Revisar antes do push

Antes de enviar:

```bash
git status
git diff
```

### Não trabalhar diretamente na main

Para projetos colaborativos, prefira:

```text
main
  └── nova branch
         └── alterações
                └── pull request
```

---

## 📚 Aprendizados desenvolvidos

Durante o laboratório são praticados:

* criação de repositórios;
* branches;
* commits;
* pull requests;
* merge;
* Markdown;
* GitHub Actions;
* navegação pelo GitHub;
* histórico de alterações;
* colaboração;
* fluxo básico de versionamento.

---

## ⚠️ Limitações atuais

O repositório possui algumas limitações como item de portfólio:

* é baseado em um template oficial;
* o conteúdo principal foi fornecido pelo GitHub;
* não representa uma aplicação autoral;
* ainda está na primeira etapa;
* não demonstra implementação de software;
* possui comentários internos do template;
* o README original está em inglês;
* ainda não possui uma conclusão documentada.

Essas limitações não diminuem seu valor como registro de aprendizado, mas impedem que seja tratado como projeto principal.

---

## 🗺️ Próximos passos

Para concluir e melhorar o registro do laboratório:

* criar a branch `my-first-branch`;
* concluir as atividades liberadas pelo workflow;
* criar o primeiro commit;
* abrir uma pull request;
* realizar o merge;
* registrar a conclusão no README;
* adicionar uma captura da pull request;
* documentar os principais aprendizados;
* remover instruções internas do template após a conclusão.

---

## 🎓 Contexto educacional

Laboratório realizado por meio do **GitHub Skills**, plataforma oficial de cursos práticos do GitHub.

O exercício foi criado para apresentar os fundamentos da plataforma a estudantes e usuários iniciantes.

---

## 👨‍💻 Participante

Laboratório realizado por **Ernesto — ONestoDev**.

[![GitHub](https://img.shields.io/badge/GitHub-ONestoDev-181717?style=for-the-badge\&logo=github)](https://github.com/ONestoDev)

---

## 📄 Créditos e licença

O conteúdo original do curso foi desenvolvido pelo GitHub Skills.

Este repositório utiliza materiais, imagens, workflows e instruções pertencentes ao projeto original.

Consulte a licença presente no repositório para verificar os termos aplicáveis.
