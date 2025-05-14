# Requisitos Funcionais do Projeto Omini

## Introdução

Os requisitos funcionais definem as funcionalidades específicas que o sistema Omini deve oferecer aos seus usuários. Eles descrevem o que o sistema deve fazer e são derivados principalmente do documento "Especificação de Requisitos - Casos de Uso" e do artefato "Histórias de Usuário" fornecidos.

Esta seção detalha cada funcionalidade principal, agrupando-as de forma lógica para facilitar o entendimento e o desenvolvimento.

## Detalhamento dos Requisitos Funcionais

### RF01: Gerenciamento de Produtos

*   **Descrição:** O sistema deve permitir que usuários com as devidas permissões (Administrador, Supervisor) realizem o cadastro completo, consulta, alteração e exclusão de produtos (materiais e reagentes) no estoque.
*   **Atores Envolvidos:** Administrador, Supervisor.
*   **Detalhes (baseado em Casos de Uso e Histórias de Usuário HU01):**
    *   **Cadastro de Produto:**
        *   O sistema deve solicitar e armazenar as seguintes informações mínimas para cada produto: código do produto, nome, marca, data de validade, quantidade atual em estoque e estoque mínimo para alerta de reposição.
        *   Outros campos relevantes podem incluir: descrição detalhada, código interno, número de lote, fabricante, fornecedor associado, unidade de medida, localização física, categoria, observações.
        *   O sistema deve fornecer mensagens de confirmação ao salvar um novo produto.
        *   O sistema deve validar os dados de entrada e exibir mensagens de erro em caso de dados inválidos ou duplicados (ex: código de produto já existente).
    *   **Consulta de Produtos:**
        *   Permitir a busca e visualização dos produtos cadastrados, com filtros por diversos critérios (nome, código, categoria, etc.).
    *   **Alteração de Produtos:**
        *   Permitir a edição das informações de produtos já cadastrados.
    *   **Exclusão de Produtos:**
        *   Permitir a remoção lógica de produtos do sistema (marcar como inativo), caso não haja movimentações ou dependências que impeçam a exclusão física.
*   **Fonte:** Especificação de Requisitos (Gerenciar Produto), Histórias de Usuário (HU01).

### RF02: Atualização e Registro de Movimentação de Estoque

*   **Descrição:** O sistema deve permitir o registro de todas as entradas (reposição, compra, doação) e saídas (uso, retirada, descarte, ajuste) de produtos no estoque, atualizando automaticamente as quantidades disponíveis.
*   **Atores Envolvidos:** Administrador, Supervisor (para entradas e ajustes), Todos os usuários logados (para registrar retiradas de uso).
*   **Detalhes (baseado em Casos de Uso e Histórias de Usuário HU02, HU05):**
    *   **Registro de Entrada de Produtos:**
        *   Permitir que Administradores e Supervisores registrem a entrada de novos lotes de produtos, atualizando a quantidade em estoque.
        *   Deve ser possível informar a quantidade, fornecedor (se aplicável), data de entrada, e outras informações relevantes do lote.
    *   **Registro de Retirada de Produtos (Uso):**
        *   Permitir que qualquer usuário logado acesse uma tela para registrar a retirada de produtos para uso.
        *   O usuário deve informar o produto e a quantidade retirada.
        *   O sistema deve verificar a disponibilidade em estoque antes de confirmar a retirada.
        *   Se o produto não existir ou o estoque estiver zerado/insuficiente, o sistema deve informar o usuário e não permitir a retirada.
        *   Após a retirada, o sistema deve recalcular e atualizar o saldo do produto em estoque.
    *   **Ajuste de Estoque (Atualização em Lote/Individual):**
        *   Permitir que Administradores e Supervisores realizem ajustes manuais nas quantidades de estoque (para mais ou para menos), por exemplo, após contagem física ou para corrigir discrepâncias.
        *   Deve ser possível selecionar múltiplos itens para atualização em lote (HU05).
        *   O sistema deve registrar um histórico de ajustes, incluindo data, hora, usuário responsável e motivo do ajuste (HU05).
        *   O sistema deve solicitar confirmação antes de efetivar as alterações de ajuste (HU05).
*   **Fonte:** Especificação de Requisitos (Atualizar Estoque, Registrar Retirada), Histórias de Usuário (HU02, HU05).

### RF03: Geração de Alertas Automáticos

*   **Descrição:** O sistema deve monitorar continuamente o estoque e as datas de validade dos produtos, gerando alertas automáticos para situações críticas.
*   **Atores Envolvidos:** Sistema (geração automática), Administrador, Supervisor (visualização e ação sobre os alertas).
*   **Detalhes (baseado em Casos de Uso e Histórias de Usuário HU06):**
    *   **Alerta de Estoque Mínimo:**
        *   Quando a quantidade de um produto atingir ou ficar abaixo do nível de estoque mínimo definido, o sistema deve gerar um alerta.
        *   Este alerta deve ser visível para Administradores e Supervisores.
    *   **Alerta de Validade Próxima:**
        *   O sistema deve alertar sobre produtos cuja data de validade está próxima de expirar.
        *   Deve ser possível configurar a antecedência com que o alerta de validade é disparado (ex: 30 dias antes do vencimento) (HU06).
    *   **Notificação dos Alertas:**
        *   Os alertas devem ser exibidos de forma clara em um painel ou lista de produtos críticos assim que o usuário (Administrador/Supervisor) acessa o sistema (HU06).
        *   Considerar a opção de envio de notificações por e-mail para os responsáveis (HU06).
