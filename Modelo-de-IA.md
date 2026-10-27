# Modelo de IA

## O que o modelo faz

Para cada produto, o modelo aprende como o **preço pago** se comportou ao longo do tempo, usando os pedidos de **todos os fornecedores** daquele produto. De cada pedido, ele recebe três informações:

| Informação | Para quê |
|:--|:--|
| Dias desde a primeira compra | Captar tendências de alta ou queda |
| Quantidade comprada | Captar diferenças de preço entre lotes pequenos e grandes |
| Mês da compra | Captar sazonalidade |

Com o modelo treinado, o sistema pergunta: **qual seria o preço na data da compra mais recente, para uma quantidade típica** (a mediana do histórico)? A resposta é o **preço de referência atual**.

## O que é a "tendência do preço"

A tendência compara o preço de referência com a **média simples de todo o histórico**:

```
variação = preço de referência ÷ média histórica − 1
```

- **Variação positiva:** o patamar atual está acima do que foi praticado ao longo dos anos. Negociar pela média histórica seria irreal.
- **Variação negativa:** o patamar atual está abaixo da média. Há espaço para negociar preços menores.

O preço de referência é uma estimativa do **patamar atual**, que filtra o ruído de pedidos isolados. **Não é uma previsão do futuro.** O uso pretendido é servir de base para o comprador não chegar despreparado a uma negociação.

## Três modelos concorrendo

| Modelo | Bom para |
|:--|:--|
| Regressão Linear | Tendências contínuas (alta ou queda constante) |
| Random Forest | Saltos bruscos e padrões sazonais |
| Gradient Boosting | Combinações de tendência com sazonalidade |

Os três são avaliados por **validação cruzada de 5 partes** (5-fold), e vence o de maior **R² médio**. Nenhum algoritmo venceu em todos os produtos, nem nos dados reais nem nos sintéticos, o que justifica a seleção automática.

## Quando o sistema confia no modelo

```mermaid
flowchart TD
    A["Pedidos do produto na sessão"] --> B{"70 pedidos ou mais?"}
    B -- "Não" --> M1["Usa a média histórica<br/>motivo: poucos pedidos"]
    B -- "Sim" --> C["Treina os 3 modelos<br/>validação cruzada 5-fold"]
    C --> D["Escolhe o maior R² médio"]
    D --> E{"R² maior que zero?"}
    E -- "Não" --> M2["Usa a média histórica<br/>motivo: nenhum modelo superou a média"]
    E -- "Sim" --> F["Preço de referência = previsão na data mais recente"]
    F --> G["Variação = referência ÷ média histórica − 1"]
    M1 --> H["Ajusta o preço de todos os fornecedores pelo mesmo fator"]
    M2 --> H
    G --> H
    H --> I["Calcula o TCO e ordena o ranking"]
```

- **Mínimo de 70 pedidos:** com menos dados, o modelo nem é treinado.
- **R² maior que zero:** o modelo só é usado quando prevê melhor do que a própria média. Um R² negativo ou zero significa que ele não acrescenta nada.

Nos dois casos, o sistema usa a média histórica e **mostra o motivo na tela**. Um modelo fraco nunca contamina a recomendação.

## Reprodutibilidade

- Todos os modelos usam semente fixa (`random_state=42`).
- Os dados são lidos sempre na mesma ordem (`ORDER BY data_compra, id`). Sem esse desempate, linhas com a mesma data vinham em ordem diferente a cada consulta, e o resultado mudava entre execuções.
- Um teste automatizado confirma que os mesmos dados produzem sempre o mesmo resultado.

## Como aparece na tela

O painel **"Tendência do preço"** mostra:

- a variação em destaque: ↑ em vermelho para alta, ↓ em verde para queda (preço subindo é ruim para quem compra);
- o preço de referência atual ao lado da média histórica;
- o modelo vencedor e o quanto ele explica da variação de preço (R²);
- um gráfico do preço médio pago mês a mês, com a média histórica e o preço de referência.

![Painel de tendência](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/raw/master/docs/imagens/painel-item-a.png)

Código: [`modelo/previsao_preco.py`](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/blob/master/modelo/previsao_preco.py)