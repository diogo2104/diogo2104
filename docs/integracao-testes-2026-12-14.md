# GitHub Master — Integração e testes antecipados em 14/12/2026

A atividade originalmente prevista para 15/12 foi iniciada na noite de 14/12. Foram sincronizadas as 11 branches de revisão com as respectivas branches principais usando commits com dois pais. As comparações posteriores retornaram `behind_by: 0` para todas. Nove sincronizações não apresentaram sobreposição de alterações; duas exigiram conciliação de README (Vendas React e SecureTask). Não houve merge das propostas nas branches principais, reescrita de histórico, deploy nem alteração de bancos de dados.

## Revisões e validação

| Projeto | Revisão | Commit de sincronização | Resultado local nesta rodada | Pendente |
| --- | --- | --- | --- | --- |
| Mario-Runner | [PR #2](https://github.com/diogo2104/Mario-Runner/pull/2) | [9a6cc8e](https://github.com/diogo2104/Mario-Runner/commit/9a6cc8ed08cd8d496be26c84b34e0f514a5fcc94) | 4 testes de regressão com DOM simulado; sintaxe JS aprovada | Navegador real e controles móveis |
| Site-PortalLagoinha | [PR #2](https://github.com/diogo2104/Site-PortalLagoinha/pull/2) | [789bea0](https://github.com/diogo2104/Site-PortalLagoinha/commit/789bea065278de3a2480cf85af4885e565009131) | Sincronização verificada | Navegação, mídia, HTML e segurança do acesso demonstrativo |
| depaulasystems | [PR #5](https://github.com/diogo2104/depaulasystems/pull/5) | [7caf8bd](https://github.com/diogo2104/depaulasystems/commit/7caf8bd16bb9ec280ad6408d8506366245719ec6) | Sincronização verificada | Build Vite, contato e acessibilidade |
| sistemas-de-vendas-em-java | [PR #3](https://github.com/diogo2104/sistemas-de-vendas-em-java/pull/3) | [9a1a4e5](https://github.com/diogo2104/sistemas-de-vendas-em-java/commit/9a1a4e507613c7101adb9b4a86c0059660c20392) | 32 verificações Swing, compilação JDK 21 | CI e revisão final do protótipo |
| Estruturador-de-dados | [PR #3](https://github.com/diogo2104/Estruturador-de-dados/pull/3) | [496b968](https://github.com/diogo2104/Estruturador-de-dados/commit/496b9688523ea8e4624a9221961db35fb5488e45) | Sincronização verificada | Lockfile npm, build e navegação |
| projeto-embras | [PR #9](https://github.com/diogo2104/projeto-embras/pull/9) | [dd997ec](https://github.com/diogo2104/projeto-embras/commit/dd997ec6df1801601ea3f8a6738957065daa6eb6) | Sincronização verificada | Rails/PostgreSQL, Angular, concorrência e autorização |
| Sistemas-de-Vendas-React | [PR #1](https://github.com/diogo2104/Sistemas-de-Vendas-React/pull/1) | [8eca202](https://github.com/diogo2104/Sistemas-de-Vendas-React/commit/8eca20288acefdc677f93ae04f1035754d88615b) | 57 verificações de regras monetárias, quantidades e recebíveis | HTTP completo, MySQL/InnoDB, autenticação, frontend e transações |
| sistem-creperia | [PR #1](https://github.com/diogo2104/sistem-creperia/pull/1) | [d2527a1](https://github.com/diogo2104/sistem-creperia/commit/d2527a1b641baf4a53bf35a67c0a79fa6e3eff71) | 3 testes da sequência de identificadores demonstrativos | Ruby/lockfile, build, integração, persistência e autenticação |
| portifolio | [PR #5](https://github.com/diogo2104/portifolio/pull/5) | [b8e47bd](https://github.com/diogo2104/portifolio/commit/b8e47bd9f355184c4c1e80b8530427cdd7b5cd94) | Sincronização verificada | Build, navegação, contatos e conteúdo |
| chocafacil-mobile | [PR #5](https://github.com/diogo2104/chocafacil-mobile/pull/5) | [fa81082](https://github.com/diogo2104/chocafacil-mobile/commit/fa81082b8b9c2627b96a3baeef7c91f9193c1e30) | 5 testes de calendário em dois fusos | Expo, SQLite integrado, notificações e aparelho real |
| securetask-rust-api | [PR #5](https://github.com/diogo2104/securetask-rust-api/pull/5) | [279a076](https://github.com/diogo2104/securetask-rust-api/commit/279a07639893739f96a7c2c74bf667297d860532) | Sincronização verificada | Cargo, PostgreSQL, JWT, TLS e Docker |

## Evidências reproduzíveis

Os 12 arquivos de código e testes usados nas verificações abaixo tiveram seus hashes de blob Git comparados aos publicados nas respectivas branches sincronizadas. Foram executados em ambiente local isolado, sem banco comercial:

- Java 21: compilar os dois arquivos do protótipo com `javac -Xlint:all -encoding UTF-8`, executar `sistemaDeVendas.MenuSmokeTest` com Xvfb; 32 verificações aprovadas, inclusive janela visível.
- Mario Runner, Node 22.16.0: `node --check script.js` e `node --test tests/game.test.mjs`; 4 testes aprovados com DOM simulado.
- Vendas React, PHP CLI: `php backend/vendas/money_test.php` (23 verificações) e `php backend/tests/sale_validation_test.php` (34).
- Creperia, Node 22.16.0: `node --experimental-strip-types --test frontend/tests/demoId.test.mjs`; 3 testes aprovados.
- ChocaFácil, Node 22.16.0: `node --experimental-strip-types --test tests/date.test.mjs` com TZ America/Sao_Paulo e America/New_York; 5 testes aprovados em cada execução.

Total de 101 verificações distintas aprovadas; 106 execuções contando a repetição em outro fuso. Não representa cobertura integral nem homologação. A clonagem completa e instalação de dependências pela internet não estavam disponíveis no ambiente local; não foi executada build integral dos projetos web, teste Rust, integração MySQL/PostgreSQL ou teste Android nesta rodada.

## Bloqueio de integração remota

As seguintes execuções do GitHub Actions nas branches sincronizadas retornaram failure com zero etapas e sem runner registrado:

- [Mario Runner](https://github.com/diogo2104/Mario-Runner/actions/runs/49407279802)
- [Vendas Java](https://github.com/diogo2104/sistemas-de-vendas-em-java/actions/runs/49407381143)
- [Creperia](https://github.com/diogo2104/sistem-creperia/actions/runs/49407469097)
- [ChocaFácil](https://github.com/diogo2104/chocafacil-mobile/actions/runs/49407546372)
- [Vendas React](https://github.com/diogo2104/Sistemas-de-Vendas-React/actions/runs/49407652880)

A causa exata permanece indeterminada. Não contornar a CI nem desabilitar proteções para mesclar. Verificar a mensagem exibida na interface, políticas de Actions, disponibilidade de runners e eventuais restrições da conta.

## Próximas prioridades

1. Diagnosticar Actions e repetir a validação sobre os commits sincronizados.
2. Testar aplicações completas em ambientes isolados; priorizar Java e Mario para revisão final por serem escopos menores.
3. Revisar alertas de dependências e lockfiles, sem confundir PR de atualização com vulnerabilidade confirmada.
4. Integrar somente revisões aprovadas e realizar auditoria final, incluindo demos, links, descrições, tópicos e projetos fixados.
5. Distinguir apresentação profissional de prontidão comercial: autenticação, persistência, segurança e homologação de cada sistema permanecem critérios separados.

Este registro complementa o [relatório de segurança de 14/12](revisao-tecnica-2026-12-14.md) e não certifica produção.
