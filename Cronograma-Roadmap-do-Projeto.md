# Cronograma e Roadmap do Projeto Omini (Proposta Inicial)

## Introdução

Este documento apresenta uma proposta inicial de cronograma e roadmap para o desenvolvimento do Projeto Omini. Considerando o contexto acadêmico da disciplina de Engenharia de Software e a colaboração com o Tecnopark de Viçosa, este roadmap visa organizar as entregas e marcos principais do projeto. As datas específicas e a granularidade das tarefas podem ser ajustadas pela equipe de desenvolvimento.

Este é um artefato vivo e deve ser atualizado conforme o projeto avança e novas informações ou prioridades surgem.

## Fases do Projeto (Sugestão)

Propomos dividir o projeto nas seguintes fases principais:

**Fase 1: Planejamento e Análise (Concluída em parte com a documentação inicial)**
*   **Atividades:**
    *   Levantamento e detalhamento de requisitos (Especificação de Requisitos, Histórias de Usuário).
    *   Análise do problema e definição do escopo do projeto.
    *   Definição da arquitetura inicial do sistema.
    *   Criação da documentação base (Wiki inicial, Visão Geral, etc.).
    *   Configuração inicial do ambiente de desenvolvimento e repositório.
*   **Entregas:** Documento de Especificação de Requisitos, Histórias de Usuário, Documentação da Wiki (Visão Geral, Arquitetura, Modelo de Dados, Requisitos Funcionais/Não Funcionais, Guias).
*   **Status:** Em andamento/Concluída (esta fase de documentação está sendo finalizada).

**Fase 2: Desenvolvimento do Backend - Núcleo (Sprint 1 / Iteração 1)**
*   **Foco:** Implementação das funcionalidades centrais do backend.
*   **Atividades:**
    *   Configuração do projeto Spring Boot.
    *   Implementação do Modelo de Dados (Entidades JPA).
    *   Desenvolvimento dos Repositórios (Spring Data JPA).
    *   Implementação dos Serviços para CRUD de Produtos (RF01).
    *   Implementação dos Serviços para Gerenciamento de Usuários e Autenticação (RF06, RF07).
    *   Criação dos Endpoints da API RESTful para as funcionalidades acima.
    *   Configuração inicial do Spring Security (JWT).
    *   Testes unitários e de integração para as funcionalidades desenvolvidas.
*   **Entregas:** API funcional para gerenciamento de produtos e usuários.
*   **Duração Estimada:** (A ser definida pela equipe - ex: 2-3 semanas)

**Fase 3: Desenvolvimento do Frontend - Base e Gerenciamento de Produtos (Sprint 2 / Iteração 2)**
*   **Foco:** Criação da estrutura base do frontend e interface para gerenciamento de produtos.
*   **Atividades:**
    *   Configuração do projeto React com TypeScript e Vite.
    *   Implementação da estrutura de layout principal (navegação, header, footer).
    *   Criação dos componentes de UI para listagem, cadastro, edição e visualização de produtos.
    *   Integração com os endpoints da API de Produtos (RF01).
    *   Implementação da tela de Login e integração com a autenticação do backend (RF06).
    *   Testes de componentes.
*   **Entregas:** Interface funcional para login e gerenciamento de produtos.
*   **Duração Estimada:** (A ser definida pela equipe - ex: 2-3 semanas)

**Fase 4: Desenvolvimento do Backend e Frontend - Movimentação de Estoque e Alertas (Sprint 3 / Iteração 3)**
*   **Foco:** Implementação das funcionalidades de movimentação de estoque e alertas.
*   **Atividades (Backend):**
    *   Desenvolvimento dos Serviços e Endpoints para registro de entrada e saída de estoque (RF02).
    *   Implementação da lógica para geração automática de alertas (estoque mínimo, validade próxima) (RF03).
    *   Testes unitários e de integração.
*   **Atividades (Frontend):**
    *   Criação das interfaces para registrar entrada e retirada de produtos (RF02).
    *   Desenvolvimento da interface para visualização de alertas (RF03).
    *   Integração com os respectivos endpoints da API.
    *   Testes de componentes e integração.
*   **Entregas:** Funcionalidades de movimentação de estoque e alertas implementadas no backend e frontend.
*   **Duração Estimada:** (A ser definida pela equipe - ex: 2-3 semanas)

