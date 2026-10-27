# Resultados

A validação foi feita em dois níveis: uma **base sintética**, com resposta conhecida, e uma **base real**, de uma empresa.

## Validação com a base sintética

### Por que uma base sintética

Nos dados reais, ninguém sabe qual é a tendência "verdadeira" do preço, então não dá para medir se o modelo acertou. Na base sintética, as tendências e os perfis dos fornecedores são **colocados de propósito**, e o resultado esperado é conhecido antes de rodar o sistema.

### Como foi gerada

- **10 produtos** (Item A a Item J) e **10 fornecedores** (Fornecedor 1 a Fornecedor 10). Todos vendem todos os produtos.
- **50 pedidos** por fornecedor em cada produto: 5.000 pedidos ao longo de 3 anos.
- Cada produto recebeu um padrão de preço, incluindo um **controle negativo** sem tendência nenhuma, para verificar se o modelo inventa tendência.
- Cada fornecedor recebeu um perfil fixo de preço, lote, frete, atraso e avaria. Por exemplo: o mais barato que atrasa muito, o caro e pontual, o de lote grande, o pior em tudo.
- Os dados são coerentes: um pedido só é marcado com atraso quando o tempo real passa do prazo prometido.
- O script usa **semente fixa** e gera exatamente os mesmos dados sempre: [`scripts/gerar_dados_sinteticos.py`](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/blob/master/scripts/gerar_dados_sinteticos.py)
- Junto com a planilha, o script gera um **gabarito** com a variação esperada de cada produto e o ranking esperado de fornecedores.

Planilha para download: [dados_sinteticos.xlsx](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/blob/master/dados_sinteticos/dados_sinteticos.xlsx)

### Tendência: esperado e encontrado

| Item | Padrão injetado | Variação esperada | Encontrada | Modelo vencedor | R² |
|:--|:--|--:|--:|:--|--:|
| A | Alta de 25% ao ano | +35,7% | +35,0% | Random Forest | 0,81 |
| B | Alta de 10% ao ano | +14,6% | +14,2% | Regressão Linear | 0,47 |
| C | Queda de 10% ao ano | −15,0% | −14,8% | Regressão Linear | 0,48 |
| D | Queda de 20% ao ano | −28,7% | −30,9% | Regressão Linear | 0,79 |
| E | Salto de +40% nos últimos 6 meses | +32,8% | +28,2% | Random Forest | 0,67 |
| F | Queda brusca de −30% no último ano | −22,5% | −21,2% | Random Forest | 0,72 |
| G | Sazonal, sem tendência de longo prazo | −13,1% | −13,7% | Random Forest | 0,56 |
| H | Alta de 15% ao ano com sazonalidade | +12,6% | +11,4% | Gradient Boosting | 0,69 |
| I | Alta de 15% ao ano com muito ruído | +22,7% | +19,5% | Regressão Linear | 0,27 |
| J | Só ruído (controle negativo) | 0% | sem tendência confiável | — | −0,02 |

A "variação" usa a mesma medida exibida no sistema: o preço de referência atual comparado com a média de todo o histórico (não é a taxa anual do padrão). Os valores foram obtidos com a semente 2026 e podem variar na casa decimal conforme a versão do scikit-learn.

### Conclusões

- **O modelo encontra as tendências:** o sentido saiu correto nos 9 itens com tendência, com diferença máxima de 4,6 pontos percentuais para o valor esperado.
- **O modelo não inventa tendência:** no controle negativo (Item J), o sistema recusou a previsão.
- **A seleção automática de modelo funciona:** a Regressão Linear venceu as tendências contínuas; os modelos de árvore venceram os saltos e a sazonalidade.
- **O ML tem efeito mensurável:** no Item A, o preço atual está cerca de 36% acima da média histórica. Quem negociasse pela média subestimaria o preço atual em cerca de 26%; o modelo estimou esse patamar com erro menor que 1%.
- **O R² mais baixo dos itens B, C e I é esperado:** o modelo não sabe de qual fornecedor veio cada pedido, e os preços dos fornecedores variam entre 85% e 112% do preço de mercado. Para o modelo, essa diferença é ruído.

### Ranking de TCO

- A correlação entre o ranking obtido e o esperado ficou entre **0,87 e 0,99** nos 10 produtos.
- O **Fornecedor 1**, o de menor preço, **não ficou em primeiro em nenhum produto**. É a tese do trabalho demonstrada em números.
- O **Fornecedor 3** (lote grande e confiável) ficou entre os 3 primeiros em todos os produtos.
- O **Fornecedor 10** (caro, atrasa e avaria muito) ficou em último em todos.
- Nos produtos mais baratos, o fornecedor de frete caro saiu do Top 3, o que mostra o peso relativo do frete.

![Item A: tendência de alta](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/raw/master/docs/imagens/painel-item-a.png)

![Item J: controle negativo, sem tendência confiável](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/raw/master/docs/imagens/painel-item-j.png)

## Aplicação com a base real

O sistema também foi aplicado a uma base real de compras de uma empresa, com autorização. Os dados não estão publicados no repositório.

### Qualidade dos dados

- De **312 linhas, 303 foram aproveitadas**. As 9 rejeitadas tinham 3 datas com erro de digitação, 3 datas fora do intervalo aceito e 3 IDs duplicados.
- Os IDs em branco **não eram aleatórios**: eles se concentravam nos anos mais recentes (21% em 2024, 31% em 2025 e 20% em 2026). A regra inicial descartava essas linhas, o que eliminava justamente os dados mais relevantes para a tendência. A regra foi revista, e as linhas passaram a ser aproveitadas.

### Modelo

O R² dos três produtos ficou entre **0,06 e 0,32**. O sinal de tendência nos dados reais é mais fraco do que na base sintética, porque o preço real também depende de fatores que o modelo não observa, como contratos, descontos e a troca entre fornecedores ao longo do tempo. O critério de confiança protege a recomendação nesses casos.

## Leitura conjunta

A base sintética mostra que **o método funciona quando o sinal existe**. A base real mostra, com honestidade, que **nos dados práticos o sinal é mais fraco** e que o sistema se protege disso.

## Desempenho em produção

- Planilha de **5.000 pedidos** processada em cerca de **15 segundos** no sistema publicado, com gravação em lotes de 500.
- Pipeline completo (148 testes e deploy) em cerca de **3 minutos**.