# Cálculo do TCO

## A fórmula

```
custo_financeiro = preço_ajustado_pela_tendência + frete_por_unidade
TCO = custo_financeiro × (1 + 0,30 × taxa_de_atraso + 0,20 × taxa_de_avaria)
```

| Componente | Como é calculado |
|:--|:--|
| Preço ajustado | Preço médio histórico do fornecedor × fator de tendência do produto |
| Frete por unidade | Média de (custo do frete ÷ quantidade) dos pedidos do fornecedor |
| Taxa de atraso | Fração dos pedidos entregues depois do prazo prometido |
| Taxa de avaria | Fração dos pedidos com avaria |

## Por que frete por unidade

A primeira versão usava o frete médio **por pedido**. Isso penalizava injustamente quem compra em lote grande: um pedido de 50 unidades tem frete maior do que um de 1 unidade, mas o frete **por unidade** é muito menor. Na base real, um fornecedor passou do último para o primeiro lugar com essa correção.

## Por que penalidade proporcional

Preço e frete estão em reais, mas atraso e avaria são taxas (de 0 a 100%). Somar os dois diretamente não faz sentido. A penalidade multiplica o custo financeiro: um fornecedor que atrasa 20% dos pedidos tem o custo aumentado em 0,30 × 0,20 = 6%. O resultado continua em reais e mostra quanto do TCO é custo direto e quanto é risco.

Os pesos (30% para atraso e 20% para avaria) foram definidos como ponto de partida e ficam configuráveis no topo de [`scoring/calcular_tco.py`](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/blob/master/scoring/calcular_tco.py).

## O ajuste de tendência

O preço de referência estimado pelo [[Modelo de IA]] vira um **fator** (preço de referência ÷ média histórica do produto), aplicado igualmente ao preço de todos os fornecedores. Isso preserva a diferença relativa entre eles e leva a comparação para o patamar de preço atual.

O ajuste muda principalmente **quanto** cada fornecedor custa, e não **quem** fica na frente. Na prática:

- a **tendência** responde "quanto devo esperar pagar hoje", que é a referência de negociação;
- o **TCO** responde "de quem comprar".

## O ranking

- Os fornecedores são ordenados do menor para o maior TCO.
- A tela mostra o **Top 3**, com um gráfico da composição do custo de cada um (preço, frete por unidade e risco), e o **ranking completo**.
- Fornecedores com menos de 10 pedidos aparecem com o aviso **"amostra pequena"**: continuam no ranking, mas com uma base estatística mais fraca.