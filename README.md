# GestãoHub: Agilidade Técnica em Microequipes 🚀

Este repositório contém o código-fonte do **GestãoHub** (Sistema de Gestão de Voluntariado), desenvolvido como estudo de caso prático para o artigo técnico: *"AGILIDADE TÉCNICA EM MICROEQUIPES: O IMPACTO DE FRAMEWORKS BATTERIES-INCLUDED NA REDUÇÃO DO TIME-TO-MARKET DE MVPS"*.

## 🎯 Sobre o Projeto

O atual cenário de desenvolvimento de software exige validação rápida de hipóteses de negócio. Para desenvolvedores autônomos (*Solo Developers*) e microequipes de TI, os rituais ágeis clássicos (Scrum, SAFe) podem gerar gargalos burocráticos. 

Este projeto demonstra, na prática, como a "Agilidade Técnica" — focada na escolha estratégica de frameworks *Batteries-Included* e na arquitetura de **Monolito Modular** — é capaz de reduzir o tempo de desenvolvimento de MVPs em até **91%**, democratizando a segurança e a escalabilidade de nível corporativo.

## 🛠️ Stack Tecnológica e Arquitetura

*   **Linguagem:** Python 3.12+
*   **Framework Full-Stack:** Django 5.0 (LTS) seguindo o padrão MVT (Model-View-Template).
*   **Frontend Automático (SSR):** Bootstrap 5 integrado via `django-crispy-forms` para design responsivo e acessível sem overhead de bibliotecas JS complexas (React/Angular).
*   **Backoffice Corporativo:** Interface administrativa gerada automaticamente e modernizada com **Django Jazzmin**.
*   **Banco de Dados:** SQLite (Desenvolvimento) / PostgreSQL (Produção).

## 🖥️ Interfaces do Sistema

As interfaces públicas utilizam Bootstrap 5 e compartilham a navegação e o rodapé definidos em [templates/base.html](templates/base.html). O backoffice utiliza o Django Admin com o tema Jazzmin.

As capturas abaixo mostram as telas reais da aplicação em execução. Os registros exibidos no painel administrativo são fictícios, usados apenas para demonstração.

| Interface | Rota | Acesso | Funcionalidade |
| :--- | :--- | :--- | :--- |
| Cadastro de voluntários | `/` | Público | Preenchimento e envio do perfil do voluntário. |
| Confirmação de cadastro | `/sucesso/` | Público | Exibição da mensagem de conclusão e retorno ao início. |
| Autenticação | `/auth/login/` | Colaboradores com credenciais | Login com usuário e senha para acesso ao sistema. |
| Painel administrativo | `/admin/` | Usuários ativos com acesso à equipe (`is_staff`) e permissões adequadas | Gestão dos voluntários cadastrados. |

### Cadastro de voluntários

![Tela de cadastro de voluntários com formulário e diretrizes](docs/images/cadastro-voluntarios.png)

A tela **Portal de Integração de Voluntários** apresenta as diretrizes e o formulário com nome completo, CPF, data de nascimento, e-mail, telefone, área de atuação e experiências prévias. As áreas disponíveis são Saúde, Educação, Logística, Tecnologia e Comunicação e Marketing. Após o envio válido pelo botão **Submeter Cadastro**, o sistema salva o perfil e redireciona para a confirmação.

Template: [cadastro.html](templates/voluntarios/cadastro.html).

### Confirmação de cadastro

![Tela de confirmação após o cadastro de um voluntário](docs/images/cadastro-sucesso.png)

A tela **Cadastro Realizado!** confirma a conclusão do cadastro e disponibiliza o botão **Retornar ao Início** para voltar ao formulário.

Template: [sucesso.html](templates/voluntarios/sucesso.html).

### Autenticação

![Tela de autenticação com campos de usuário e senha](docs/images/autenticacao.png)

A tela **Autenticação**, acessível pelo botão **Acesso Restrito** na navegação, solicita usuário e senha. Após um login válido, o usuário é redirecionado para `/admin/`, onde se aplicam as permissões administrativas. A tela também oferece um link para retornar ao portal público.

Template: [login.html](templates/registration/login.html).

### Painel administrativo

![Página inicial do painel administrativo Django com Jazzmin](docs/images/painel-administrativo.png)

![Listagem de voluntários com busca e filtros no painel administrativo](docs/images/gestao-voluntarios.png)

O backoffice permite consultar e gerenciar voluntários conforme as permissões do usuário. A listagem exibe nome completo, e-mail, área de atuação, situação ativa e data de cadastro, com os registros mais recentes primeiro. Há busca por nome ou e-mail e filtros por área de atuação e situação ativa.

