# ANARG - Controle Financeiro

Sistema web para controle de finanças pessoais, desenvolvido em **PHP** com banco de dados **MySQL**. Permite que usuários se cadastrem, façam login, registrem gastos, definam metas financeiras, visualizem relatórios e gerenciem seu perfil.

## 📋 Funcionalidades

- **Cadastro e login de usuários** com senha criptografada (`password_hash`)
- **Dashboard de gastos**: adicionar, editar e excluir despesas por categoria
- **Metas financeiras**: criar metas, adicionar valores e acompanhar progresso com barra visual
- **Relatórios**: resumo de receitas, despesas, saldo e gráfico de gastos por categoria (via Chart.js)
- **Perfil do usuário**: upload de foto, exibição de dados pessoais
- **Modo escuro** (dark mode) com persistência via `localStorage`
- **Logout seguro** com destruição de sessão

## 🛠️ Tecnologias utilizadas

- **PHP** (com extensão MySQLi e *prepared statements*)
- **MySQL** para persistência de dados
- **HTML5 / CSS3**
- **JavaScript** (vanilla)
- **Chart.js** para gráficos de relatórios
- **Font Awesome** para ícones

## 📁 Estrutura do projeto

```
├── anarg_database.sql     # Script de criação do banco de dados
├── conexao.php            # Conexão com o banco (mysqli)
│
├── index.html             # Página inicial (landing page)
├── cadastro.html           # Formulário de cadastro
├── cadastro.php            # Processa o cadastro de novos usuários
├── login.html               # Formulário de login
├── login.php                 # Processa a autenticação
├── logout.php                 # Encerra a sessão do usuário
│
├── home.php                # Página inicial pós-login
├── dashboard.php           # Painel de gastos (adicionar/listar)
├── salvar_gasto.php         # Insere um novo gasto no banco
├── editar_gasto.php         # Formulário de edição de gasto
├── excluir_gasto.php        # Remove um gasto
│
├── metas.php                # CRUD de metas financeiras
├── relatorios.php            # Relatórios e gráficos financeiros
├── perfil.php                # Perfil do usuário
├── upload_foto.php           # Upload de foto de perfil
│
└── script.js                 # Scripts do front-end (dark mode, upload de foto, etc.)
```

## ⚙️ Instalação e configuração

### Pré-requisitos
- PHP 7.4+ com extensão `mysqli` habilitada
- MySQL ou MariaDB
- Servidor local (XAMPP, WAMP, Laragon ou similar)

### Passo a passo

1. **Clone ou copie os arquivos** para a pasta do seu servidor local (ex.: `htdocs` no XAMPP).

2. **Crie o banco de dados** executando o script SQL:
   ```bash
   mysql -u root -p < anarg_database.sql
   ```

3. **Configure a conexão** em `conexao.php`, ajustando usuário, senha e host do MySQL se necessário:
   ```php
   $host = "localhost";
   $usuario = "root";
   $senha = "";
   $banco = "anarg_database";
   ```

4. **Inicie o servidor** (Apache) e acesse:
   ```
   http://localhost/<pasta-do-projeto>/index.html
   ```

## ⚠️ Observações importantes

Durante a análise dos arquivos, foram identificados alguns pontos que precisam de atenção antes de colocar o projeto em produção:

- **Schema do banco incompleto**: o script `anarg_database.sql` não inclui as tabelas `metas` e `transacoes`, nem as colunas `usuario_id`, `telefone`, `data_nascimento` e `foto` (em `usuarios`) e `usuario_id` (em `gastos`), embora sejam usadas nas consultas de `dashboard.php`, `metas.php`, `relatorios.php` e `perfil.php`. É necessário atualizar o script SQL para refletir o schema real usado pela aplicação.
- **`cadastro.php`** usa `$_POST['telefone']` e `$_POST['data_nascimento']` sem defini-los antes, o que vai gerar warnings em PHP 8+.
- **`editar_gasto.php`** envia o formulário para `atualizar_gasto.php`, arquivo que não está presente no projeto.
- **Segurança**: várias páginas (`perfil.php`, `metas.php`) não verificam `isset($_SESSION['id'])` antes de usar a sessão, o que pode causar erros ou acesso indevido caso o usuário não esteja logado.
- **Credenciais do banco** em `conexao.php` estão em texto plano no código — para produção, recomenda-se usar variáveis de ambiente.

## 📄 Licença

© 2026 ANARG - Todos os direitos reservados.
