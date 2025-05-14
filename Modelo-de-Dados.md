# Modelo de Dados do Projeto Omini

## Introdução

O modelo de dados do projeto Omini define a estrutura e os relacionamentos das informações que serão gerenciadas pelo sistema de controle de materiais de laboratório. Embora um diagrama Entidade-Relacionamento (ERD) formal não esteja explicitamente fornecido nos documentos iniciais, podemos inferir as principais entidades e seus atributos com base na "Especificação de Requisitos", nas "Histórias de Usuário" e no contexto geral do projeto. A persistência dos dados será realizada utilizando Spring Data JPA com Hibernate, mapeando essas entidades para tabelas em um banco de dados SQL Server.

## Principais Entidades

A seguir, são descritas as principais entidades identificadas para o sistema Omini:

### 1. Produto (Material/Reagente)

Representa os itens de consumo gerenciados pelo laboratório.

*   **Atributos Principais:**
    *   `id` (Identificador único, Chave Primária)
    *   `nome` (Nome do produto/reagente)
    *   `descricao` (Descrição detalhada do produto)
    *   `codigoInterno` (Código de identificação interno do laboratório, se aplicável)
    *   `numeroLote` (Número do lote do fabricante)
    *   `fabricante` (Nome do fabricante)
    *   `fornecedor_id` (Chave estrangeira para a entidade Fornecedor, opcional)
    *   `unidadeMedida` (Ex: ml, g, unidade, caixa)
    *   `quantidadeEstoque` (Quantidade atual em estoque)
    *   `estoqueMinimo` (Nível mínimo para alerta de reposição)
    *   `dataValidade` (Data de vencimento do lote específico)
    *   `dataEntrada` (Data em que o lote do produto entrou no estoque)
    *   `localizacao` (Localização física no laboratório, ex: Prateleira A, Geladeira B)
    *   `categoria` (Categoria do produto, ex: Reagente Químico, Vidraria, Consumível Geral)
    *   `observacoes` (Informações adicionais relevantes)
    *   `ativo` (Booleano, indica se o produto está ativo para uso/cadastro)

### 2. Usuário

Representa os indivíduos que interagem com o sistema.

*   **Atributos Principais:**
    *   `id` (Identificador único, Chave Primária)
    *   `nomeCompleto` (Nome completo do usuário)
    *   `login` (Nome de usuário para acesso ao sistema)
    *   `senha` (Hash da senha)
    *   `email` (Endereço de e-mail do usuário)
    *   `perfil` (Tipo de perfil, ex: "Administrador", "Técnico", "Pesquisador" – pode ser uma entidade separada ou um Enum)
    *   `ativo` (Booleano, indica se o usuário está ativo no sistema)
    *   `dataCadastro` (Data de criação do registro do usuário)

### 3. Fornecedor

Representa as empresas ou entidades que fornecem os materiais para o laboratório.

*   **Atributos Principais:**
    *   `id` (Identificador único, Chave Primária)
    *   `razaoSocial` (Nome oficial do fornecedor)
    *   `nomeFantasia` (Nome comercial do fornecedor, se houver)
    *   `cnpj` (Cadastro Nacional da Pessoa Jurídica)
    *   `contatoPrincipalNome` (Nome da pessoa de contato)
    *   `contatoPrincipalTelefone` (Telefone do contato)
    *   `contatoPrincipalEmail` (Email do contato)
    *   `endereco` (Endereço completo do fornecedor)
    *   `observacoes` (Informações adicionais sobre o fornecedor)

### 4. MovimentacaoEstoque

Registra todas as entradas e saídas de produtos do estoque.

*   **Atributos Principais:**
    *   `id` (Identificador único, Chave Primária)
    *   `produto_id` (Chave estrangeira para a entidade Produto)
    *   `usuario_id` (Chave estrangeira para a entidade Usuário – quem realizou a movimentação)
    *   `tipoMovimentacao` (Enum: "ENTRADA", "SAIDA_USO", "SAIDA_DESCARTE", "AJUSTE_POSITIVO", "AJUSTE_NEGATIVO")
    *   `quantidade` (Quantidade de produto movimentada)
    *   `dataMovimentacao` (Data e hora da movimentação)
    *   `justificativa` (Motivo da movimentação, especialmente para saídas e ajustes)
    *   `projetoAssociado` (Se a saída for para um projeto específico, opcional)
    *   `observacoes` (Informações adicionais)

### 5. Alerta

Registra os alertas gerados pelo sistema (ex: estoque mínimo, validade próxima).

*   **Atributos Principais:**
    *   `id` (Identificador único, Chave Primária)
    *   `produto_id` (Chave estrangeira para a entidade Produto relacionada ao alerta)
    *   `tipoAlerta` (Enum: "ESTOQUE_MINIMO", "VALIDADE_PROXIMA")
    *   `dataGeracao` (Data e hora em que o alerta foi gerado)
    *   `mensagem` (Descrição do alerta)
    *   `status` (Enum: "PENDENTE", "VISUALIZADO", "RESOLVIDO")
    *   `dataVisualizacao` (Data em que o alerta foi visualizado, opcional)
    *   `dataResolucao` (Data em que a condição do alerta foi resolvida, opcional)

### 6. PerfilUsuario (Opcional, como entidade separada)

Se a gestão de permissões for complexa, pode-se criar uma entidade para Perfis e outra para Permissões.

*   **Atributos Principais:**
    *   `id` (Identificador único, Chave Primária)
    *   `nome` (Ex: "Administrador", "Técnico de Laboratório", "Pesquisador")
    *   `descricao` (Descrição das responsabilidades do perfil)
    *   (Relacionamento Muitos-para-Muitos com uma entidade `Permissao`)

## Relacionamentos Principais

*   **Produto e Fornecedor:** Um Produto pode ser fornecido por um Fornecedor (Um-para-Muitos, opcional, se um produto puder vir de múltiplos fornecedores ao longo do tempo, pode ser um relacionamento mais complexo ou apenas informativo no cadastro do lote).
*   **MovimentacaoEstoque e Produto:** Muitas Movimentações de Estoque estão associadas a um Produto (Muitos-para-Um).
*   **MovimentacaoEstoque e Usuário:** Muitas Movimentações de Estoque são realizadas por um Usuário (Muitos-para-Um).
*   **Alerta e Produto:** Muitos Alertas podem ser gerados para um Produto (Muitos-para-Um).
*   **Usuário e PerfilUsuario:** Um Usuário possui um Perfil (Muitos-para-Um, se Perfil for uma entidade).

## Considerações Adicionais

*   **Normalização:** O modelo busca um nível adequado de normalização para evitar redundância de dados e garantir a integridade.
*   **Indexação:** Campos frequentemente utilizados em buscas (como `nome` de Produto, `login` de Usuário) devem ser considerados para indexação para otimizar a performance das consultas.
*   **Evolução do Modelo:** Este modelo de dados é uma representação inicial e pode evoluir conforme novos requisitos ou detalhes do projeto surjam. A ferramenta Flyway será utilizada para gerenciar as migrações de esquema do banco de dados de forma controlada.

Este documento serve como base para a implementação da camada de persistência do sistema Omini. Recomenda-se a criação de um diagrama ERD visual para complementar esta descrição textual durante a fase de desenvolvimento detalhado.