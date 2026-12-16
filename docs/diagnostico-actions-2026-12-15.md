# Etapa 1 — Diagnóstico GitHub Actions e DevOps (15/12/2026, horário de Brasília)

## Resultado

Diagnóstico executado; recuperação do serviço ainda bloqueada. Em 13 jobs selecionados nos 11 repositórios públicos de aplicação, o GitHub retornou failure, nenhum runner identificado e nenhuma etapa registrada. Não há evidência de que o código dos projetos tenha sido compilado nesses jobs.

| Projeto | Execução consultada | Jobs sem etapas |
| --- | --- | ---: |
| Mario-Runner | [49687854566](https://github.com/diogo2104/Mario-Runner/actions/runs/49687854566) | 1 |
| Site-PortalLagoinha | [49516669443](https://github.com/diogo2104/Site-PortalLagoinha/actions/runs/49516669443) | 1 |
| depaulasystems | [49407292446](https://github.com/diogo2104/depaulasystems/actions/runs/49407292446) | 1 |
| sistemas-de-vendas-em-java | [49407381151](https://github.com/diogo2104/sistemas-de-vendas-em-java/actions/runs/49407381151) | 1 |
| Estruturador-de-dados | [49407390802](https://github.com/diogo2104/Estruturador-de-dados/actions/runs/49407390802) | 1 |
| projeto-embras | [49407400070](https://github.com/diogo2104/projeto-embras/actions/runs/49407400070) | 1 |
| Sistemas-de-Vendas-React | [49517116485](https://github.com/diogo2104/Sistemas-de-Vendas-React/actions/runs/49517116485) | 2 |
| sistem-creperia | [49407469246](https://github.com/diogo2104/sistem-creperia/actions/runs/49407469246) | 2 |
| portifolio | [49407479067](https://github.com/diogo2104/portifolio/actions/runs/49407479067) | 1 |
| chocafacil-mobile | [49407546308](https://github.com/diogo2104/chocafacil-mobile/actions/runs/49407546308) | 1 |
| securetask-rust-api | [49407660419](https://github.com/diogo2104/securetask-rust-api/actions/runs/49407660419) | 1 |

## Controle mínimo

O workflow Runner diagnostic já existente na branch github-master/runner-diagnostic-20261215 do Mario Runner (commit c7ed0045cbfe7d8317f0ba79080dada4c1202b18) contém apenas um job ubuntu-latest, permissões vazias e um comando printf, sem checkout, dependências, segredos ou código da aplicação.

Execução 49687854566: tentativa original, job 153053676856, falhou em três segundos, sem runner ou etapas. Foi solicitada nesta rodada uma nova execução dos jobs falhos; a API confirmou sucesso da solicitação, mas o novo job 153057702679 também falhou em três segundos, sem runner ou etapas. A consulta ao log da primeira tentativa retornou 404 BlobNotFound. Os endpoints de permissões administrativas e anotações de check-runs não estão acessíveis pela conexão atual. Não é possível identificar a mensagem administrativa exata apenas pelos dados obtidos.

Esse controle demonstra que o problema observado não depende da instalação de pacotes, checkout ou compilação dos projetos. A causa raiz (política, conta, cobrança, infraestrutura ou outro impedimento) continua não confirmada.

## Revisão das configurações

Nas branches de revisão, os 11 projetos possuem workflow de proteção de credenciais e 10 possuem workflow adicional de compilação, sintaxe ou testes. Foram inspecionadas as 10 configurações técnicas e as duas variantes do workflow de segurança: utilizam ubuntu-latest, permissões de leitura de conteúdo e timeouts explícitos. A inspeção textual não equivale a validação integral de YAML nem execução remota.

Estruturador de Dados ainda requer lockfile npm e pipeline de build. Creperia requer build do frontend e integração Rails; Embras requer CI do backend Rails/PostgreSQL. Não inserir workflows deliberadamente quebrados nem alterar permissões, runners ou versões de actions para tentar contornar a falha sem diagnóstico.

## Validação local efetivamente executada

Em Python 3, foram executados os seis testes de scripts/secret_guard.py em repositórios temporários com dados sintéticos:
```sh
python3 -m unittest discover -s tests -p test_secret_guard.py -v
```

Resultado: 6/6 aprovados. Os hashes Git dos arquivos executados coincidem com os das 11 branches de revisão:
- scripts/secret_guard.py: b67d8e9c89e8744481e7ffd72278fc242600009f
- tests/test_secret_guard.py: 73d5973ceccf1c717e5cedbe952c313abe2c1d34

O teste não equivale a uma varredura de conteúdo de todos os repositórios ou de histórico. Nenhuma build completa adicional foi executada nesta rodada.

## Próxima ação administrativa

1. Autenticado na conta diogo2104, abrir https://github.com/diogo2104/Mario-Runner/actions/runs/49687854566 e conferir a mensagem exata em Summary/Annotations ou no job probe. Registrar captura sem dados financeiros ou credenciais.
2. Se necessário, conferir Settings > Actions > General em https://github.com/diogo2104/Mario-Runner/settings/actions. Não ampliar permissões do token nem desativar proteções indiscriminadamente.
3. Se a interface indicar bloqueio da conta pelo GitHub, consultar o suporte em https://support.github.com/contact. Se indicar cobrança, verificar a mensagem e a configuração da conta antes de qualquer contratação. Runners padrão em repositórios públicos são gratuitos conforme a documentação oficial.
4. Após a resolução, reexecutar primeiro o teste mínimo. Somente quando ele passar, reexecutar os workflows reais, corrigir erros de build/teste efetivamente observados e validar as branches finais.

Referências oficiais:
- https://docs.github.com/en/actions/how-tos/troubleshoot-workflows
- https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-github-actions-settings-for-a-repository
- https://docs.github.com/en/actions/concepts/billing-and-usage

## Critérios de encerramento

- [x] Diagnóstico da fase em que ocorre a falha e reprodução com controle mínimo.
- [x] Testes locais do verificador de segurança.
- [ ] Identificação da causa raiz e recuperação dos runners.
- [ ] Execução remota aprovada dos workflows de segurança.
- [ ] Cobertura de CI restante e validação das builds/testes.
- [ ] Execução aprovada sobre os commits finais.

Nenhuma alteração funcional, merge, deploy, alteração de configuração administrativa ou contratação foi realizada nesta rodada. O diagnóstico não deve ser apresentado como CI recuperada.
