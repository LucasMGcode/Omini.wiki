# Guia de Instalação e Configuração do Projeto Omini

## Introdução

Este guia fornece as instruções passo a passo para configurar o ambiente de desenvolvimento e executar o projeto Omini localmente. O sistema é composto por um backend desenvolvido em Java com Spring Boot e um frontend em React com TypeScript.

## Pré-requisitos

Antes de iniciar, certifique-se de que você possui as seguintes ferramentas instaladas em sua máquina:

*   **Java Development Kit (JDK):** Versão 21 ou superior.
    *   Você pode verificar sua versão com `java -version`.
    *   Recomendamos o OpenJDK ou o Oracle JDK.
*   **Apache Maven:** Versão 3.9 ou superior (para o backend).
    *   Você pode verificar sua versão com `mvn -version`.
*   **Node.js e npm:**
    *   **Node.js:** Versão 18.x, 20.x ou superior (que inclua npm).
    *   **npm (Node Package Manager):** Geralmente instalado com o Node.js.
    *   Você pode verificar suas versões com `node -v` e `npm -v`.
*   **Git:** Para clonar o repositório.
    *   Você pode verificar sua versão com `git --version`.
*   **Docker (Recomendado):** Para executar o banco de dados SQL Server de forma isolada e simplificada.
    *   Certifique-se de que o Docker Desktop (ou Docker Engine no Linux) esteja instalado e em execução.
*   **IDE de Desenvolvimento (Recomendado):**
    *   Para o Backend (Java/Spring Boot): IntelliJ IDEA, Eclipse IDE for Java EE Developers, ou VS Code com as extensões Java apropriadas.
    *   Para o Frontend (React/TypeScript): VS Code, WebStorm.

## Configuração do Backend (Java Spring Boot)

1.  **Clonar o Repositório:**
    Abra seu terminal ou prompt de comando e clone o repositório do projeto Omini:
    ```bash
    git clone https://github.com/LucasMGcode/Omini.git
    cd Omini
    ```
    (Substitua `https://github.com/LucasMGcode/Omini.git` pela URL correta do seu repositório se for diferente).

2.  **Configurar o Banco de Dados (SQL Server via Docker):**
    A maneira mais fácil de configurar o SQL Server para desenvolvimento é usando Docker. O README do projeto sugere SQL Server 2019 ou 2022.

    *   **Criar um arquivo `docker-compose.yml` (se não existir na raiz do projeto Omini):**
        Crie um arquivo chamado `docker-compose.yml` na raiz do diretório `Omini` com o seguinte conteúdo (ajuste a senha SA_PASSWORD conforme sua preferência):

        ```yaml
        version: '3.8'
        services:
          sqlserver:
            image: mcr.microsoft.com/mssql/server:2019-latest # Ou 2022-latest
            container_name: omini_sqlserver_dev
            environment:
              SA_PASSWORD: "yourStrong(!)Password"
              ACCEPT_EULA: "Y"
            ports:
              - "1433:1433"
            volumes:
              - omini_sqldata:/var/opt/mssql

        volumes:
          omini_sqldata:
        ```

    *   **Iniciar o Contêiner do SQL Server:**
        No terminal, na raiz do projeto `Omini`, execute:
        ```bash
        docker-compose up -d
        ```
        Aguarde alguns instantes para o SQL Server iniciar completamente.

3.  **Criar o Banco de Dados "OminiDB":**
    Após o contêiner do SQL Server estar em execução, você precisará criar o banco de dados `OminiDB`.
    *   **Usando uma ferramenta de Banco de Dados (Recomendado):**
        Conecte-se à instância do SQL Server rodando no Docker (servidor: `localhost`, porta: `1433`, usuário: `sa`, senha: `yourStrong(!)Password` que você definiu no `docker-compose.yml`) usando uma ferramenta como Azure Data Studio, DBeaver, SQL Server Management Studio (SSMS), ou a funcionalidade de banco de dados da sua IDE.
        Execute o seguinte comando SQL para criar o banco:
        ```sql
        CREATE DATABASE OminiDB;
        ```
    *   **Alternativa (via sqlcmd no Docker, mais complexo):**
        Você pode executar o `sqlcmd` dentro do contêiner Docker, mas o uso de uma ferramenta gráfica é mais simples.

4.  **Configurar as Propriedades da Aplicação Backend:**
    Abra o arquivo `src/main/resources/application.properties` (ou `application.yml` se estiver usando YAML) no subdiretório do backend (geralmente a raiz do projeto clonado se ele não tiver uma pasta `backend` separada e o `pom.xml` estiver na raiz).

    Certifique-se de que as seguintes propriedades de datasource estejam configuradas corretamente para apontar para o seu banco de dados SQL Server (ajuste o nome de usuário e senha se você criou um usuário específico dentro do OminiDB, caso contrário, pode usar o `sa` para desenvolvimento local):

    ```properties
    spring.datasource.url=jdbc:sqlserver://localhost:1433;databaseName=OminiDB;encrypt=false;trustServerCertificate=true
    spring.datasource.username=sa
    spring.datasource.password=yourStrong(!)Password
    spring.datasource.driver-class-name=com.microsoft.sqlserver.jdbc.SQLServerDriver

    spring.jpa.hibernate.ddl-auto=update # Para desenvolvimento, 'update' pode criar/atualizar o esquema. Para produção, use 'validate' e gerencie com Flyway.
    spring.jpa.show-sql=true # Opcional: para ver os SQLs gerados no console
    spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.SQLServerDialect

    # Configurações do Flyway (se estiver usando para gerenciar migrações)
    spring.flyway.enabled=true
    # spring.flyway.locations=classpath:db/migration # Local padrão
    ```
    **Nota sobre `encrypt=false;trustServerCertificate=true`:** Essas opções são adicionadas para simplificar a conexão local com o SQL Server via Docker, que pode não ter um certificado SSL configurado por padrão. Para ambientes de produção, a criptografia deve ser habilitada e configurada corretamente.
    **Nota sobre `spring.jpa.hibernate.ddl-auto=update`:** O README menciona `update`. Isso é conveniente para desenvolvimento, pois o Hibernate tentará atualizar o esquema do banco de dados com base nas suas entidades. O README também menciona Flyway, que é a abordagem recomendada para gerenciar migrações de banco de dados de forma controlada, especialmente em ambientes de produção. Se o Flyway estiver configurado e ativo (`spring.flyway.enabled=true`), ele cuidará da criação/atualização do esquema com base nos scripts de migração (geralmente em `src/main/resources/db/migration`).

