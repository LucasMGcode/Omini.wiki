# Requisitos Não Funcionais do Projeto Omini

## Introdução

Os requisitos não funcionais (RNFs) descrevem os aspectos de qualidade do sistema Omini, definindo como o sistema deve operar em termos de desempenho, segurança, usabilidade, manutenibilidade, entre outros. Eles não se referem a funcionalidades específicas (o "quê"), mas sim às características e restrições sob as quais essas funcionalidades devem ser entregues (o "como").

Embora os documentos fornecidos foquem primariamente nos requisitos funcionais, podemos inferir e definir um conjunto de RNFs essenciais para garantir a qualidade e o sucesso do projeto Omini, especialmente considerando seu contexto acadêmico e a colaboração com o Tecnopark de Viçosa.

## Detalhamento dos Requisitos Não Funcionais

### RNF01: Desempenho

*   **Descrição:** O sistema deve apresentar tempos de resposta aceitáveis para as interações do usuário e para o processamento de dados, mesmo com um volume crescente de informações no banco de dados (produtos, movimentações).
*   **Critérios (Exemplos Quantificáveis quando possível):
    *   **Tempo de Carregamento de Página:** As principais páginas da aplicação (listagem de produtos, formulários de cadastro, relatórios) devem carregar em menos de 3 segundos em uma conexão de internet banda larga padrão.
    *   **Tempo de Resposta de API:** As requisições à API para operações comuns (CRUD de produtos, registro de movimentação) devem ter um tempo de resposta médio inferior a 500 milissegundos sob carga normal.
    *   **Processamento de Relatórios:** A geração de relatórios padrão não deve exceder 10 segundos, mesmo com um histórico de um ano de dados.
*   **Justificativa:** Um bom desempenho é crucial para a satisfação do usuário e para a eficiência operacional do laboratório.

### RNF02: Usabilidade

*   **Descrição:** A interface do usuário deve ser intuitiva, fácil de aprender e de usar, mesmo para usuários com diferentes níveis de familiaridade com sistemas informatizados. O sistema deve minimizar a carga cognitiva e o número de passos para realizar tarefas comuns.
*   **Critérios:
    *   **Consistência da Interface:** A interface deve seguir um padrão visual e de interação consistente em todas as telas.
    *   **Feedback ao Usuário:** O sistema deve fornecer feedback claro e imediato às ações do usuário (ex: mensagens de sucesso, erro, progresso).
    *   **Prevenção de Erros:** O design deve ajudar a prevenir erros comuns de entrada de dados (ex: validações em tempo real, seletores em vez de campos de texto livre quando apropriado).
    *   **Documentação de Ajuda:** Considerar a inclusão de tooltips, mensagens informativas ou uma seção de ajuda simples para funcionalidades mais complexas.
    *   **Acessibilidade (Desejável):** O sistema deve buscar seguir as diretrizes básicas de acessibilidade web (WCAG) para permitir o uso por pessoas com deficiência (ex: contraste adequado, navegação por teclado).
*   **Justificativa:** A facilidade de uso impacta diretamente na adoção do sistema pelos técnicos e gestores do laboratório e na redução de erros operacionais.

### RNF03: Confiabilidade e Disponibilidade

*   **Descrição:** O sistema deve ser confiável, operando sem falhas frequentes e garantindo a integridade dos dados. Deve estar disponível para uso durante o horário de operação do laboratório.
*   **Critérios:
    *   **Integridade dos Dados:** O sistema deve garantir que os dados de estoque, validades e movimentações sejam armazenados e processados corretamente, sem perdas ou corrupções.
    *   **Tratamento de Erros:** Falhas e exceções devem ser tratadas de forma elegante, sem interromper abruptamente o sistema e, sempre que possível, permitindo a recuperação ou o registro adequado do erro para análise.
    *   **Disponibilidade:** O sistema deve visar uma alta disponibilidade (ex: 99% do tempo durante o horário comercial do laboratório). (Nota: Para um projeto acadêmico, o foco pode ser mais na robustez do código do que em infraestrutura complexa de alta disponibilidade).
*   **Justificativa:** A confiabilidade dos dados de estoque é crítica para o funcionamento do laboratório. A disponibilidade garante que as tarefas de gestão possam ser realizadas quando necessário.

### RNF04: Segurança

