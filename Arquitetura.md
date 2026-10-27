# Arquitetura

## Visão geral

A aplicação é organizada em camadas, com a interface separada da lógica de negócio:

1. **Apresentação:** página web (`templates/index.html`) em HTML, CSS e JavaScript puros, sem bibliotecas externas.
2. **Aplicação:** rotas Flask (`app.py`) que recebem as requisições e chamam os módulos de negócio.
3. **Negócio:**
   - **ETL** (`etl/processar_upload.py`): valida e grava a planilha enviada.
   - **Modelo** (`modelo/previsao_preco.py`): estima a tendência de preço de cada produto. Ver [[Modelo de IA]].
   - **Scoring** (`scoring/calcular_tco.py`): calcula o TCO e monta o ranking. Ver [[Cálculo do TCO]].
4. **Dados:** PostgreSQL (Cloud SQL em produção).

```mermaid
flowchart LR
    U["Usuário no navegador"] -->|HTTPS| FE["Interface web<br/>templates/index.html"]
    FE -->|"/upload · /produtos · /ranking"| API["Flask · app.py<br/>Gunicorn no Cloud Run"]
    API --> ETL["ETL<br/>etl/processar_upload.py"]
    API --> SC["Scoring TCO<br/>scoring/calcular_tco.py"]
    SC --> ML["Modelo de tendência<br/>modelo/previsao_preco.py"]
    ETL --> DB[("PostgreSQL<br/>Cloud SQL")]
    SC --> DB
    ML --> DB
```

## Tecnologias

| Camada | Tecnologia |
|:--|:--|
| Linguagem | Python 3.12 |
| Aplicação web | Flask 3.1 e Gunicorn 26.2 |
| Dados e ML | pandas 3.0, NumPy 2.5 e scikit-learn 1.9 |
| Banco de dados | PostgreSQL, com SQLAlchemy 2.0 e psycopg2 2.9 |
| Planilhas | openpyxl 3.1 |
| Testes | pytest 9.1 |
| Infraestrutura | Docker, Google Cloud Run, Cloud SQL e Secret Manager |
| Qualidade e CI/CD | GitHub Actions e SonarCloud |

Todas as versões estão fixadas em `requirements.txt` e `requirements-dev.txt`, incluindo as dependências indiretas.

## Modelo conceitual

| Entidade | Tipo | Responsabilidade principal |
|:--|:--|:--|
| **Fornecedor** | Tabela `fornecedor` | Identifica cada fornecedor pelo nome. |
| **Produto** | Tabela `produto` | Identifica cada produto e sua unidade de medida (KG ou LITROS). |
| **Pedido** | Tabela `pedido` | Uma compra: data, quantidade, preço, frete, prazos, atraso, avaria e a sessão de origem. |
| **Sessão** | Coluna `sessao_id` (UUID) + cookie | Isola os dados de cada usuário que envia uma planilha. |
| **Tendência do preço** | Resultado do modelo | Preço de referência atual, média histórica, variação, modelo vencedor e R². |
| **Ranking de TCO** | Resultado do cálculo | TCO de cada fornecedor e sua posição para o produto escolhido. |

```mermaid
erDiagram
    FORNECEDOR ||--o{ PEDIDO : "fornece"
    PRODUTO ||--o{ PEDIDO : "é comprado em"
    FORNECEDOR {
        int id PK
        string nome
    }
    PRODUTO {
        int id PK
        string nome
        string unidade_medida
    }
    PEDIDO {
        int id PK
        int id_pedido_origem
        int fornecedor_id FK
        int produto_id FK
        date data_compra
        numeric quantidade
        numeric preco_unitario
        numeric custo_frete
        int prazo_entrega_prometido_dias
        int tempo_entrega_real_dias
        boolean sofreu_atraso
        boolean sofreu_avaria
        uuid sessao_id
        timestamp criado_em
    }
```

## Fluxo de uma recomendação

```mermaid
sequenceDiagram
    actor U as Usuário
    participant F as Interface web
    participant A as Flask
    participant E as ETL
    participant S as Scoring TCO
    participant M as Modelo de tendência
    participant B as PostgreSQL
    U->>F: envia a planilha .xlsx
    F->>A: POST /upload
    A->>E: processar_planilha_upload(arquivo, sessao_id)
    E->>B: apaga sessões com mais de 24 h
    E->>B: grava os pedidos válidos em lotes de 500
    A-->>F: válidos e rejeitados + cookie de sessão
    U->>F: escolhe o produto
    F->>A: POST /ranking
    A->>S: calcular_ranking(produto, sessao_id)
    S->>B: agrega os pedidos por fornecedor
    S->>M: analisar_tendencia(produto, sessao_id)
    M->>B: lê o histórico do produto
    M-->>S: preço de referência e tendência
    S-->>A: ranking completo
    A-->>F: tendência, Top 3 e ranking completo
    F-->>U: painel, gráficos e ranking
```

## Rotas da aplicação

| Rota | Método | Função |
|:--|:--|:--|
| `/` | GET | Página principal |
| `/planilha-modelo` | GET | Download da planilha-modelo |
| `/upload` | POST | Recebe a planilha, valida, grava e abre a sessão |
| `/produtos` | GET | Lista os produtos da sessão |
| `/ranking` | POST | Tendência do preço, Top 3 e ranking completo |

## Upload e validação

O módulo `etl/processar_upload.py`:

- confere se a planilha tem todas as colunas obrigatórias;
- valida **linha a linha** e rejeita só as linhas com problema, informando o motivo:
  - data inválida ou em branco;
  - unidade desconhecida;
  - número inválido (por exemplo, uma data no lugar do preço);
  - fornecedor ou produto vazio;
  - `ID_Pedido` duplicado;
- aceita variações comuns: `L`, `Lt` e `Litro` viram LITROS; `Kg` e `Quilos` viram KG; `12,5` vira 12.5;
- grava os pedidos válidos **em lotes de 500**, numa única transação: ou entram todos, ou nenhum;
- a cada upload, apaga os dados de sessões com mais de **24 horas**.

## Sistema genérico e multiusuário

O sistema não foi construído para uma empresa específica:

- qualquer pessoa pode baixar a planilha-modelo, preencher com seus dados e receber recomendações, **sem cadastro**;
- produtos e fornecedores novos entram pela planilha, sem nenhuma mudança no código;
- cada envio recebe uma **sessão isolada**, e um usuário nunca vê os dados de outro;
- as regras do negócio ficam em constantes no topo dos módulos e são fáceis de ajustar: pesos do TCO, mínimo de 70 pedidos, critério de confiança do modelo, tamanho do lote e tempo de retenção.