5.  **Construir e Executar o Backend:**
    *   **Via Maven no Terminal:**
        Navegue até o diretório raiz do projeto Omini (onde está o arquivo `pom.xml`) e execute:
        ```bash
        mvn clean install
        mvn spring-boot:run
        ```
    *   **Via IDE:**
        Importe o projeto Maven na sua IDE (IntelliJ, Eclipse, VS Code). A IDE geralmente detectará a classe principal com a anotação `@SpringBootApplication` e permitirá que você execute a aplicação diretamente.

    O backend deverá iniciar e estar acessível em `http://localhost:8080`.
    A documentação da API (Swagger UI) estará disponível em `http://localhost:8080/swagger-ui.html`.

## Configuração do Frontend (React + TypeScript)

O README do projeto indica que o frontend é um projeto React separado, possivelmente dentro de uma pasta `frontend` ou a ser criado.

1.  **Navegar até o Diretório do Frontend:**
    Se o projeto frontend já existir dentro do repositório clonado (ex: em uma pasta `Omini/frontend`), navegue até ele:
    ```bash
    cd frontend
    ```
    Se o README indica que você precisa criar o projeto frontend (como no exemplo `npm create vite@latest frontend -- --template react`), siga essas instruções primeiro na raiz do `Omini` e depois entre na pasta `frontend` criada.

2.  **Instalar Dependências:**
    Dentro do diretório do frontend, instale as dependências do Node.js:
    ```bash
    npm install
    ```
    O README também menciona a instalação específica do `axios`:
    ```bash
    npm install axios
    ```
    (Verifique o `package.json` para outras dependências que possam precisar ser instaladas, embora `npm install` geralmente cuide de todas elas).

3.  **Configurar a Conexão com a API Backend:**
    O frontend precisará saber o endereço do backend. O README fornece um exemplo de configuração do Axios:
    ```javascript
    // Exemplo: src/services/api.ts ou similar
    import axios from 'axios';

    const api = axios.create({
      baseURL: 'http://localhost:8080/api' // Certifique-se que '/api' é o contexto correto da sua API Spring Boot
    });

    export default api;
    ```
    Verifique no código do frontend onde essa configuração da URL base da API é feita e garanta que aponta para `http://localhost:8080/api` (ou o prefixo correto da sua API Spring Boot, se houver um `server.servlet.context-path` configurado no `application.properties` do backend).

4.  **Executar o Frontend:**
    No diretório do frontend, inicie o servidor de desenvolvimento:
    ```bash
    npm run dev
    ```
    O frontend deverá iniciar e estar acessível em `http://localhost:5173` (ou outra porta indicada pelo Vite no console).

## Verificação

Após seguir todos os passos:

*   O **Backend** deve estar rodando em `http://localhost:8080`.
*   O **Frontend** deve estar rodando em `http://localhost:5173` (ou a porta informada pelo Vite).
*   Você deve conseguir acessar a interface do frontend no seu navegador e interagir com as funcionalidades, que por sua vez farão requisições ao backend.
*   Verifique o console do navegador e o console do terminal onde o backend está rodando para quaisquer erros.

## Solução de Problemas Comuns

*   **Portas em Uso:** Se a porta 8080 ou 5173 (ou a porta do SQL Server 1433) estiverem em uso por outra aplicação, você precisará parar a outra aplicação ou configurar o Omini (ou o SQL Server) para usar portas diferentes.
*   **Conexão com o Banco de Dados:** Verifique as credenciais, o nome do banco de dados, o host e a porta nas configurações do `application.properties`. Certifique-se de que o contêiner do SQL Server está em execução e acessível.
*   **Firewall:** Seu firewall pode estar bloqueando conexões para a porta 1433 (SQL Server) ou para as portas da aplicação. Verifique as configurações do firewall.
*   **Versões de JDK/Maven/Node:** Incompatibilidades de versão podem causar problemas. Garanta que os pré-requisitos de versão estão atendidos.
*   **Variáveis de Ambiente:** Algumas aplicações podem depender de variáveis de ambiente específicas. Verifique a documentação do projeto para tais requisitos.

Este guia deve cobrir os passos essenciais para colocar o projeto Omini em funcionamento no seu ambiente local. Consulte o README original do projeto e os arquivos de configuração para detalhes específicos adicionais.