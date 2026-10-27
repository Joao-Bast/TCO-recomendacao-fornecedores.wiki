# Como Usar e Executar

## Guia do usuário

1. Acesse o sistema: https://tco-app-254798258391.us-central1.run.app
2. Clique em **Baixar planilha** e preencha com o histórico de compras, um pedido por linha. A aba "Instrucoes" da planilha explica cada coluna.
3. Envie a planilha. O sistema informa quantos pedidos foram aceitos e quantos foram rejeitados.
4. Escolha um produto e clique em **Calcular recomendação**.
5. Leia o resultado:
   - **Tendência do preço:** use o preço de referência como base na negociação.
   - **Top 3:** os fornecedores de menor custo total, com a composição do custo de cada um.
   - **Ranking completo:** todos os fornecedores do produto, com o TCO de cada um.

Para testar sem dados próprios, use a base sintética: [dados_sinteticos.xlsx](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/blob/master/dados_sinteticos/dados_sinteticos.xlsx). Os itens mais didáticos são o **A** (alta), o **D** (queda), o **E** (salto) e o **J** (sem tendência).

### Colunas da planilha

| Coluna | Conteúdo |
|:--|:--|
| `ID_Pedido` | Número do pedido (opcional) |
| `Nome_Fornecedor` | Nome do fornecedor |
| `Produto` | Nome do produto |
| `Unidade_Medida` | KG ou LITROS |
| `Data_Compra` | Data da compra (dia/mês/ano) |
| `Quantidade` | Quantidade comprada |
| `Preco_Unitario` | Preço por unidade |
| `Custo_Frete` | Custo total do frete do pedido |
| `Prazo_Entrega_Prometido_Dias_Uteis` | Prazo prometido pelo fornecedor |
| `Tempo_Entrega_Real_Dias_Uteis` | Tempo que a entrega realmente levou |
| `Pedido_Sofreu_Atraso` | SIM ou NAO |
| `Pedido_Sofreu_Avaria` | SIM ou NAO |

## Executar localmente (desenvolvimento)

1. **Clone o repositório e crie o ambiente virtual:**

```bash
git clone https://github.com/Joao-Bast/TCO-recomendacao-fornecedores.git
cd TCO-recomendacao-fornecedores
python -m venv .venv
.venv\Scripts\activate          # Windows (no Linux/Mac: source .venv/bin/activate)
pip install -r requirements-dev.txt
```

2. **Crie o banco** `tcc_fornecedores` no PostgreSQL e as tabelas:

```sql
CREATE TABLE fornecedor (
    id    SERIAL PRIMARY KEY,
    nome  VARCHAR(100) NOT NULL UNIQUE
);

CREATE TABLE produto (
    id              SERIAL PRIMARY KEY,
    nome            VARCHAR(100) NOT NULL UNIQUE,
    unidade_medida  VARCHAR(10) NOT NULL CHECK (unidade_medida IN ('KG', 'LITROS'))
);

CREATE TABLE pedido (
    id                            SERIAL PRIMARY KEY,
    id_pedido_origem              INTEGER,
    fornecedor_id                 INTEGER NOT NULL REFERENCES fornecedor(id),
    produto_id                    INTEGER NOT NULL REFERENCES produto(id),
    data_compra                   DATE NOT NULL,
    quantidade                    NUMERIC(10,2) NOT NULL,
    preco_unitario                NUMERIC(10,2) NOT NULL,
    custo_frete                   NUMERIC(10,2) NOT NULL,
    prazo_entrega_prometido_dias  INTEGER NOT NULL,
    tempo_entrega_real_dias       INTEGER NOT NULL,
    sofreu_atraso                 BOOLEAN NOT NULL,
    sofreu_avaria                 BOOLEAN NOT NULL,
    criado_em                     TIMESTAMP DEFAULT NOW(),
    sessao_id                     UUID NOT NULL
);

CREATE INDEX idx_pedido_produto ON pedido(produto_id);
CREATE INDEX idx_pedido_fornecedor ON pedido(fornecedor_id);
CREATE INDEX idx_pedido_sessao ON pedido(sessao_id);
```

3. **Crie o arquivo `.env`** na raiz (ele não vai para o repositório):

```
DB_HOST=localhost
DB_PORT=5432
DB_NAME=tcc_fornecedores
DB_USER=postgres
DB_PASSWORD=sua_senha
FLASK_SECRET_KEY=um_texto_longo_e_aleatorio
FLASK_DEBUG=true
```

4. **Rode a aplicação** e acesse http://localhost:5000

```bash
python app.py
```

5. **Rode os testes:**

```bash
pytest
```

6. **(Opcional) Gere a base sintética:**

```bash
python scripts/gerar_dados_sinteticos.py
```

7. **(Opcional) Rode com Docker:**

```bash
docker build -t tco-app .
docker run -p 8080:8080 --env-file .env -e DB_HOST=host.docker.internal tco-app
```