# Relatório de revisão — 14/12/2026

## Escopo e como reproduzir

A revisão abrange 11 repositórios públicos de aplicação e o perfil. As alterações de configuração e ferramentas de manutenção estão nas branches principais; alterações funcionais permanecem em pull requests de revisão. Não houve deploy, migração de banco nem alteração de repositórios privados.

Em um clone atualizado de qualquer um dos 11 projetos, com Python 3 e Git:

```sh
python3 -m unittest discover -s tests -p test_secret_guard.py
python3 scripts/secret_guard.py
```

No Windows, use `py -3` no lugar de `python3`, se necessário. O guard lê o conteúdo do índice Git (inclusive alterações preparadas com git add) e não a versão não preparada em disco. Identifica nomes sensíveis e padrões selecionados de chaves e tokens GitHub/AWS/Stripe/Slack. Não imprime o valor encontrado. Arquivos binários, maiores que 1 MiB e entradas especiais são ignorados no exame de conteúdo e contabilizados. A verificação de nomes continua aplicável a esses arquivos. Isso não substitui scanner especializado, auditoria de histórico ou rotação de segredos.

O mesmo verificador e testes passaram em seis testes unitários locais com repositórios descartáveis. Os arquivos publicados no Mario Runner têm os mesmos hashes dos testados; a implementação foi reutilizada nos demais projetos.

## Revisões abertas e critérios antes do merge

| Repositório | Revisão | Validação indispensável |
| --- | --- | --- |
| [Mario Runner](https://github.com/diogo2104/Mario-Runner) | [PR 2](https://github.com/diogo2104/Mario-Runner/pull/2) | Testes JS e navegador real |
| [Vendas Java](https://github.com/diogo2104/sistemas-de-vendas-em-java) | [PR 3](https://github.com/diogo2104/sistemas-de-vendas-em-java/pull/3) | JDK 21 e Swing |
| [Portal Lagoinha](https://github.com/diogo2104/Site-PortalLagoinha) | [PR 2](https://github.com/diogo2104/Site-PortalLagoinha/pull/2) | Navegação, mídia e acesso administrativo desabilitado |
| [De Paula Systems](https://github.com/diogo2104/depaulasystems) | [PR 5](https://github.com/diogo2104/depaulasystems/pull/5) | Build Vite e contato por e-mail |
| [Portfólio](https://github.com/diogo2104/portifolio) | [PR 5](https://github.com/diogo2104/portifolio/pull/5) | Build, links, dispositivos e autorização de imagens |
| [Estruturador](https://github.com/diogo2104/Estruturador-de-dados) | [PR 3](https://github.com/diogo2104/Estruturador-de-dados/pull/3) | Lockfile, build e busca demonstrativa |
| [Embras](https://github.com/diogo2104/projeto-embras) | [PR 9](https://github.com/diogo2104/projeto-embras/pull/9) | Angular, Rails, PostgreSQL e imagens |
| [Creperia](https://github.com/diogo2104/sistem-creperia) | [PR 1](https://github.com/diogo2104/sistem-creperia/pull/1) | Ruby/lockfile, frontend e identificadores; autenticação e persistência pendentes |
| [Vendas React](https://github.com/diogo2104/Sistemas-de-Vendas-React) | [PR 1](https://github.com/diogo2104/Sistemas-de-Vendas-React/pull/1) | PHP, MySQL, transações e estornos com dados fictícios |
| [ChocaFácil](https://github.com/diogo2104/chocafacil-mobile) | [PR 5](https://github.com/diogo2104/chocafacil-mobile/pull/5) | Expo SDK 54, SQLite e avisos em aparelho real |
| [SecureTask](https://github.com/diogo2104/securetask-rust-api) | [PR 5](https://github.com/diogo2104/securetask-rust-api/pull/5) | Cargo, PostgreSQL, JWT, Docker e TLS |

## Dependências

Na consulta inicial de 14/12, havia 39 PRs Dependabot abertos. Eles não equivalem a 39 vulnerabilidades. As regras de agrupamento foram revisadas para 8 projetos com dependências relacionadas, preservando a revisão manual e sem habilitar auto-merge. Ainda é necessário consultar os alertas administrativos, priorizar correções de segurança aplicáveis, revisar lockfiles e testar cada atualização.

## Bloqueio de CI

Exemplos observados hoje: [De Paula Systems](https://github.com/diogo2104/depaulasystems/actions/runs/49262173875), [Portal](https://github.com/diogo2104/Site-PortalLagoinha/actions/runs/49261722746), [SecureTask](https://github.com/diogo2104/securetask-rust-api/actions/runs/49262231689) e [Creperia](https://github.com/diogo2104/sistem-creperia/actions/runs/49262200805). Os quatro jobs concluíram com failure, runner sem identificação e zero etapas registradas. A causa exata não está confirmada; verificar a mensagem na interface GitHub, políticas de Actions e disponibilidade de runners. Não comprar plano nem alterar configurações de cobrança sem diagnóstico.

## Prioridade de integração

1. Resolver execução de CI ou estabelecer ambiente local confiável com evidência reproduzível.
2. Atualizar branches de revisão a partir da principal, preservando ambos os conjuntos de mudanças; revisar conflitos.
3. Executar builds, testes de integração e verificações de segurança em ambientes isolados.
4. Integrar apenas mudanças verificadas, uma revisão por vez, com possibilidade de reversão.
5. Validar demos e metadados do perfil. Configuração de tópicos, descrições e pins depende de acesso administrativo.

Este documento é um registro de revisão, não uma certificação de produção.
