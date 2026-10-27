# Registro de Decisões

| Decisão | Motivo |
|:--|:--|
| **ML por produto, e não por fornecedor** | Cada fornecedor tem poucos pedidos por produto, insuficientes para treinar um modelo. O modelo aprende a tendência do produto com os pedidos de todos os fornecedores, e o TCO de cada fornecedor é calculado por estatística descritiva. |
| **Frete por unidade, e não por pedido** | A comparação por pedido penalizava injustamente quem compra em lote grande. Na base real, um fornecedor passou do último para o primeiro lugar com essa correção. |
| **Três modelos concorrendo** | Nenhum algoritmo venceu em todos os produtos. A seleção automática por validação cruzada escolhe o mais adequado a cada padrão. |
| **Validação cruzada 5-fold** | Com amostras de cerca de 100 pedidos, uma única divisão treino/teste dava resultados que mudavam muito conforme a divisão. |
| **Critério R² > 0 e mínimo de 70 pedidos** | A previsão só é usada quando supera a média histórica e há dados suficientes. Caso contrário, o sistema usa a média e mostra o motivo. |
| **Ordenação estável dos dados** | Sem o desempate (`ORDER BY data_compra, id`), linhas com a mesma data vinham em ordem diferente a cada consulta, e o resultado do modelo mudava entre execuções. |
| **Rever a regra de rejeição do ID vazio** | Os IDs vazios se concentravam nos anos mais recentes. Descartá-los eliminava justamente os dados mais relevantes para a tendência. |
| **PostgreSQL** | Exigência da disciplina (SQLite não é permitido) e banco gerenciado disponível no Google Cloud. |
| **Flask com HTML, CSS e JavaScript próprios** | Separação clara entre a interface e a lógica de negócio, sem depender de frameworks de interface prontos. |
| **Gráficos em CSS e SVG puros** | Sem bibliotecas externas carregadas de outros sites, que o SonarCloud aponta como risco de segurança. |
| **Upload genérico com sessão anônima** | Permite que qualquer empresa use o sistema com os próprios dados, sem expor a base real da empresa do autor. |
| **Sem login, com limpeza em 24 horas** | O uso previsto é uma consulta pontual. Contas de usuário seriam um sistema à parte, com riscos próprios, sem benefício para esse uso. |
| **Google Cloud Run com Docker** | A disciplina não permite plataformas como Render, Vercel e Netlify. O Cloud Run executa a imagem Docker do projeto. |
| **Secret Manager e Workload Identity Federation** | Nenhuma senha ou chave fica no código, nas variáveis em texto puro ou nos segredos do GitHub. |
| **Testes antes do deploy** | Um erro detectado pelos testes impede que a versão com problema chegue ao sistema no ar. |
| **Gravação em lote no upload** | Com uma linha por viagem ao banco, planilhas grandes ficavam lentas, porque o servidor e o banco estão em regiões diferentes. |
| **Versões e ações fixadas** | Builds reproduzíveis: uma atualização de biblioteca ou de ação do GitHub não muda o sistema sem uma decisão explícita. |