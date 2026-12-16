# GitHub Master — Etapa 3: dependências (16/12/2026)

Escopo: 11 aplicações públicas e repositório de perfil diogo2104. Etapa antecipada enquanto a homologação das etapas 1 e 2 permanece bloqueada. Não houve alteração em repositórios privados, merge ou deploy.

## Inventário de propostas abertas do Dependabot

Contagem observada em 16/12/2026. São propostas de versões, não quantidade de vulnerabilidades. Alertas administrativos não estão disponíveis por esta conexão.

| Projeto | Propostas | PRs | Revisão de qualidade |
| --- | ---: | --- | --- |
| Mario-Runner | 1 | #1 checkout | [#2](https://github.com/diogo2104/Mario-Runner/pull/2) |
| Site-PortalLagoinha | 1 | #1 checkout | [#2](https://github.com/diogo2104/Site-PortalLagoinha/pull/2) |
| depaulasystems | 4 | #1 checkout, #2 setup-node, #4 motion, #6 MUI | [#5](https://github.com/diogo2104/depaulasystems/pull/5) |
| sistemas-de-vendas-em-java | 2 | #1 checkout, #2 setup-java | [#3](https://github.com/diogo2104/sistemas-de-vendas-em-java/pull/3) |
| Estruturador-de-dados | 3 | #4 checkout, #5 Radix, #6 MUI | [#3](https://github.com/diogo2104/Estruturador-de-dados/pull/3) |
| projeto-embras | 9 | #3 setup-node, #4 checkout, #5 Brakeman, #6 Puma, #7 Node, #8 Nginx, #10 Ruby, #11 Angular, #12 tslib | [#9](https://github.com/diogo2104/projeto-embras/pull/9) |
| Sistemas-de-Vendas-React | 4 | #2 setup-node, #3 checkout, #6 Radix, #7 MUI | [#1](https://github.com/diogo2104/Sistemas-de-Vendas-React/pull/1) |
| sistem-creperia | 6 | #7 Ruby, #8 checkout, #9 Puma, #10 pg, #11 Radix, #12 Tailwind | [#1](https://github.com/diogo2104/sistem-creperia/pull/1) |
| portifolio | 4 | #1 setup-node, #2 checkout, #4 sonner, #6 Radix | [#5](https://github.com/diogo2104/portifolio/pull/5) |
| chocafacil-mobile | 3 | #1 checkout, #2 setup-node, #6 Expo | [#5](https://github.com/diogo2104/chocafacil-mobile/pull/5) |
| securetask-rust-api | 4 | #1 Rust, #2 jsonwebtoken, #3 tower-http, #4 checkout | [#5](https://github.com/diogo2104/securetask-rust-api/pull/5) |
| Total | 41 | 17 Actions, 13 npm, 5 Docker, 4 Bundler, 2 Cargo | 11 revisões |

## Lockfiles e instalação

Cinco lockfiles npm existentes foram lidos e comparados com os respectivos package.json na branch de revisão. Todos são v3, com nome/versão e conjuntos de dependências de raiz coerentes, e URLs HTTP(S) de resolução apontando para registry.npmjs.org.

| Projeto | Entradas npm fixadas | Estado |
| --- | ---: | --- |
| depaulasystems | 353 | existente |
| portifolio | 356 | existente |
| projeto-embras/frontend | 521 | existente |
| Sistemas-de-Vendas-React/frontend | 350 | existente |
| chocafacil-mobile | 689 | existente |
| Estruturador-de-dados | 353 | adicionado na revisão |
| sistem-creperia/frontend | 356 | adicionado na revisão |

