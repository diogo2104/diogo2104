# GitHub Master — Etapa 4: qualidade e testes (17/12/2026)

## Escopo e evidências

Foram consultados os 11 PRs de revisão funcional dos repositórios públicos e inventariados os arquivos de testes e workflows nas respectivas branches. Todos os PRs consultados inicialmente permaneciam em rascunho. Três projetos receberam novas alterações. Nenhuma branch principal de aplicação, repositório privado, dado ou ambiente publicado foi alterado.

| Projeto | PR | Commits desta rodada | Testes locais |
| --- | --- | ---: | --- |
| ChocaFácil Mobile | [#5](https://github.com/diogo2104/chocafacil-mobile/pull/5) | 2 | 7/7 em UTC, America/Sao_Paulo e America/New_York |
| Estruturador de Dados | [#3](https://github.com/diogo2104/Estruturador-de-dados/pull/3) | 4 | 4/4 |
| De Paula Systems | [#5](https://github.com/diogo2104/depaulasystems/pull/5) | 4 | 3/3 |

Total: 10 commits de aplicação/testes/CI, 14 casos distintos, 28 execuções de casos aprovadas (não 28 casos distintos). Node v22.16.0 com node --experimental-strip-types --test; três módulos TypeScript verificados separadamente com tsc --noEmit --strict --target es2022.

ChocaFácil: os dois arquivos originais foram reproduzidos localmente e conferidos pelo hash Git (7ca2902617bbc0686a9872eb74b932c16d337fbc e 83073fda70ccfea575d58394004283eeb9eeda5a). Ao acrescentar dois testes, 5 passaram e 2 falharam antes das alterações. O construtor Date com ano numérico de 1 a 99 deslocava o ano para 1900–1999. A correção preserva o ano da data-base; hatchingProgress recebe uma data de referência opcional, com padrão anterior mantido, para permitir testes determinísticos. Não houve homologação de notificações do Android, SQLite ou transições DST nas horas inexistentes.

Estruturador: extração da busca de nomes fictícios, normalização de acentos/capitalização e tratamento literal da consulta; testes de vazio, ausência de resultado e pontuação. Nenhum upload ou processamento de arquivos foi implementado.

De Paula Systems: extração da construção do mailto, rejeição de campos só com espaços e feedback por role=alert. Testes de destinatário fixo, codificação, caracteres especiais e campos vazios. O formulário continua abrindo um rascunho local, não envia e-mail automaticamente.

## Commits

- ChocaFácil: 14b3bbfda17150941cb4624e83f49d4f067e25ca; c8336df2bfb7060cae6570de4509de96dfc49deb.
- Estruturador: 8e3152216b4e5024ddc4ff4a694d0991d026d5eb; 44ed52aa2fec18a91b914e48a75ba2834753a684; e7676d282d5b0bea3d10c914e979657f959ba60f; 610a36886bebdb0bbdfc4de7ea8dad4a7dd20a67.
- De Paula Systems: c9ff4d61cd6995bcb87e1f96adb2f311e0821f55; fef168226292433b4cc994438465f90a3c23ab58; 852692a0601c2737107e2fea8756f70fea49193b; d5806e7f20737e384230b418e5d84462d5a75ab0.

## Correspondência dos arquivos testados e publicados

| Arquivo | Hash Git verificado após publicação |
| --- | --- |
| ChocaFácil src/utils/date.ts | ac71b70e15d67ab846a9a65930e234ebb9bf10e8 |
| ChocaFácil tests/date.test.mjs | 2bece00e2eab4cf996193610de4c92eee29c7805 |
| Estruturador src/app/lib/fileSearch.ts | a90cc992bcaca5082d7f21eb95d982998404a118 |
| Estruturador tests/fileSearch.test.mjs | dd38100c72dae3368c70acf0c239033b02a8efce |
| De Paula Systems src/app/lib/contactMail.ts | 749a3c98f48872b96343844aaf66b4d5895574a4 |
| De Paula Systems tests/contactMail.test.mjs | 1e2ed1352a9f50434986fff914057da03a4d1aca |

## CI remoto

Consultadas as execuções dos heads dos três PRs. Todos permaneceram abertos em rascunho. Os workflows de build/tipagem e segurança retornaram failure; os três jobs de build/tipagem consultados retornaram steps=null. Não foi confirmada execução efetiva dos testes remotos.

- [ChocaFácil](https://github.com/diogo2104/chocafacil-mobile/actions/runs/50109100754)
- [Estruturador](https://github.com/diogo2104/Estruturador-de-dados/actions/runs/50109195382)
- [De Paula Systems](https://github.com/diogo2104/depaulasystems/actions/runs/50109368628)

## Pendências por projeto

| Projeto | Próxima validação |
| --- | --- |
| Mario-Runner | Testes do jogo e navegador/dispositivo real |
| Portal Lagoinha | Verificador HTML, navegação e mídia |
| De Paula Systems | Instalação npm, build completa, formulário no navegador e acessibilidade |
| Vendas Java | Revalidar compilação e testes Swing do head |
| Estruturador | npm ci, build e busca na interface |
| Embras | Angular, Rails, PostgreSQL e autorização |
| Vendas React | Frontend, PHP, MySQL e autenticação |
| Creperia | Frontend, Ruby, lockfile Bundler, persistência e autorização |
| Portfólio | Build, links e revisão visual |
| ChocaFácil | Tipagem completa, SQLite e dispositivo Android |
| SecureTask | Cargo.lock, compilação, PostgreSQL, autenticação e TLS |

Não foram executados nesta rodada os testes integrais dos outros oito projetos nem builds completas dos três alterados. Os testes locais isolados não substituem homologação integrada. A etapa 4 permanece parcialmente validada; etapas 1–3 têm pendências registradas. A etapa 5 deve preservar os PRs em rascunho até que os critérios de integração sejam atendidos. Não realizar merge para atingir contagem de commits.
