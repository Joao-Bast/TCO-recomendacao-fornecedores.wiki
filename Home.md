# Recomendação de Fornecedores por Custo Total (TCO)

Sistema web que recomenda os melhores fornecedores para cada produto com base no **Custo Total de Aquisição (TCO)**, e não apenas no menor preço. A partir do histórico de compras enviado pelo usuário, o sistema calcula o custo real de cada fornecedor (preço, frete por unidade e o custo dos riscos de atraso e avaria) e usa **aprendizado de máquina** para estimar a tendência de preço de cada produto.

- **Sistema no ar:** https://tco-app-254798258391.us-central1.run.app
- **Código-fonte:** https://github.com/Joao-Bast/TCO-recomendacao-fornecedores
- **Artigo do TCC:** [Artigo_final_N3_PAC7.pdf](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/blob/master/docs/Artigo_final_N3_PAC7.pdf)

Trabalho de Conclusão de Curso de Engenharia de Software, Centro Universitário Católica de Santa Catarina, Jaraguá do Sul. Autor: João Vitor da Silva Bast.

## O projeto em números

- **148 testes automatizados**, executados antes de cada deploy.
- **Quality Gate aprovado** no SonarCloud, com nota A em Security, Reliability e Maintainability.
- **Modelo validado com base sintética:** tendência encontrada corretamente nos 9 itens com tendência, e nenhuma tendência inventada no controle negativo.
- **5.000 pedidos** processados em cerca de **15 segundos** em produção.

## Páginas desta Wiki

| Página | Conteúdo |
|:--|:--|
| [[Contexto e Motivação]] | O problema, os objetivos e a proposta do trabalho |
| [[Arquitetura]] | Camadas, modelo de dados, fluxo de uma recomendação e rotas |
| [[Modelo de IA]] | Como a tendência do preço é estimada e quando o sistema confia nela |
| [[Cálculo do TCO]] | A fórmula, o frete por unidade e a montagem do ranking |
| [[Resultados]] | Validação com a base sintética, aplicação na base real e desempenho |
| [[Testes e Qualidade]] | Testes automatizados, SonarCloud e riscos aceitos |
| [[Infraestrutura e Segurança]] | Docker, Google Cloud, CI/CD, segredos e privacidade |
| [[Registro de Decisões]] | As decisões técnicas e o motivo de cada uma |
| [[Como Usar e Executar]] | Guia do usuário e como rodar o projeto localmente |
| [[Limitações e Trabalhos Futuros]] | O que o projeto não cobre e o que viria depois |