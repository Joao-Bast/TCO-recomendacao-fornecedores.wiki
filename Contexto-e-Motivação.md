# Contexto e Motivação

## O problema

Na área de suprimentos, a escolha de fornecedor costuma ser feita pelo **menor preço unitário**. Essa prática ignora custos que aparecem depois da compra:

- o **frete**, que varia com o fornecedor e com o tamanho do lote;
- os **atrasos**, que podem parar a produção;
- as **avarias**, que geram perda, devolução e retrabalho.

O fornecedor mais barato no orçamento pode ser o mais caro na prática. O **Custo Total de Aquisição (TCO)** junta esses fatores num único valor comparável.

## Objetivos

- **Comparar fornecedores pelo custo total**, combinando preço, frete por unidade, taxa de atraso e taxa de avaria.
- **Dar ao comprador uma referência de preço para negociar**, estimando com aprendizado de máquina o patamar de preço atual de cada produto a partir do histórico.
- **Ser acessível:** qualquer empresa pode usar o sistema enviando uma planilha, sem cadastro e sem depender de plataformas corporativas caras, como SAP Ariba, Coupa e Oracle Procurement.

## Hipótese

A combinação de múltiplos critérios (preço, frete, atraso e avaria) com um modelo de aprendizado de máquina treinado no histórico de compras produz recomendações melhores do que a escolha pelo menor preço. A página [[Resultados]] mostra como essa hipótese foi testada.

## Documento de proposta

O problema de pesquisa, a hipótese, os objetivos e a metodologia estão descritos no artigo: [Artigo_final_N3_PAC7.pdf](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/blob/master/docs/Artigo_final_N3_PAC7.pdf)