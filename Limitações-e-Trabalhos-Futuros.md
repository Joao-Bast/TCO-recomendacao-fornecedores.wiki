# Limitações e Trabalhos Futuros

## Limitações

- **Dados reais têm sinal mais fraco que os sintéticos.** A base sintética foi gerada com premissas compatíveis com o modelo: o preço depende do tempo e da época do ano, e o fornecedor não influencia a tendência. No mercado real, contratos, inflação, descontos e a troca de fornecedores ao longo do tempo também afetam o preço. Por isso o R² real ficou entre 0,06 e 0,32.
- **O modelo não sabe de qual fornecedor veio cada pedido.** Foi uma decisão consciente, para não treinar com amostras pequenas por fornecedor. O custo é que a diferença de preço entre fornecedores conta como ruído e limita o R².
- **O preço de referência é o patamar atual, não uma previsão do futuro.**
- **A tendência mexe pouco na ordem do ranking.** Ela ajusta o preço de todos os fornecedores na mesma proporção, então muda principalmente quanto cada um custa, e não quem fica na frente.
- **O ranking esperado da base sintética usa a mesma fórmula do sistema.** A validação mostra que o sistema chega ao ranking certo a partir de dados com ruído. A escolha dos pesos da fórmula (30% para atraso e 20% para avaria) é uma decisão metodológica.
- **A sessão depende do cookie do navegador.** Se o usuário limpar os cookies ou trocar de navegador, perde o acesso ao upload feito, que é apagado em até 24 horas.
- **O servidor (Iowa) e o banco (São Paulo) estão em regiões diferentes**, o que acrescenta latência a cada consulta.
- **Fatores externos não são considerados**, como câmbio, indicadores macroeconômicos, riscos geopolíticos e fatores ambientais, conforme já delimitado no artigo.

## Trabalhos futuros

- **Usar o fornecedor como informação do modelo**, com modelos hierárquicos que aproveitem o histórico de todos sem depender de amostras grandes por fornecedor.
- **Previsão do preço futuro** (próximos meses), além do patamar atual.
- **Histórico de recomendações**, guardando as consultas feitas para análise posterior.
- **Contas de usuário**, para guardar o histórico entre sessões.
- **Verificação das dependências por hash**, completando a fixação de versões.
- **Cobertura de testes no SonarCloud**, migrando a análise para o pipeline do GitHub Actions.
- **Servidor e banco na mesma região** (São Paulo), para reduzir a latência.
- **Integração com sistemas ERP e dados em tempo real**, como previsto no artigo.
- **Ajuste dos pesos do TCO** por empresa, conforme o custo real de um atraso ou de uma avaria em cada negócio.