# Genesis - Gerador de projetos de extras para o NVDA

* **Autor:** Edilberto Fonseca <edilberto.fonseca@outlook.com>
* **Licença:** [GPL 2](https://www.gnu.org/licenses/gpl-2.0.html)
* **Versão:** 2026.1.1

## Descrição

O Genesis é um extra para o NVDA concebido para simplificar a criação de projetos de extras para o NVDA.

Disponibiliza uma interface gráfica totalmente acessível, que permite aos programadores definir os metadados iniciais do projeto e gerar automaticamente a estrutura necessária para começar a desenvolver um novo extra.

Opcionalmente, o Genesis pode criar um repositório remoto no GitHub utilizando o modelo oficial da comunidade NVDA. Quando esta opção está ativada, o projeto também pode ser publicado automaticamente no repositório recém-criado.

A estrutura do projeto gerado baseia-se no modelo oficial de extras da comunidade NVDA:

[https://github.com/nvaccess/addonTemplate](https://github.com/nvaccess/addonTemplate)

## Principais funcionalidades

* Interface gráfica intuitiva e acessível.
* Geração automática da estrutura inicial do projeto do extra.
* Preenchimento automático dos metadados essenciais do projeto.
* Opção para incluir pastas de documentação e de localização.
* Opção para clonar o repositório oficial do NVDA.
* Integração opcional com o GitHub para criação e publicação de repositórios.
* Painel de definições próprio no NVDA.
* Armazenamento seguro dos tokens de acesso do GitHub através do Gestor de Credenciais do Windows.

## Público-alvo

O Genesis destina-se a:

* Principiantes que pretendem criar o seu primeiro extra para o NVDA.
* Programadores experientes que pretendem acelerar a configuração inicial de novos projetos.

## Requisitos

### Para utilizar o Genesis

Não é necessário qualquer software ou ferramenta externa. O extra é executado diretamente no NVDA.

### Para desenvolver o extra gerado

Recomendam-se as seguintes ferramentas:

* **Python 3.13:** recomenda-se a versão de 64 bits.
  [https://www.python.org/downloads/windows/](https://www.python.org/downloads/windows/)

* **Git:** necessário para as operações com repositórios.
  [https://git-scm.com/](https://git-scm.com/)

* **SCons 4.5.2 ou posterior:** ferramenta de automatização da compilação.

  ```bash
  pip install scons
  ```

* **GNU Gettext:** necessário para compilar os ficheiros de tradução.
  [https://gnuwin32.sourceforge.net/downlinks/gettext.php](https://gnuwin32.sourceforge.net/downlinks/gettext.php)

* **Markdown 3.3.0 ou posterior:** dependência opcional para funcionalidades relacionadas com a documentação.

  ```bash
  pip install markdown
  ```

## Integração com o GitHub

A integração com o GitHub é opcional. Quando está ativada, o Genesis pode:

* Criar um novo repositório remoto utilizando o modelo oficial de extras para o NVDA.
* Clonar o repositório recém-criado para a pasta de destino selecionada.
* Gerar a estrutura do projeto do extra.
* Preencher os ficheiros de configuração e os metadados do projeto.
* Fazer commit e push das alterações geradas para o repositório remoto.

A publicação remota depende das definições configuradas em:

**`NVDA > Preferências > Definições > Genesis`**

Esta secção permite ativar ou desativar a publicação no GitHub e configurar o proprietário do repositório, que pode ser um utilizador ou uma organização do GitHub.

Também pode configurar a visibilidade do repositório, escolhendo se deve ser público ou privado.

Quando a publicação no GitHub está desativada:

* Não é pedida autenticação.
* Não é criado nem modificado nenhum repositório no GitHub.
* O projeto é gerado apenas localmente.

## Autenticação no GitHub

Para criar e publicar repositórios no GitHub, o Genesis utiliza um token de acesso pessoal (Personal Access Token, PAT).

Quando a opção **Permitir publicar o repositório no GitHub** está ativada, o Genesis verifica se já existe um token guardado no Gestor de Credenciais do Windows.

Se não houver nenhum token registado, é apresentada uma caixa de diálogo de autenticação para que possa introduzir e validar as suas credenciais antes de continuar a criação do projeto.

Após a validação, o token é guardado no **Gestor de Credenciais do Windows**. Não é guardado nas definições do NVDA nem incluído nos ficheiros do projeto gerado.

Se já existir um token guardado, o Genesis obtém-no automaticamente durante o processo de criação e publicação, sem voltar a pedir autenticação.

### Como gerar um token do GitHub

1. Abra a página de definições de tokens do GitHub:
   [https://github.com/settings/tokens](https://github.com/settings/tokens)

2. Escolha o tipo de token adequado:
   * **Fine-grained personal access tokens** (tokens de acesso pessoal detalhados): permitem configurar permissões específicas e restringir o acesso a repositórios selecionados.
   * **Tokens (classic)** (tokens clássicos): utilizam um modelo de permissões mais abrangente.

3. Introduza um nome para identificar o token.
4. Configure o prazo de validade pretendido.
5. Conceda as permissões necessárias para criar e publicar repositórios.
6. Gere o token e copie o respetivo valor.
7. Introduza o token na caixa de diálogo de autenticação apresentada pelo Genesis.

**Importante:** as permissões necessárias dependem do tipo de token e das operações a realizar. O token tem de permitir a criação de repositórios e a publicação de ficheiros no GitHub.

### Segurança do token

* O token é guardado no Gestor de Credenciais do Windows.
* O Genesis não guarda o token nas definições do NVDA.
* O token não é incluído nos ficheiros do projeto gerado.
* O extra só obtém o token quando é necessário para operações no GitHub.
* O token pode ser revogado em qualquer momento nas definições da sua conta do GitHub.

## Instalação

### Através da Loja de extras

1. Abra o NVDA.
2. Vá a **Ferramentas > Loja de extras**.
3. Abra o separador **Disponíveis**.
4. Pesquise por **Genesis**.
5. Selecione o extra e escolha **Instalar**.
6. Reinicie o NVDA, se lhe for pedido.

### Instalação manual

1. Visite o repositório oficial do Genesis:
   [https://github.com/EdilbertoFonseca/genesis](https://github.com/EdilbertoFonseca/genesis)

2. Transfira o ficheiro `genesis.nvda-addon` a partir da secção *Releases*.

3. Localize o ficheiro transferido e prima Enter para iniciar a instalação.

4. Siga as instruções apresentadas pelo NVDA.

5. Reinicie o NVDA, se necessário.

## Características técnicas

* Utiliza como base o modelo oficial de extras para o NVDA.
* Gera projetos compatíveis com o sistema de compilação oficial.
* Permite criar projetos locais sem necessidade de autenticação.
* Disponibiliza integração opcional com o GitHub.
* Aplica automaticamente os metadados do projeto ao ficheiro `buildVars.py`.
* Utiliza o Gestor de Credenciais do Windows para guardar em segurança os tokens de acesso do GitHub.
* Organiza a estrutura do projeto de acordo com as convenções do modelo oficial.

## Atalhos de teclado

| Atalho             | Ação                                 |
| ------------------ | ------------------------------------ |
| NVDA+Alt+G         | Abre o Genesis.                      |
| Alt+G              | Gera um novo projeto.                |
| Alt+K              | Abre a gestão de tokens              |
| Alt+L              | Limpa todos os campos.               |
| Alt+N              | Clona o repositório oficial do NVDA. |
| Alt+D              | Abre as definições                   |
| Alt+A, ou   Escape | Fecha o Genesis.                     |

## Tradução

As traduções deste extra são geridas através do [projeto NVDA Add-ons no Crowdin](https://crowdin.com/project/nvdaaddons).

Para contribuir com uma tradução:

1. Crie uma conta no Crowdin.
2. Junte-se à equipa do idioma correspondente, se necessário.
3. Traduza diretamente no Crowdin as cadeias disponíveis da interface e da documentação.

Também pode utilizar o Poedit para trabalhar localmente com ficheiros `.po` e `.xliff`.

As traduções concluídas são sincronizadas com o repositório do extra através do fluxo de localização.

Em caso de dúvidas ou se precisar de ajuda, junte-se à [lista de discussão de traduções do NVDA](https://groups.io/g/nvda-translations).
