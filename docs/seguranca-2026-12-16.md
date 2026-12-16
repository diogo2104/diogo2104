# GitHub Master — Etapa 2: segurança (16/12/2026)

Escopo: 12 repositórios públicos, sendo 11 aplicações e o perfil. Auditoria realizada enquanto a execução remota de CI permanece bloqueada. Nenhum repositório privado, dado de produção, credencial ativa, volume ou histórico foi alterado.

## Evidências

- Inventário dos 12 repositórios: 11 aplicações com SECURITY.md, .gitignore, Dependabot, workflow de verificação de segredos, script e testes.
- Árvores atuais completas consultadas; nenhum arquivo privado .env, chave ou credencial correspondente aos padrões de nomes selecionados foi identificado. Os arquivos Rails credentials.yml.enc são criptografados; sua presença não comprova exposição. O arquivo Kamal inspecionado referencia uma variável/comando, sem valor de chave identificado.
- Consulta histórica na branch padrão por caminho exato: .env na raiz das 11 aplicações e nove caminhos adicionais (backend/.env e backend/config/master.key em Embras e Creperia; backend/.env e frontend/.env em Vendas React; credentials.json e .env.local em ChocaFácil; .env.local em SecureTask). As 20 consultas não retornaram commits. Não é varredura integral de histórico, tags ou branches.
- Dez arquivos selecionados de configuração foram inspecionados quanto aos padrões de tokens/chaves do verificador; nenhum padrão correspondeu. Três arquivos Compose continham credenciais simples de desenvolvimento. Não equivale a uma auditoria integral nem confirma se valores antigos foram reutilizados em ambientes externos.
- As novas regras de .gitignore foram testadas isoladamente via git check-ignore: 10 casos de exclusão e 5 de preservação aprovados. Não representa execução do workflow remoto.

## Alterações em revisão

| Repositório | PR em rascunho | Commit de proteção .gitignore |
| --- | --- | --- |
| Mario-Runner | [#2](https://github.com/diogo2104/Mario-Runner/pull/2) | 0f47f84d1fa6af1e8916afa86750eb9c886960d0 |
| Site-PortalLagoinha | [#2](https://github.com/diogo2104/Site-PortalLagoinha/pull/2) | 8179b1a56e5ed69a5223cd365103613cc297531e |
| depaulasystems | [#5](https://github.com/diogo2104/depaulasystems/pull/5) | e76890dda484d2785ab1c0057d5ee77af71f2236 |
| sistemas-de-vendas-em-java | [#3](https://github.com/diogo2104/sistemas-de-vendas-em-java/pull/3) | 782db55baa0e4a34537b982c60839e57ad318c0f |
| Estruturador-de-dados | [#3](https://github.com/diogo2104/Estruturador-de-dados/pull/3) | ef7be9f24c45bc7099f49cc7967e714b107257d1 |
| projeto-embras | [#9](https://github.com/diogo2104/projeto-embras/pull/9) | 4cc6a224702cd0ff1d8f3b8b943001f9b987cff6 |
| Sistemas-de-Vendas-React | [#1](https://github.com/diogo2104/Sistemas-de-Vendas-React/pull/1) | 3c3a551adf1f54d076ebeffcebdd1eb0d1b9a4d4 |
| sistem-creperia | [#1](https://github.com/diogo2104/sistem-creperia/pull/1) | 052e5362528329d7ada493e3d09c48baeaa83a02 |
| portifolio | [#5](https://github.com/diogo2104/portifolio/pull/5) | 76821f1aff0b493ed3d4e537147112af19ab6964 |
| chocafacil-mobile | [#5](https://github.com/diogo2104/chocafacil-mobile/pull/5) | 7ca33dabe41c66ae998280e6a758027a50d7c0cb |
| securetask-rust-api | [#5](https://github.com/diogo2104/securetask-rust-api/pull/5) | a72c85e747ed4ab6505de45121145bad0c08ffe4 |

As 11 alterações de .gitignore incluem as regras ausentes para .envrc e variantes, chaves SSH, .netrc, .pypirc, credentials.json e extensão .p8, alinhadas ao verificador existente. Os commits foram conferidos nas listas dos PRs.

| Projeto | Compose: senha obrigatória por variável | Documentação de configuração e rotação |
| --- | --- | --- |
| Embras | 7393cff568367c701edaf18ead71a38b9868d5f5 | de7fefbcfc0a3aa76efb201e89a88678a549fd40 |
| Creperia | 5c12bd25918bfb716ff073f200780671e5574937 | 6544154126438f37313f93283c14b3b6f7ebfd99 |
| SecureTask | e49a68cc5850d1c2161a2e31fd0e1ed8acd5c58c | 2cb9551f86ed205d66c296dfe4488a26fbae1b91 |

Os três arquivos foram relidos e as interpolações obrigatórias confirmadas; nenhuma inicialização Docker/PostgreSQL foi executada. Em instalações existentes, a variável não altera a senha persistida no banco. Não remover volumes; coordenar backup e rotação. Nenhum segredo foi rotacionado automaticamente.

## Pendências para aprovação

- A conexão não disponibiliza endpoints administrativos Dependabot/secret scanning; contagem de vulnerabilidades e alertas não determinada.
- A clonagem HTTPS neste ambiente falhou por DNS. Falta varredura integral dos conteúdos, histórico e refs e revisão de eventuais credenciais expostas. Revogar/rotacionar somente com autorização e acesso ao ambiente correspondente.
- Verificar proteções administrativas, permissões e alertas na interface do GitHub.
- Executar CI, testes, Compose e conexão PostgreSQL. Integrar as revisões individualmente após validação. As branches principais das aplicações continuam intactas.
- Etapa 1 continua pendente de homologação. Etapa 2 avançou com 17 commits técnicos/documentais em rascunhos, mas não está integralmente homologada.

Este registro não declara ausência de vulnerabilidades ou certificação de segurança.
