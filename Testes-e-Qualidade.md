# Testes e Qualidade

## Testes automatizados

O projeto tem **148 testes automatizados** (pytest), que rodam a cada push no GitHub Actions. O deploy só acontece se todos passarem. Nenhum teste depende do banco de dados real: as consultas são substituídas por um banco falso em memória.

| Arquivo | Testes | O que cobre |
|:--|:--:|:--|
| `tests/test_upload.py` | 45 | Conversões de valores, contrato com a planilha-modelo e o fluxo completo do upload com dados problemáticos |
| `tests/test_modelo.py` | 20 | Regra dos 70 pedidos, critério de confiança (R²), reprodutibilidade, tendência e série mensal |
| `tests/test_tco.py` | 21 | Fórmula do TCO, ordenação do ranking, ajuste de tendência e campos lidos pela interface |
| `tests/test_rotas.py` | 15 | Rotas HTTP, códigos de erro e isolamento entre sessões de usuários diferentes |
| `tests/test_dados_sinteticos.py` | 47 | Validação do sistema completo com a base sintética de resultado conhecido |

### Defeitos encontrados pelos testes

Durante a escrita dos testes, foram encontrados e corrigidos dois defeitos reais, antes que algum usuário os encontrasse:

1. **Data em branco passava como válida.** O valor vazio virava uma "data nula" do pandas, que não era reconhecida como inválida, e o upload inteiro quebrava na gravação.
2. **`ID_Pedido` em branco era enviado ao banco como `NaN`.** O PostgreSQL recusa `NaN` numa coluna inteira. O campo é opcional na planilha-modelo, então qualquer usuário que o deixasse vazio teria o upload recusado.

### Exemplo: "o mais barato não é o melhor"

O teste `test_o_mais_barato_nao_e_o_melhor` verifica a tese central do projeto em cada um dos 10 produtos da base sintética.

**1. Preparar.** A base sintética é gerada com perfis de fornecedor conhecidos. O Fornecedor 1 tem o menor preço, mas atrasa 60% das entregas e tem 20% de avaria.

**2. Executar.** O sistema calcula a tendência do preço e o ranking de TCO do produto, exatamente como faz em produção.

**3. Verificar.**

```python
precos = resultado["pedidos"].groupby("Nome_Fornecedor")["Preco_Unitario"].mean()
mais_barato = precos.idxmin()

assert mais_barato == "Fornecedor 1"
assert resultado["ordem_obtida"][0] != mais_barato
```

O teste confirma que o Fornecedor 1 tem de fato o menor preço médio e que, mesmo assim, ele não fica em primeiro lugar no ranking de TCO. Se uma alteração futura fizesse o sistema voltar a escolher pelo menor preço, este teste falharia.

![Resultado dos testes](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/raw/master/docs/imagens/pytest.png)

### Como rodar os testes

```bash
pip install -r requirements-dev.txt
pytest
```

## Análise estática (SonarCloud)

| Critério | Nota |
|:--|:--:|
| Quality Gate | Aprovado |
| Security | A |
| Reliability | A |
| Maintainability | A |
| Duplicação | 0,0% |

Na primeira análise, o projeto tinha nota **D em Security** e **C em Reliability**. As correções incluíram:

- execução da imagem Docker sem usuário root;
- versões fixadas de todas as dependências;
- instalação só de pacotes pré-compilados (`--only-binary :all:`);
- modo debug desligado em produção;
- ações do GitHub fixadas pelo hash do commit;
- rótulos de acessibilidade nos campos do formulário;
- remoção de ternários e templates aninhados no JavaScript.

![SonarCloud](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/raw/master/docs/imagens/sonarcloud.png)

## Riscos aceitos com justificativa

| Alerta | Justificativa |
|:--|:--|
| Proteção CSRF | A aplicação não tem login nem ações privilegiadas ligadas à identidade do usuário. O ataque que o CSRF previne (forjar uma ação em nome de uma vítima autenticada) não se aplica. |
| Cópia recursiva no Docker | Mitigada pelo `.dockerignore`, que exclui senhas e dados reais da imagem. |
| Dependências sem verificação por hash | Todas as versões estão fixadas. A verificação por hash exigiria manter hashes por plataforma a cada mudança e fica como trabalho futuro. |
| CVE no Werkzeug (nomes de dispositivo do Windows) | Afeta só o Windows. A produção roda em contêiner Linux. |