*   **Fonte:** Especificação de Requisitos (Gerar Alertas), Histórias de Usuário (HU06).

### RF04: Emissão de Relatórios Gerenciais

*   **Descrição:** O sistema deve permitir a geração de relatórios personalizados sobre o consumo, movimentação de estoque e status dos produtos.
*   **Atores Envolvidos:** Administrador, Supervisor.
*   **Detalhes (baseado em Casos de Uso e Histórias de Usuário HU03):**
    *   **Tipos de Relatórios:**
        *   Relatório de consumo por período.
        *   Relatório de movimentação de estoque (entradas e saídas).
        *   Relatório de produtos com validade próxima ou vencida.
        *   Relatório de produtos com estoque abaixo do mínimo.
        *   Relatório de estoque geral.
    *   **Funcionalidades dos Relatórios:**
        *   Destaque visual para itens críticos (estoque baixo, validade próxima) (HU03).
        *   Permitir a exportação dos relatórios para formatos como PDF (HU03).
        *   Oferecer filtros avançados para personalizar a visualização dos dados (ex: por produto, fornecedor, data de validade, status de estoque) (HU03).
*   **Fonte:** Especificação de Requisitos (Emitir Relatórios), Histórias de Usuário (HU03).

### RF05: Gerenciamento de Fornecedores

*   **Descrição:** O sistema deve permitir o cadastro e gerenciamento das informações de fornecedores de materiais.
*   **Atores Envolvidos:** Administrador.
*   **Detalhes (baseado em Casos de Uso e Histórias de Usuário HU07):**
    *   **Cadastro de Fornecedores:**
        *   Permitir o registro de informações como nome/razão social, CNPJ, telefone, e-mail, pessoa de contato, endereço, condições de pagamento e produtos fornecidos.
    *   **Consulta e Edição de Fornecedores:**
        *   Permitir a busca, visualização e alteração dos dados dos fornecedores cadastrados.
        *   Permitir filtrar fornecedores por nome, CNPJ ou status (ativo/inativo) (HU07).
    *   **Registro de Histórico (Opcional/Avançado):**
        *   Registrar data e quantidade de cada entrega realizada por um fornecedor, com possibilidade de adicionar observações (ex: "Entrega atrasada") (HU07).
*   **Fonte:** Especificação de Requisitos (Gerenciar Fornecedores), Histórias de Usuário (HU07).

### RF06: Controle de Acesso e Autenticação (Login)

*   **Descrição:** O sistema deve garantir que apenas usuários autenticados possam acessá-lo, com funcionalidades restritas de acordo com o perfil de cada usuário.
*   **Atores Envolvidos:** Todos os usuários.
*   **Detalhes (baseado em Casos de Uso e Histórias de Usuário HU04):**
    *   **Autenticação:**
        *   O sistema deve prover uma tela de login onde o usuário informa suas credenciais (login/email e senha).
        *   O sistema deve validar as credenciais e, em caso de sucesso, permitir o acesso.
        *   Em caso de falha na autenticação, o sistema deve exibir uma mensagem de erro clara (ex: "Usuário ou senha incorretos") (HU04).
        *   Considerar a implementação de um mecanismo seguro para recuperação de senha (HU04).
    *   **Autorização Baseada em Perfis:**
        *   O acesso às diferentes funcionalidades do sistema deve ser restrito com base no perfil do usuário logado (Administrador, Supervisor, Funcionário).
*   **Fonte:** Especificação de Requisitos (Realizar Login), Histórias de Usuário (HU04).

### RF07: Gerenciamento de Usuários

*   **Descrição:** O sistema deve permitir que Administradores gerenciem as contas de usuários do sistema.
*   **Atores Envolvidos:** Administrador.
*   **Detalhes (baseado em Casos de Uso e Histórias de Usuário HU08):**
    *   **Cadastro de Novos Usuários:**
        *   Permitir o registro de novos usuários, associando-os a um perfil de acesso.
    *   **Consulta e Edição de Usuários:**
        *   Permitir a visualização e alteração dos dados dos usuários existentes.
    *   **Alteração de Cargo/Perfil:**
        *   Permitir a modificação do perfil de acesso de um usuário (HU08).
    *   **Exclusão/Inativação de Usuários:**
        *   Permitir a remoção ou inativação de contas de usuários.
    *   O sistema deve validar as informações durante o gerenciamento e informar sobre dados incoerentes.
*   **Fonte:** Especificação de Requisitos (Gerenciar Usuários), Histórias de Usuário (HU08).

## Observações

Esta lista de requisitos funcionais é baseada na documentação inicial. Durante o desenvolvimento e detalhamento do projeto, novos requisitos podem surgir ou os existentes podem ser refinados. É crucial manter esta documentação atualizada para refletir o escopo funcional preciso do sistema Omini.