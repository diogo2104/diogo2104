# Auditoria final de apresentação e engenharia — 15/12/2026

Etapa originalmente programada para 16/12, antecipada em 15/12. Escopo: 12 repositórios públicos da conta diogo2104, dos quais 11 são aplicações e um é o perfil. Nenhuma conclusão comercial ou certificação de segurança é atribuída.

## Inventário verificado

| Repositório | Arquivos rastreados | Revisão funcional aberta | PRs Dependabot abertos | Validação restante |
| --- | ---: | --- | ---: | --- |
| Mario-Runner | 18 | [#2](https://github.com/diogo2104/Mario-Runner/pull/2) | 1 | Navegador real e CI |
| Site-PortalLagoinha | 47 | [#2](https://github.com/diogo2104/Site-PortalLagoinha/pull/2) | 1 | Navegação, mídia e CI |
| depaulasystems | 103 | [#5](https://github.com/diogo2104/depaulasystems/pull/5) | 4 | Build, contato, publicação |
| sistemas-de-vendas-em-java | 15 | [#3](https://github.com/diogo2104/sistemas-de-vendas-em-java/pull/3) | 2 | CI e revisão final |
| Estruturador-de-dados | 79 | [#3](https://github.com/diogo2104/Estruturador-de-dados/pull/3) | 3 | Lockfile npm, build |
| projeto-embras | 122 | [#9](https://github.com/diogo2104/projeto-embras/pull/9) | 9 | Angular, Rails, PostgreSQL e autorização |
| Sistemas-de-Vendas-React | 131 | [#1](https://github.com/diogo2104/Sistemas-de-Vendas-React/pull/1) | 4 | Build, MySQL/InnoDB, autenticação |
| sistem-creperia | 180 | [#1](https://github.com/diogo2104/sistem-creperia/pull/1) | 6 | Lockfiles, Ruby/Rails, frontend e persistência |
| portifolio | 84 | [#5](https://github.com/diogo2104/portifolio/pull/5) | 4 | Build, links e publicação |
| chocafacil-mobile | 43 | [#5](https://github.com/diogo2104/chocafacil-mobile/pull/5) | 3 | Expo, SQLite, Android e notificações |
| securetask-rust-api | 32 | [#5](https://github.com/diogo2104/securetask-rust-api/pull/5) | 4 | Cargo.lock, compilação, PostgreSQL, JWT e TLS |
| diogo2104 | 4 | — | 0 | Metadados e projetos fixados |
| **Total antes das alterações documentais desta rodada** | **858** | **11** | **41** | |

Todos os 12 possuem README. Os 11 projetos de aplicação possuem arquitetura documentada, SECURITY.md, .gitignore, configuração Dependabot, workflow de verificação de credenciais, script local e testes do script. Nove possuem também workflow de build/sintaxe na branch principal; Creperia tem proposta de workflow de sintaxe no PR de revisão e Estruturador não possui pipeline de build. Isso não significa execução aprovada.

## Segurança e dependências

- As 12 árvores consultadas estavam completas (não truncadas); nenhum dos 858 caminhos correspondia à seleção de nomes sensíveis: .env privados, .envrc, chaves, arquivos credentials.json e extensões de chaves/certificados.
- Os hashes Git dos scripts de verificação e dos testes são idênticos nos 11 projetos: `b67d8e9c89e8744481e7ffd72278fc242600009f` e `73d5973ceccf1c717e5cedbe952c313abe2c1d34`, respectivamente.
- Os seis testes do verificador foram reexecutados nesta rodada em repositórios temporários e passaram. Os arquivos locais testados coincidem com os hashes acima. Não foi executado um scanner integral dos conteúdos de todos os repositórios nem de todo o histórico.
- Cinco lockfiles npm versionados possuem dependências de raiz coerentes com package.json (De Paula Systems, Portfólio, Vendas React, Embras e ChocaFácil). Não é prova de npm ci ou de ausência de vulnerabilidades.
- Faltam package-lock.json no Estruturador e no frontend da Creperia, Cargo.lock no SecureTask e conciliação de Gemfile.lock/Ruby na Creperia.
- 41 propostas Dependabot identificadas. Atualizações de versões principais de imagens Ruby, Node, Rust, actions e bibliotecas devem ser tratadas com testes e revisão de compatibilidade, sem auto-merge. A API administrativa de alertas não está acessível pela conexão utilizada; número de vulnerabilidades confirmado: não determinado.

## CI e condições de integração

A execução mais recente consultada do workflow de verificação de credenciais nos 11 projetos apresenta failure. Em execuções anteriormente investigadas, nenhum runner ou etapa foi registrado; logs de jobs retornaram 404. A causa exata não foi confirmada. A consulta administrativa de permissões Actions não é disponibilizada pela conexão utilizada. A clonagem por HTTPS neste ambiente falhou na resolução DNS; não foi possível executar instalações completas de dependências.

Os 11 PRs funcionais continuam em rascunho. Não houve merge, deploy, alteração de dados, reescrita de histórico ou modificação de projeto privado nesta auditoria. Não liberar por contagem de commits. Os testes anteriores e suas limitações estão registrados em [validação de 15/12](validacao-2026-12-15.md) e [integração antecipada](integracao-testes-2026-12-14.md).

## Perfil e empregabilidade

Todos os repositórios públicos foram identificados. Cinco não têm descrição (Mario Runner, De Paula Systems, Estruturador, Embras, Creperia); todos os 12 estão sem tópicos ou homepage configurados no inventário. A conexão não expõe edição de metadados ou pins. Veja [configuração recomendada](configuracao-perfil.md).

O perfil já pode ser usado em candidaturas, com apresentação fiel de protótipos e projetos em desenvolvimento. Priorizar evidências de decisões arquiteturais, código compreendido pelo autor, testes reproduzíveis e demonstrações reais. Não atribuir senioridade ou homologação exclusivamente à quantidade de commits.

## Conclusão

A auditoria documental e de inventário foi executada. A conclusão técnica integral permanece bloqueada por CI, dependências, builds, integrações, homologação de banco/mobile, revisão de alertas/histórico e metadados. O prazo originalmente planejado não substitui os critérios de qualidade. Próxima ação: identificar mensagem exata de falha na interface Actions, preparar ambiente local completo e liberar revisões individualmente após aprovação.