**Fase 5: Desenvolvimento do Backend e Frontend - Relatórios e Fornecedores (Sprint 4 / Iteração 4)**
*   **Foco:** Implementação das funcionalidades de relatórios e gerenciamento de fornecedores.
*   **Atividades (Backend):**
    *   Desenvolvimento dos Serviços e Endpoints para geração de relatórios (RF04).
    *   Implementação dos Serviços e Endpoints para CRUD de Fornecedores (RF05).
    *   Testes unitários e de integração.
*   **Atividades (Frontend):**
    *   Criação das interfaces para visualização e filtragem de relatórios (RF04).
    *   Desenvolvimento das interfaces para cadastro, listagem e edição de fornecedores (RF05).
    *   Integração com os respectivos endpoints da API.
    *   Testes de componentes e integração.
*   **Entregas:** Funcionalidades de relatórios e gerenciamento de fornecedores implementadas.
*   **Duração Estimada:** (A ser definida pela equipe - ex: 2-3 semanas)

**Fase 6: Testes Finais, Refinamento e Documentação Final (Sprint 5 / Iteração 5)**
*   **Foco:** Testes abrangentes, correção de bugs, refinamento da usabilidade e finalização da documentação.
*   **Atividades:**
    *   Execução de testes de sistema e testes de aceitação do usuário (UAT) com base nas Histórias de Usuário.
    *   Correção de bugs identificados.
    *   Revisão e melhoria da usabilidade da interface.
    *   Revisão e finalização de toda a documentação do projeto (Wiki, README, comentários de código).
    *   Preparação para a apresentação/entrega final do projeto.
*   **Entregas:** Versão estável do sistema, documentação finalizada, relatório de testes.
*   **Duração Estimada:** (A ser definida pela equipe - ex: 1-2 semanas)

## Roadmap Visual (Exemplo Simplificado)

| Fase                                                              | Duração Estimada | Entregas Principais                                                                 |
| :---------------------------------------------------------------- | :--------------- | :---------------------------------------------------------------------------------- |
| **Fase 1:** Planejamento e Análise                                | Concluída        | Documentação de Requisitos, Arquitetura, Wiki Base                                  |
| **Fase 2:** Backend - Núcleo (Produtos, Usuários)                 | 2-3 Semanas      | API para CRUD de Produtos e Usuários, Autenticação                                  |
| **Fase 3:** Frontend - Base e Gerenciamento de Produtos           | 2-3 Semanas      | Interface para Login e CRUD de Produtos                                             |
| **Fase 4:** Backend/Frontend - Movimentação de Estoque e Alertas  | 2-3 Semanas      | Funcionalidades de Movimentação de Estoque e Alertas (API e UI)                     |
| **Fase 5:** Backend/Frontend - Relatórios e Fornecedores          | 2-3 Semanas      | Funcionalidades de Relatórios e Gerenciamento de Fornecedores (API e UI)            |
| **Fase 6:** Testes Finais, Refinamento e Documentação             | 1-2 Semanas      | Sistema estável, Documentação final, Relatório de Testes                            |

**(Nota:** Este roadmap é uma sugestão e deve ser adaptado pela equipe do projeto. As durações são apenas estimativas e podem variar significativamente.)**

## Próximos Passos para a Equipe

1.  **Revisar e Ajustar este Roadmap:** A equipe de desenvolvimento deve discutir e refinar este cronograma, definindo prazos mais precisos para cada fase e sprint, considerando a disponibilidade dos membros e a complexidade das tarefas.
2.  **Quebrar as Fases em Tarefas Menores:** Para cada fase/sprint, detalhar as atividades em tarefas menores que possam ser atribuídas e acompanhadas no quadro de tarefas do GitHub (Issues e Projects).
3.  **Definir Marcos (Milestones):** Criar marcos no GitHub para representar as entregas principais de cada fase ou sprint.
4.  **Acompanhamento Contínuo:** Realizar reuniões periódicas (ex: daily stand-ups, reuniões semanais de sprint) para acompanhar o progresso, identificar impedimentos e ajustar o planejamento conforme necessário.

Este cronograma e roadmap servirão como um guia para o desenvolvimento do Projeto Omini, ajudando a manter o foco e a garantir que as entregas sejam realizadas de forma organizada e dentro das expectativas da disciplina e dos stakeholders.