# 🏛️ Arquitetura e Modelagem do Banco de Dados

O **SIGA-TCC** foi desenvolvido utilizando uma arquitetura distribuída e fortemente tipada baseada em projetos segregados dentro de uma única solução .NET, garantindo o reuso de código e a separação de responsabilidades.

## 🗂️ Estrutura da Solução
A arquitetura do projeto está dividida em três projetos principais:

1.  **`TccManager.Api` (Backend):** * Construído com **ASP.NET Core Web API** no **.NET 9**.
    * Responsável pela exposição de endpoints REST seguros, processamento das regras de negócio, persistência de dados via Entity Framework Core e gerenciamento de uploads físicos (atas, arquivos de TCC).
    * Segurança implementada via **JWT Bearer Authentication**.
2.  **`TccManager.Shared` (Camada de Domínio Compartilhada):**
    * Biblioteca de classes (.NET Standard/Core) contendo as entidades de domínio (Models), Enums do sistema e os Objetos de Transferência de Dados (DTOs).
    * Compartilhada diretamente entre o Backend e o Frontend, eliminando duplicidade de código de validação.
3.  **`TccManager.Client` (Frontend):**
    * Aplicação SPA (Single Page Application) construída em **Blazor WebAssembly (WASM)**.
    * Interface rica e responsiva renderizada nativamente no navegador utilizando o framework CSS **Bootstrap**.

---

## 🗄️ Modelagem de Dados (Entidades Principais)

O banco de dados relacional foi construído utilizando a abordagem *Code-First* do Entity Framework Core integrado ao **SQL Server**. Abaixo estão mapeadas as principais tabelas e propriedades do ecossistema:

### 👤 Usuarios
Centraliza os dados de todos os atores internos do sistema (Alunos, Professores e Coordenadores).
* `Id` (int, PK)
* `Nome` (string)
* `Email` (string, Unique)
* `Senha` (string - Hash)
* `Tipo` (Enum: *Aluno = 0, Professor = 1, Coordenador = 2*)
* `Ativo` (bool)
* `LimiteOrientandos` (int - Padrão: 5. *Exclusivo para Professores*)
* `AceitandoOrientandos` (bool - *Exclusivo para Professores*)

### 📝 Tccs
Representa o ciclo de vida do projeto de TCC.
* `Id` (int, PK)
* `Titulo` (string)
* `Resumo` (string)
* `AlunoId` (int, FK -> Usuarios)
* `OrientadorId` (int, FK, Nullable -> Usuarios)
* `Status` (Enum: *Pendente, Aprovado, EmAndamento, AguardandoDefesa, Realizado, Finalizado*)
* `DataCriacao` (DateTime)

### 📂 Entregas
Registra os arquivos submetidos pelo aluno (propostas, versões parciais e versão final).
* `Id` (int, PK)
* `TccId` (int, FK -> Tccs)
* `ArquivoCaminho` (string - Caminho físico do PDF no servidor)
* `DataEntrega` (DateTime)
* `Tipo` (Enum: *Parcial, Final*)

### 🗓️ Bancas
Mapeia o evento físico/virtual de defesa do trabalho acadêmico.
* `Id` (int, PK)
* `TccId` (int, FK -> Tccs)
* `DataHora` (DateTime)
* `Local` (string - Sala física ou link do Teams)
* `NotaFinal` (decimal, Nullable)
* `AtaCaminho` (string, Nullable - Caminho do upload do PDF da ata assinada)

### 👥 BancaAvaliadores (Tabela Associativa N:N)
Gerencia a alocação de avaliadores para uma banca, suportando de forma flexível tanto professores internos quanto especialistas do mercado.
* `Id` (int, PK)
* `BancaId` (int, FK -> Bancas)
* `ProfessorId` (int, FK, Nullable -> Usuarios)
* `MembroExternoId` (int, FK, Nullable -> MembrosExternos)

### 🏢 MembrosExternos
Armazena dados de profissionais ou professores convidados de outras instituições que não possuem conta de login no sistema.
* `Id` (int, PK)
* `Nome` (string)
* `Email` (string)
* `Instituicao` (string)