# GitHub Master — Etapa 5: integração seletiva (17/12/2026)

## Escopo e decisão de integração

Os 11 PRs de revisão funcional foram consultados, incluindo estado, branch de origem, branch de destino e lista de arquivos alterados. Todos estavam abertos em rascunho e sem conflitos apontados pela API (mergeable=true), mas com mergeable_state=unstable. Nenhum PR funcional foi aprovado ou mesclado.

Foi integrada separadamente apenas a versão de .gitignore de cada branch de revisão, mediante comparação com o arquivo atual (alterações aditivas) e validação local independente. Não houve alteração de código funcional, configuração de produção, dados, histórico ou repositórios privados. Commits nas branches principais podem acionar automações externas já configuradas; seu estado não foi verificado.

## Testes e evidências

Git 2.47.3; repositórios temporários isolados. O hash Git dos 11 arquivos testados correspondeu aos blobs das revisões. Em cada arquivo, 14 verificações de exclusão e nove de preservação foram executadas com git check-ignore --no-index, desabilitando o arquivo global de exclusão. Resultado: 253/253 verificações, 23 por aplicação. Foram testados .env, variantes, .envrc, chaves SSH, .netrc, .pypirc, credentials.json, .p8, .pem e .jks; preservados exemplos de ambiente, chaves públicas, código, documentação, lockfiles e credentials.yml.enc. São verificações de regras de exclusão, não testes funcionais nem auditoria integral de segredos.

As árvores principais foram inspecionadas. Nenhum caminho de credencial correspondente aos novos padrões foi encontrado. Vendas Java possui dois arquivos .class já rastreados em sistemas-de-vendas/bin; permanecem intactos. .gitignore não retira arquivos já rastreados nem apaga histórico.

## Integrações confirmadas

| Projeto | Branch | Commit | PR funcional mantido |
| --- | --- | --- | --- |
| Mario-Runner | master | cf174fd605a2b51ed8a9850e83f57b1d112f222d | [#2](https://github.com/diogo2104/Mario-Runner/pull/2) |
| Site-PortalLagoinha | main | 03985efe097a11a2fde2c1ab526415c3981b963f | [#2](https://github.com/diogo2104/Site-PortalLagoinha/pull/2) |
| depaulasystems | main | 21da682b09390487261296a2eae59070663001ca | [#5](https://github.com/diogo2104/depaulasystems/pull/5) |
| sistemas-de-vendas-em-java | main | e1d2416ceea5f39ce9ace04ab939e4571cd6926d | [#3](https://github.com/diogo2104/sistemas-de-vendas-em-java/pull/3) |
| Estruturador-de-dados | master | f26cccfcebfdfd247176bcefa9e30d33040e9f5f | [#3](https://github.com/diogo2104/Estruturador-de-dados/pull/3) |
| projeto-embras | main | 2588d9815e1c6051d6b9d7250d85c84e3032dae0 | [#9](https://github.com/diogo2104/projeto-embras/pull/9) |
| Sistemas-de-Vendas-React | main | 3a830636360992ac4f7b7bf1a997edd4c30dee61 | [#1](https://github.com/diogo2104/Sistemas-de-Vendas-React/pull/1) |
| sistem-creperia | main | d781f45a17ddca5a87d363385e5890649a3c30ee | [#1](https://github.com/diogo2104/sistem-creperia/pull/1) |
| portifolio | main | a29fbcab98af767d7a665568bba8d785533fbaa4 | [#5](https://github.com/diogo2104/portifolio/pull/5) |
| chocafacil-mobile | main | 18d4dd5a867d7952696d79ca8e709324f6da069c | [#5](https://github.com/diogo2104/chocafacil-mobile/pull/5) |
| securetask-rust-api | main | 585dca3004dd4b983aeacab66226123224a4f77c | [#5](https://github.com/diogo2104/securetask-rust-api/pull/5) |

Os 11 blobs foram relidos nas branches principais e coincidiram com os testados. Após as alterações, os 11 PRs continuaram abertos, em rascunho, mergeable=true e unstable. A API lista mudanças desde a base comum, portanto o .gitignore pode continuar aparecendo no diff dos PRs mesmo com conteúdo idêntico nas duas branches.

## Critérios restantes de integração funcional

| Projeto | Bloqueio para merge |
| --- | --- |
| Mario Runner | regressão do jogo e navegador/dispositivo real |
| Portal Lagoinha | navegação e mídia em navegador |
| De Paula Systems | npm ci, build e formulário/acessibilidade |
| Vendas Java | compilação e testes Swing do head; revisar artefatos rastreados |
| Estruturador | npm ci, build e interface |
| Embras | conciliação Ruby, Angular, PostgreSQL e autorização |
| Vendas React | PHP, autenticação, MySQL/InnoDB e frontend |
| Creperia | conciliação Ruby/Bundler, frontend, persistência e autorização |
| Portfólio | build, navegação e revisão visual |
| ChocaFácil | tipagem integral, SQLite e Android |
| SecureTask | Cargo.lock, build, PostgreSQL, JWT e TLS |

A etapa 5 avançou com 11 integrações isoladas; homologação funcional permanece pendente. Etapas 1–4 conservam suas pendências técnicas. Nenhuma proteção foi desativada nem falha mascarada. Próxima etapa: apresentação profissional, sem atribuir a estes projetos homologação não comprovada.
