# Visão Geral do Projeto Omini

## Introdução

O Projeto Omini é uma iniciativa acadêmica desenvolvida no âmbito da disciplina de Engenharia de Software (INF221) do curso de Ciência da Computação da Universidade Federal de Viçosa (UFV). Este projeto representa uma colaboração prática entre os estudantes da disciplina e equipes do Tecnopark de Viçosa - MG, visando aplicar os conceitos de engenharia de software na concepção e desenvolvimento de uma solução real para um problema identificado.

## Contexto e Justificativa

Laboratórios, sejam eles acadêmicos ou institucionais, frequentemente lidam com uma grande variedade de materiais, reagentes e insumos. A gestão eficiente desses recursos é crucial para garantir a continuidade das atividades de pesquisa e ensino, evitar desperdícios por vencimento de validade, otimizar custos de aquisição e assegurar a conformidade com normas de segurança e controle.

A ausência de um sistema informatizado para o controle de estoque pode levar a diversos problemas, como:

*   **Perda de reagentes por validade:** Sem um monitoramento adequado, reagentes podem expirar antes de serem utilizados, resultando em prejuízo financeiro e descarte desnecessário.
*   **Falta de materiais em momentos críticos:** A indisponibilidade de um item essencial pode interromper experimentos e atrasar cronogramas.
*   **Compras emergenciais e custos elevados:** A falta de planejamento de compras, baseada em dados de consumo e estoque mínimo, pode levar à necessidade de aquisições urgentes com preços mais altos.
*   **Dificuldade no rastreamento:** Identificar quem retirou determinado material, quando e para qual finalidade pode ser um desafio em sistemas manuais.
*   **Geração de relatórios complexa:** Consolidar informações sobre consumo, custos e necessidades de reposição de forma manual é um processo demorado e propenso a erros.

O projeto Omini surge como uma resposta a esses desafios, propondo o desenvolvimento de um sistema web robusto e intuitivo para o controle e gerenciamento de materiais de laboratório.

## Objetivos do Projeto

O objetivo principal do Projeto Omini é desenvolver um sistema de software que auxilie na gestão eficiente do estoque de materiais e reagentes utilizados em laboratórios. Especificamente, o sistema visa:

*   **Automatizar o controle de estoque:** Permitir o cadastro, atualização e consulta de itens em estoque de forma centralizada.
*   **Monitorar a validade dos produtos:** Implementar alertas para produtos próximos do vencimento, minimizando perdas.
*   **Gerenciar o estoque mínimo:** Notificar os responsáveis quando a quantidade de um item atingir um nível crítico pré-definido, auxiliando no planejamento de reposição.
*   **Registrar movimentações:** Manter um histórico detalhado de todas as entradas e saídas de materiais, incluindo informações sobre o solicitante e a finalidade.
*   **Gerar relatórios gerenciais:** Fornecer dados consolidados sobre consumo, custos, itens mais utilizados, entre outros, para subsidiar a tomada de decisões.
*   **Controlar o acesso de usuários:** Definir diferentes perfis de acesso (por exemplo, administrador, técnico de laboratório, pesquisador) com permissões específicas.
*   **Facilitar o cadastro e gerenciamento de fornecedores:** Manter um registro de fornecedores para agilizar o processo de cotação e compra.

## Escopo do Projeto

O escopo do projeto Omini abrange o desenvolvimento das seguintes funcionalidades principais, conforme detalhado no documento de "Especificação de Requisitos" e nas "Histórias de Usuário":

*   **Gerenciamento de Produtos:** Cadastro, edição, exclusão e consulta de materiais e reagentes, incluindo informações como nome, descrição, unidade de medida, fabricante, número de lote, data de validade, quantidade em estoque, estoque mínimo, localização física, etc.
*   **Controle de Entradas e Saídas:** Registro de entrada de novos materiais (compras, doações) e saída (retirada para uso, descarte).
*   **Alertas e Notificações:** Sistema de alertas para validade próxima e estoque mínimo.
*   **Relatórios:** Geração de relatórios customizáveis sobre o status do estoque, consumo por período, custos, etc.
*   **Gerenciamento de Usuários:** Cadastro e atribuição de perfis de acesso.
*   **Gerenciamento de Fornecedores:** Cadastro de informações de contato e histórico de compras.

O sistema será desenvolvido como uma aplicação web, com backend em Java utilizando o framework Spring Boot e frontend em React. O banco de dados previsto é o SQL Server.

## Partes Interessadas (Stakeholders)

As principais partes interessadas no projeto Omini incluem:

*   **Estudantes da disciplina INF221:** Responsáveis pelo desenvolvimento do software.
*   **Professor da disciplina INF221:** Orientador e avaliador do projeto.
*   **Equipes do Tecnopark de Viçosa - MG:** Potenciais usuários e demandantes da solução, fornecendo o contexto real para o desenvolvimento.
*   **Técnicos e gestores de laboratórios:** Usuários finais do sistema, que se beneficiarão diretamente das suas funcionalidades.
*   **Universidade Federal de Viçosa (UFV):** Instituição que sedia o curso e a disciplina, interessada na formação prática dos seus estudantes e no desenvolvimento de soluções inovadoras.

Este documento de Visão Geral serve como um ponto de partida para o entendimento do projeto Omini e será complementado por outros artefatos de documentação mais detalhados ao longo do seu ciclo de vida.