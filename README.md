# 🎮 GameStatusManager

## 📝 Visão Geral do Projeto

O **GameStatusManager** é uma aplicação moderna desenvolvida para substituir a gestão manual de uma biblioteca de jogos (incluindo o status de "zerado", "em andamento" ou "dropado") em planilhas. Este sistema oferece uma interface web rica e interativa para rastrear, gerenciar e analisar seu progresso em jogos de diferentes plataformas.

A aplicação foca em fornecer *insights* valiosos sobre seus hábitos de jogo através de dashboards analíticos (semelhante ao que foi feito na planilha, mas de forma dinâmica), permitindo a visualização de estatísticas como: distribuição por plataforma, estilos (gêneros), status de conclusão e progressão por ano.

## ✨ Principais Características

* **Rastreamento de Status:** Gerencie o status de cada jogo (Zerado, Em Andamento, Dropado, Aberto, etc.).
* **Análise Detalhada:** Dashboards interativos para visualizar a distribuição de jogos por plataforma, gênero, e estatísticas anuais de conclusão.
* **Gestão de Dados:** Adicione, edite e remova registros de jogos de forma eficiente.
* **Tecnologia Moderna:** Construído com .NET e Blazor para uma experiência de usuário rápida e responsiva.

## ⚙️ Tecnologias Utilizadas

| Componente | Tecnologia | Observações |
| :--- | :--- | :--- |
| **Frontend/UI** | **Blazor WebAssembly/Server** | Criação de uma Single Page Application (SPA) interativa e dinâmica. |
| **Backend/Core** | **.NET 10** | A última versão do framework para performance, segurança e desenvolvimento robusto. |
| **Banco de Dados** | **SQLite** | Solução leve e sem servidor, ideal para o armazenamento de dados local ou de um único usuário. |
| **Padrões de Projeto** | **SOLID e Clean Code** | Garantindo código limpo, testável, manutenível e escalável. |

## 🏗️ Arquitetura e Padrões de Qualidade

Este projeto segue rigorosamente os princípios de **Clean Architecture (Arquitetura Limpa)** e **Domain-Driven Design (DDD)**, apoiados pelos princípios **SOLID**, para garantir uma base de código de alta qualidade:

* **Princípios SOLID:**
    * **S**ingle Responsibility Principle
    * **O**pen/Closed Principle
    * **L**iskov Substitution Principle
    * **I**nterface Segregation Principle
    * **D**ependency Inversion Principle
* **Clean Code:** Foco em nomes claros, funções concisas e alta coesão, facilitando a manutenção e a colaboração futura.

A separação de responsabilidades (Camadas de Apresentação, Aplicação, Domínio e Infraestrutura) tornará o projeto mais robusto e preparado para futuras expansões.

## 🚀 Como Executar o Projeto

### Pré-requisitos

Para rodar o **GameStatusManager**, você precisará ter instalado:

* **.NET 10 SDK** (Instalador disponível no site da Microsoft)
* **Visual Studio 2022** ou **Visual Studio Code** (com a extensão C# e Blazor).

### Instruções

1.  **Clone o Repositório:**
    ```bash
    git clone [URL_DO_SEU_REPOSITORIO]
    cd GameStatusManager
    ```
2.  **Restaure as Dependências:**
    ```bash
    dotnet restore
    ```
3.  **Execute a Aplicação:**
    ```bash
    dotnet run --project [Nome.Do.Projeto.Web]
    ```
    *A aplicação estará acessível em `https://localhost:XXXX`*

## 🤝 Contribuições

Contribuições são bem-vindas! Se você encontrar um bug ou tiver sugestões de novas funcionalidades, por favor, abra uma *Issue* ou submeta um *Pull Request*.

## 📄 Licença

Este projeto está licenciado sob a Licença MIT.