Para usuários autenticados, a navegação do portal apresenta os botões **Backoffice** e **Sair**.

Configuração: [admin.py](voluntarios/admin.py).

## 📊 Análise de Resultados Técnicos

A aplicação da filosofia *Lean Software Development* na construção deste sistema provou que automatizar componentes de infraestrutura (ORM, proteção CSRF/XSS, validação de formulários) permite o foco exclusivo na regra de negócio.

| Funcionalidade | Desenvolvimento Tradicional | Framework Django | Ganho de Eficiência |
| :--- | :--- | :--- | :--- |
| Configuração de Banco de Dados | 6h | 0,5h (ORM) | **91%** |
| Sistema de Login/Autenticação | 12h | 1h (Auth nativo) | **91%** |
| Painel Administrativo (Backend) | 30h | 0,5h (Admin+Jazzmin) | **98%** |
| Interface de Usuário (Frontend) | 20h | 3h (Bootstrap+Crispy)| **85%** |
| **Tempo Total Estimado** | **78 horas** | **7 horas** | **~91%** |

## 🚀 Como Executar o Projeto Localmente

### Pré-requisitos

* Python 3.12 ou superior, com `pip` e o módulo `venv` disponíveis.
* Git instalado para clonar o repositório.
* Conexão com a internet para instalar as dependências e carregar Bootstrap, ícones e fontes utilizados pelas telas.

O ambiente local utiliza SQLite, já incluído no Python. As configurações de desenvolvimento estão em [core/settings.py](core/settings.py); não é necessário configurar um servidor de banco de dados ou criar um arquivo `.env`.

### 1. Baixar o projeto

```bash
git clone https://github.com/JacksonRicardo/sistema-voluntarios-agil.git
cd sistema-voluntarios-agil
```

Se você já baixou o projeto, abra o terminal na pasta que contém o arquivo `manage.py` e continue a partir do próximo passo.

### 2. Criar e ativar o ambiente virtual

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Se o comando `python` não estiver disponível no Windows, utilize `py` para criar o ambiente: `py -m venv .venv`.

**Linux/macOS:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Após a ativação, utilize `python` nos comandos seguintes.

### 3. Instalar as dependências

```bash
python -m pip install -r requirements.txt
```

Esse comando instala Django, Django Jazzmin, Django Crispy Forms e Crispy Bootstrap 5.

### 4. Preparar o banco de dados

```bash
python manage.py migrate --run-syncdb
```

O comando aplica as migrações dos componentes do Django e cria as tabelas do app `voluntarios`, que ainda não possui arquivos de migração no repositório. O banco local é o arquivo `db.sqlite3` na raiz do projeto; tabelas existentes e seus registros são preservados.

### 5. Criar um administrador

```bash
python manage.py createsuperuser
```

Informe o nome de usuário, o e-mail e a senha solicitados no terminal. A senha não aparece enquanto é digitada. Utilize essas credenciais para acessar o painel administrativo. Se você já possui um administrador, pode reutilizar sua conta.

### 6. Iniciar o sistema

```bash
python manage.py runserver
```

Mantenha o terminal aberto e acesse as páginas no navegador:

| Página | Endereço local |
| :--- | :--- |
| Cadastro de voluntários | <http://127.0.0.1:8000/> |
| Login | <http://127.0.0.1:8000/auth/login/> |
| Painel administrativo | <http://127.0.0.1:8000/admin/> |

Para conferir o fluxo, cadastre um voluntário pela página inicial. Após a confirmação, entre no painel com a conta criada e abra **Voluntarios** para consultar o registro.

Para parar o servidor, pressione `Ctrl+C`. Nas próximas execuções, entre na pasta do projeto, ative o ambiente virtual e execute `python manage.py runserver`. Para sair do ambiente virtual, utilize `deactivate`.

### Problemas comuns

* **O PowerShell bloqueia `Activate.ps1`:** execute os comandos diretamente com o Python do ambiente virtual, sem ativá-lo. Por exemplo: `.\.venv\Scripts\python.exe -m pip install -r requirements.txt` e `.\.venv\Scripts\python.exe manage.py runserver`. Use esse mesmo executável nos comandos de banco de dados e de criação do administrador.
* **`ModuleNotFoundError` para `django`, `jazzmin` ou `crispy_forms`:** confira se está usando o ambiente virtual e execute novamente `python -m pip install -r requirements.txt`.
* **Erro `no such table`:** pare o servidor e execute `python manage.py migrate --run-syncdb` antes de iniciá-lo novamente.
* **Porta 8000 em uso:** execute `python manage.py runserver 8001` e acesse <http://127.0.0.1:8001/>.
