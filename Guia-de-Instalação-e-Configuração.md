# 🛠️ Guia de Instalação e Configuração

Siga os passos abaixo para configurar o ambiente de desenvolvimento e executar a solução completa do **SIGA-TCC** localmente.

## 📋 Pré-requisitos
Antes de iniciar, certifique-se de ter instalado em sua máquina:
* **SDK do .NET 9** (Versão mais recente).
* **SQL Server** (LocalDB, Express ou via container Docker).
* **Visual Studio 2022** (com a carga de trabalho de desenvolvimento web selecionada) ou VS Code.

---

## ⚙️ Passo a Passo para Execução

### 1. Clonar o Repositório
Abra o seu terminal e clone o projeto para o seu diretório local:
```bash
git clone [https://github.com/SEU_USUARIO/SIGA-TCC.git](https://github.com/SEU_USUARIO/SIGA-TCC.git)
cd SIGA-TCC
```

### 2. Configurar a String de Conexão
Abra o arquivo TccManager.Api/appsettings.json e localize a chave ConnectionStrings. Ajuste o parâmetro para apontar para o seu servidor SQL Server local:
```json
"ConnectionStrings": {
  "DefaultConnection": "Server=(localdb)\\mssqllocaldb;Database=TccManager;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```

### 3. Aplicar as Migrations (Criação do Banco de Dados)
Com a connection string configurada, abra o Console do Gerenciador de Pacotes no Visual Studio e execute os comandos para gerar as tabelas automaticamente através do Entity Framework Core:
```bash
# Certifique-se de selecionar o projeto TccManager.Api como Projeto Inicial
Update-Database -Project TccManager.Api
```

### 4. Inserção de Dados Iniciais (Seed Manual via SQL)
Como o sistema opera sob rígidos níveis de permissão baseados em papéis de autenticação, é necessário criar um usuário de primeiro acesso com permissões de Coordenador para gerenciar os dados.

Abra o SQL Server Management Studio (SSMS) ou o gerenciador do Visual Studio, conecte-se na base de dados `TccManager` recém-criada e execute o script SQL abaixo para inserir um Coordenador e um Professor de testes:
```sql 
USE [TccManager];
GO

-- Inserindo um Coordenador (Tipo = 2, Ativo = 1)
INSERT INTO [dbo].[Usuarios] ([Nome], [Email], [Senha], [Tipo], [Ativo], [LimiteOrientandos], [AceitandoOrientandos])
VALUES ('Coordenador Geral', 'coordenador@siga.com', 'Admin123!', 2, 1, 0, 0);

-- Inserindo um Professor/Orientador de Testes (Tipo = 1, Ativo = 1)
INSERT INTO [dbo].[Usuarios] ([Nome], [Email], [Senha], [Tipo], [Ativo], [LimiteOrientandos], [AceitandoOrientandos])
VALUES ('Prof. Dr. Alexandre Silva', 'alexandre.silva@siga.com', 'Prof123!', 1, 1, 5, 1);
GO
```
(Nota de desenvolvimento: Temporariamente, as senhas estão em texto aberto para testes locais. Em ambiente de staging/produção, devem ser aplicadas funções de Hash criptográfico no interceptor do repositório).

### 5. Rodar a Aplicação

No Visual Studio:
1. Clique com o botão direito na solução e selecione "Configurar Projetos de Inicialização...".
2. Marque a opção "Múltiplos projetos de inicialização".
3. Defina o `TccManager.Api` e o `TccManager.Client` com a ação "Iniciar".
4. Pressione `F5`.

O navegador abrirá automaticamente a SPA do Blazor. Utilize as credenciais cadastradas no script SQL acima para realizar seus testes!