*   **Descrição:** O sistema deve proteger os dados contra acesso não autorizado, modificação indevida ou perda. Deve garantir a autenticidade e a confidencialidade das informações quando necessário.
*   **Critérios:
    *   **Autenticação:** Implementar um mecanismo de autenticação seguro baseado em login e senha (conforme RF06). As senhas devem ser armazenadas de forma segura (hash com salt).
    *   **Autorização:** O acesso às funcionalidades e aos dados deve ser controlado por perfis de usuário, garantindo que cada usuário possa realizar apenas as ações permitidas para seu nível de acesso.
    *   **Proteção contra Vulnerabilidades Comuns:** O desenvolvimento deve seguir boas práticas para mitigar riscos de segurança web comuns (ex: SQL Injection, Cross-Site Scripting - XSS), especialmente se a aplicação for exposta publicamente.
    *   **Comunicação Segura (Desejável):** Se o sistema for acessado pela internet, a comunicação entre o cliente (navegador) e o servidor deve utilizar HTTPS.
*   **Justificativa:** A segurança é fundamental para proteger informações sensíveis do laboratório e garantir a integridade do sistema.

### RNF05: Manutenibilidade

*   **Descrição:** O código-fonte e a arquitetura do sistema devem ser organizados, bem documentados e fáceis de entender, modificar e estender por futuros desenvolvedores (incluindo os próprios estudantes em fases posteriores ou outras equipes).
*   **Critérios:
    *   **Legibilidade do Código:** O código deve seguir padrões de codificação consistentes (ex: convenções de nomenclatura, formatação) e ser bem comentado onde necessário.
    *   **Modularidade:** A arquitetura deve ser modular, com baixo acoplamento entre os componentes, facilitando a modificação isolada de partes do sistema.
    *   **Documentação Técnica:** Além desta Wiki, o código-fonte deve conter comentários explicativos. A documentação da API (Swagger) deve ser mantida atualizada.
    *   **Testabilidade:** O sistema deve ser projetado de forma a facilitar a criação de testes unitários e de integração.
*   **Justificativa:** Essencial para a evolução do software, correção de bugs e adaptação a novas necessidades ao longo do tempo, especialmente em um contexto acadêmico e de colaboração.

### RNF06: Escalabilidade

*   **Descrição:** A arquitetura do sistema deve ser capaz de lidar com um aumento no volume de dados (produtos, usuários, movimentações) e no número de usuários concorrentes sem degradação significativa do desempenho.
*   **Critérios:
    *   **Arquitetura Backend:** A escolha do Spring Boot e de um banco de dados relacional como SQL Server já oferece uma base para escalabilidade. As consultas ao banco de dados devem ser otimizadas.
    *   **Gerenciamento de Conexões:** Utilização de pool de conexões (HikariCP) para otimizar o uso de recursos do banco de dados.
    *   (Nota: Para um projeto acadêmico, a demonstração de uma arquitetura que *permite* escalabilidade futura é mais importante do que a implementação de mecanismos complexos de balanceamento de carga, por exemplo).
*   **Justificativa:** Garante que o sistema possa crescer junto com as necessidades do laboratório ou ser adaptado para outros laboratórios com volumes maiores de dados.

### RNF07: Portabilidade/Compatibilidade

*   **Descrição:** O sistema web deve ser compatível com os navegadores web modernos mais utilizados.
*   **Critérios:
    *   **Compatibilidade de Navegadores:** O frontend deve funcionar corretamente nas versões mais recentes do Google Chrome, Mozilla Firefox, Microsoft Edge e Safari (se aplicável).
    *   **Independência de Plataforma (Backend):** O backend Java com Spring Boot é inerentemente portável entre sistemas operacionais que suportam a JVM.
*   **Justificativa:** Assegura que a maioria dos usuários possa acessar o sistema sem problemas de compatibilidade.

### RNF08: Conformidade (se aplicável)

*   **Descrição:** O sistema deve estar em conformidade com quaisquer regulamentações ou políticas específicas do laboratório ou da instituição (UFV, Tecnopark) relacionadas ao manuseio de dados, segurança da informação ou controle de materiais.
*   **Critérios:** A serem definidos com base em políticas específicas que possam ser informadas pelos stakeholders do Tecnopark ou da UFV.
*   **Justificativa:** Garante que o sistema atenda a requisitos legais ou institucionais.

## Observações

Assim como os requisitos funcionais, os requisitos não funcionais podem ser refinados e detalhados ao longo do ciclo de vida do projeto. A priorização e o nível de rigor na verificação de cada RNF podem variar dependendo das fases do projeto e das expectativas dos stakeholders.