Os manifests do Estruturador e De Paula Systems possuem o mesmo hash Git c36df6f6cf281889bb97155d45a2b55fe4eea878 e conteúdo idêntico. O lockfile npm do Estruturador foi copiado do De Paula Systems, com hash confirmado fcffd7578db68fc8e66d06a13e1155bb5e9a1f78. Os manifests do frontend Creperia e Portfólio são igualmente idênticos (fad70421842a36217798e77fa58a1d8d678f77bf); o lockfile copiado possui hash 6f56eb7322931f59ee8fd281c0fbc7100de305fe. Não houve resolução fictícia de versões nem alteração dos manifests. As verificações estáticas não comprovam instalação, integridade de pacotes baixados, compatibilidade com todas as plataformas ou ausência de vulnerabilidades.

Os workflows frontend-build.yml passam a exigir npm ci, sem fallback que gerava lockfile provisório. Os READMEs foram atualizados para npm ci e registram validação pendente.

| Projeto | Lockfile | CI | README |
| --- | --- | --- | --- |
| Estruturador | 6f505f464a28a1078483d90ad3a494532efc035d | b37d565a1a98e8eaaa829ed253998e8a64c837d6 | 884e36ba603a32cac282b6f130b344e78451dbbb |
| Creperia | fea1f7b624fa063fd5946c97883958336295c641 | 229d8987fa47a94d80852698d60af70f30c6ceb0 | dc40b00316807ad45934a43960b3a261a31bf955 |

Releitura pós-publicação: 10 verificações estáticas por projeto (hash do lockfile, versão do formato, nome, versão, quatro conjuntos de dependências, comando no workflow e comando no README): 20/20 aprovadas.

## Divergências e ordem de validação

- Creperia: Gemfile e Dockerfile exigem Ruby 3.3.0, enquanto .ruby-version registra 4.0.2; Gemfile.lock contém Bundler 4.0.8 e divergências das dependências diretas (por exemplo, bcrypt, jwt e rack-cors não constam na seção DEPENDENCIES). Escolher uma versão Ruby compatível e reconstruir o lockfile a partir do Gemfile real com Bundler em ambiente controlado; não copiar lockfile Rails de outro projeto.
- Embras: Gemfile e seção DEPENDENCIES do lockfile foram inspecionados; Dockerfile usa Ruby 3.3, CI e .ruby-version usam 4.0.2. Validar e alinhar runtime e Bundler antes da integração; preservar Ruby 4 como proposta separada, não assumir compatibilidade.
- SecureTask: Cargo.lock ausente. Cargo não está instalado no ambiente local e a resolução DNS para registries externos falhou. Gerar cargo generate-lockfile no toolchain declarado e validar cargo test --locked, clippy --locked e build --locked; somente então versionar o lockfile e exigir --locked na CI e Dockerfile.
- Propostas pontuais (Embras #12 tslib, Portfólio #4 sonner, De Paula Systems #4 motion, Embras #6 Puma e #5 Brakeman): patches consultados; versões na mesma major não garantem compatibilidade, e alguns lockfiles têm mudanças transitivas adicionais. Revisar individualmente após testes.
- Mudanças agrupadas MUI, Radix, Angular, Tailwind e Expo: testar peers, build e regressões de interface; no Expo, validar alinhamento SDK/React Native e dispositivo real.
- Mudanças de major em Actions, Docker, Rust e JWT/HTTP: validar runtime, compatibilidade de APIs, autorização e testes de integração antes de aceitar.
- Priorizar alertas de segurança confirmados assim que houver acesso administrativo. Não fechar, aprovar ou mesclar os 41 PRs automaticamente.

## Limites de validação e encaminhamento

Node 22.16.0 e npm 10.9.2 disponíveis localmente; Cargo e comando bundle indisponíveis. Resolução DNS externa não retornou endereços para GitHub, registry npm ou índice Cargo. Não foi possível executar instalação completa, npm audit, bundle audit, cargo audit ou builds de dependências. CI remoto continua sem homologação. As seis alterações técnicas/documentais desta etapa estão nos PRs de revisão; o relatório é publicado no perfil. Etapa 3 avançada, não homologada integralmente. Próxima etapa: qualidade e testes locais possíveis, seguida da integração condicionada aos critérios de validação.
