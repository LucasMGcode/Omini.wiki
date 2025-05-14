# Guia de Contribuição do Projeto Omini

## Introdução

Bem-vindo ao guia de contribuição do Projeto Omini! Estamos entusiasmados com seu interesse em contribuir para o desenvolvimento deste sistema de controle de materiais de laboratório. Este projeto é uma iniciativa acadêmica e sua colaboração é fundamental para o sucesso e aprendizado de todos os envolvidos.

Este guia visa fornecer as diretrizes e informações necessárias para que você possa contribuir de forma eficaz e alinhada com as práticas do projeto.

## Como Contribuir

Existem diversas formas de contribuir para o Projeto Omini, incluindo:

*   **Desenvolvimento de Funcionalidades:** Implementar novas funcionalidades descritas nas Histórias de Usuário e Requisitos Funcionais.
*   **Correção de Bugs:** Identificar e corrigir bugs reportados nas Issues.
*   **Melhoria da Documentação:** Aprimorar a documentação existente na Wiki, no README ou nos comentários do código.
*   **Desenvolvimento de Testes:** Escrever testes unitários, de integração ou de interface para garantir a qualidade do software.
*   **Refatoração de Código:** Melhorar a estrutura e a legibilidade do código existente.
*   **Sugestões e Feedback:** Propor novas ideias, melhorias ou fornecer feedback sobre o projeto.

## Primeiros Passos

1.  **Familiarize-se com o Projeto:**
    *   Leia atentamente a documentação da Wiki, especialmente as seções de [Visão Geral do Projeto](Visao_Geral_do_Projeto.md), [Arquitetura do Sistema](Arquitetura_do_Sistema.md), [Requisitos Funcionais](Requisitos_Funcionais.md) e [Modelo de Dados](Modelo_de_Dados.md).
    *   Explore o código-fonte existente no repositório GitHub.
    *   Configure o ambiente de desenvolvimento local seguindo o [Guia de Instalação e Configuração](Guia_de_Instalacao_e_Configuracao.md).

2.  **Comunicação:**
    *   Utilize a seção de **Issues** do GitHub para discussões técnicas, reporte de bugs e acompanhamento de tarefas.
    *   Para discussões mais amplas ou dúvidas gerais, verifique se há um canal de comunicação definido pela equipe do projeto (ex: grupo de mensagens, reuniões periódicas).

3.  **Escolha uma Tarefa:**
    *   Verifique o **Quadro de Tarefas (Projects)** no GitHub para encontrar tarefas abertas e disponíveis.
    *   Se você tem uma ideia para uma nova funcionalidade ou melhoria, crie uma nova Issue descrevendo sua proposta para discussão com a equipe antes de iniciar a implementação.
    *   Para bugs, verifique se já existe uma Issue reportada. Caso contrário, crie uma nova Issue detalhando o problema.

## Processo de Desenvolvimento

Adotamos um fluxo de trabalho baseado em branches para garantir a organização e a qualidade do código.

1.  **Crie uma Branch para sua Tarefa:**
    *   A partir da branch principal (geralmente `main` ou `develop`), crie uma nova branch para a sua contribuição. Utilize um nome descritivo para a branch, por exemplo:
        *   `feature/HU0X-descricao-funcionalidade` (para novas funcionalidades)
        *   `fix/issue-123-descricao-bug` (para correção de bugs)
        *   `docs/melhoria-documentacao-wiki` (para melhorias na documentação)
    ```bash
    git checkout main
    git pull origin main # Garanta que sua branch principal está atualizada
    git checkout -b feature/HU01-cadastro-produtos
    ```

2.  **Desenvolva sua Contribuição:**
    *   Implemente a funcionalidade, corrija o bug ou melhore a documentação na sua branch.
    *   Siga as convenções de código e os padrões de arquitetura definidos para o projeto.
    *   Escreva código limpo, legível e bem comentado.
    *   Adicione testes unitários e de integração para as novas funcionalidades ou correções.

3.  **Realize Commits:**
    *   Faça commits pequenos e coesos, com mensagens claras e descritivas.
    *   Siga o padrão de mensagens de commit (ex: `feat: Adiciona funcionalidade de cadastro de produtos (HU01)` ou `fix: Corrige cálculo de estoque mínimo na listagem`).
    *   Exemplo:
        ```bash
        git add .
        git commit -m "feat(produto): Implementa endpoint para cadastro de novos produtos"
        ```

4.  **Mantenha sua Branch Atualizada (Rebase):**
    *   Periodicamente, atualize sua branch com as últimas alterações da branch principal para evitar conflitos complexos no futuro. Utilize `git rebase` para manter um histórico de commits linear e limpo.
    ```bash
    git checkout main
    git pull origin main
    git checkout sua-branch
    git rebase main
    ```
    *   Resolva quaisquer conflitos que surgirem durante o rebase.

5.  **Envie sua Branch para o Repositório Remoto:**
    ```bash
    git push origin sua-branch
    ```

6.  **Abra um Pull Request (PR):**
    *   No GitHub, vá para o repositório do projeto e abra um Pull Request da sua branch para a branch principal (`main` ou `develop`).
    *   No título e na descrição do PR, forneça um resumo claro das alterações realizadas. Se o PR estiver relacionado a uma Issue, mencione o número da Issue (ex: `Closes #123`).
    *   Descreva como testar suas alterações.

7.  **Revisão de Código:**
    *   Sua contribuição será revisada por outros membros da equipe.
    *   Esteja aberto a feedback e prepare-se para fazer ajustes no seu código com base nos comentários da revisão.
    *   Participe das discussões no PR, respondendo a perguntas e fornecendo esclarecimentos.

8.  **Merge do Pull Request:**
    *   Após a aprovação da revisão e a passagem em quaisquer verificações de CI (Integração Contínua), seu PR será mesclado à branch principal.

## Padrões de Código e Boas Práticas

*   **Linguagem e Estilo:** Siga as convenções de estilo da linguagem utilizada (Java para o backend, TypeScript/JavaScript para o frontend).
*   **Comentários:** Comente o código onde for necessário para explicar lógicas complexas ou decisões de design, mas evite comentários óbvios.
*   **Testes:** Escreva testes para cobrir suas contribuições. O objetivo é garantir que o código funcione conforme o esperado e prevenir regressões.
*   **Não introduza código duplicado:** Reutilize componentes e lógicas existentes sempre que possível.
*   **Mantenha a simplicidade:** Evite complexidade desnecessária.

## Documentação

*   Se sua contribuição afeta a documentação existente (Wiki, README), atualize-a como parte do seu Pull Request.
*   Para novas funcionalidades, certifique-se de que a documentação correspondente (requisitos, casos de uso, guias) esteja clara e completa.

## Considerações Finais

Contribuir para um projeto de software é uma excelente forma de aprender e colaborar. Agradecemos seu tempo e esforço dedicados ao Projeto Omini.

Se tiver dúvidas sobre o processo de contribuição ou sobre alguma tarefa específica, não hesite em perguntar na seção de Issues do GitHub ou nos canais de comunicação da equipe.

**Obrigado por fazer parte do Projeto Omini!**
