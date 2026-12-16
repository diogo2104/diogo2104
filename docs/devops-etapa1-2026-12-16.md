# Etapa 1 — Complemento das pipelines (16/12/2026)

## Configurações adicionadas

| Projeto | Commit de revisão | Execução |
| --- | --- | --- |
| Estruturador de Dados | [02d0eac](https://github.com/diogo2104/Estruturador-de-dados/commit/02d0eacc54058bc0a33dc1310f7580565a33b2df) | [Frontend build CI](https://github.com/diogo2104/Estruturador-de-dados/actions/runs/49771687696) |
| Creperia | [682bbb9](https://github.com/diogo2104/sistem-creperia/commit/682bbb98767f51c5e8682372f615e4e72cce9934) | [Frontend build CI](https://github.com/diogo2104/sistem-creperia/actions/runs/49771701386) |
| Embras | [e8449aa](https://github.com/diogo2104/projeto-embras/commit/e8449aa132aa0d24c9ccc63a6e3e23e2ed7f8812) | [Rails and PostgreSQL CI](https://github.com/diogo2104/projeto-embras/actions/runs/49771744391) |

Estruturador e Creperia: Node 22, build Vite, npm ci; enquanto não existir lockfile versionado, o job resolve um lockfile provisório com aviso explícito. Essa resolução não é reproduzível entre execuções. Versionar lockfiles revisados na etapa de dependências. Embras: Ruby 4.0.2 conforme .ruby-version, Bundler congelado, PostgreSQL 16 descartável, ambiente Rails test, sintaxe, db:prepare e rails test. A divergência entre Ruby 4.0.2 e Docker Ruby 3.3 permanece para revisão. Credenciais do serviço de CI são exclusivamente fictícias e descartáveis.

As três configurações foram reconhecidas pelo GitHub. Não houve validação completa de sintaxe semântica, instalação ou build; as execuções não chegaram às etapas. Os 11 projetos passam a ter configuração de CI técnica nas branches de revisão, além do verificador de credenciais. Isso não equivale a cobertura integral de testes. A integração Rails da Creperia, MySQL no Vendas React e homologação Android seguem pendentes.

## Evidência do bloqueio

Os três novos jobs (153331802508, 153331853566, 153332002199) falharam em três segundos, com runner_name vazio e zero etapas. O job 153329157150 do ChocaFácil, executado nesta manhã, apresentou o mesmo resultado. O teste mínimo anterior, sem checkout e sem dependências, também havia falhado duas vezes. O painel https://www.githubstatus.com/ indicava Actions operacional na consulta de 16/12; isso não exclui problema específico da conta.

Não é possível acessar as anotações administrativas pela conexão disponível. A causa raiz continua indeterminada. Não foram alteradas permissões, configurações de cobrança, branches principais das aplicações ou projetos privados. Os três PRs continuam em rascunho. Nenhum merge ou deploy foi realizado.

## Encerramento

- Diagnóstico e isolamento: realizado.
- Verificador local: 6 testes aprovados na rodada anterior.
- Configuração das três pipelines faltantes: publicada em revisão.
- Causa administrativa, runner, validação remota e aprovação dos commits finais: pendentes.

Abrir a execução mínima https://github.com/diogo2104/Mario-Runner/actions/runs/49687854566 na conta autenticada, conferir Summary / Annotations ou job probe. Se a mensagem indicar bloqueio administrativo, usar https://support.github.com/contact com o identificador do run e dos jobs; não compartilhar segredos. A documentação https://docs.github.com/en/actions/concepts/billing-and-usage confirma gratuidade dos runners padrão em repositórios públicos. Não contratar recursos para tentar solucionar uma causa não confirmada.

Complementa [diagnóstico anterior](diagnostico-actions-2026-12-15.md). Não declarar a etapa concluída antes da recuperação do serviço e validação das execuções finais.
