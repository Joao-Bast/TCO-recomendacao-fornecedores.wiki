# Infraestrutura e Segurança

## Infraestrutura

| Componente | Função |
|:--|:--|
| **Docker** | Empacota a aplicação com Python 3.12 e as dependências fixadas. O contêiner roda sem usuário root. |
| **Google Cloud Run** | Executa o contêiner. Escala automaticamente e só consome recursos quando recebe acesso. |
| **Google Cloud SQL** | Banco PostgreSQL gerenciado. A conexão é feita por socket interno, sem expor o banco à internet. |
| **Secret Manager** | Guarda a senha do banco e a chave da sessão do Flask. |
| **Artifact Registry** | Guarda as imagens Docker geradas a cada deploy. |

## Entrega contínua (CI/CD)

```mermaid
flowchart LR
    P["git push na master"] --> T["GitHub Actions<br/>job testes: pytest"]
    T -->|passou| D["job deploy<br/>autenticação sem chave"]
    T -->|falhou| X["deploy bloqueado"]
    D --> CB["Cloud Build<br/>imagem Docker"]
    CB --> AR["Artifact Registry"]
    AR --> CR["Cloud Run<br/>tco-app"]
    SM["Secret Manager<br/>senha do banco e chave Flask"] --> CR
    CR <--> SQL[("Cloud SQL<br/>PostgreSQL")]
    GH["Repositório GitHub"] -.-> SON["SonarCloud<br/>análise estática"]
```

A cada push na branch `master`:

1. **Job de testes:** instala as dependências (só pacotes pré-compilados) e roda os 148 testes com Python 3.12, a mesma versão da imagem Docker.
2. **Job de deploy:** roda só se os testes passarem. Ele se autentica no Google Cloud e publica a nova versão no Cloud Run.

Para que o pipeline não mude sozinho:

- as ações do GitHub estão fixadas pelo **hash do commit**, e não por versão;
- o sistema operacional do executor está fixado em `ubuntu-24.04`.

![Pipeline no GitHub Actions](https://github.com/Joao-Bast/TCO-recomendacao-fornecedores/raw/master/docs/imagens/actions.png)

## Segurança

- **Nenhuma senha no código.** As senhas ficam no Secret Manager em produção e num arquivo `.env` local, que está no `.gitignore`.
- **Deploy sem chave armazenada.** O GitHub Actions se autentica no Google Cloud por **Workload Identity Federation**: não existe chave de conta de serviço guardada em lugar nenhum. A permissão vale só para este repositório.
- **Permissões mínimas.** A conta usada no deploy tem só as permissões necessárias para publicar no Cloud Run, sem acesso de administrador ao projeto.
- **Proteção contra injeção de HTML.** Todo texto vindo da planilha (como nomes de fornecedores) e todas as mensagens de erro são tratados antes de aparecer na tela. Uma planilha não consegue executar código na página de quem a envia.
- **Modo debug desligado em produção.** Ele só é ativado localmente, pela variável `FLASK_DEBUG`.

## Privacidade e LGPD

- **Sem cadastro e sem dados pessoais.** O sistema trabalha só com dados de compras (fornecedores, produtos, preços e prazos).
- **Isolamento por sessão.** Cada upload recebe um identificador aleatório guardado num cookie assinado. Um usuário nunca vê os dados de outro.
- **Retenção mínima.** Os dados enviados são **apagados automaticamente após 24 horas**.
- **Dados reais fora do repositório.** A base real da empresa, usada com autorização, foi analisada só localmente. O repositório público contém apenas a base sintética, e o `.dockerignore` impede que dados reais entrem na imagem Docker.