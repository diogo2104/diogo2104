# GitHub Master — validação e integração de 15/12/2026

## Escopo

Foram consultados os 11 pull requests de revisão dos projetos públicos. Todos permanecem abertos em rascunho. Não houve merge das propostas nas branches principais, alteração de banco de dados, deploy, alteração de histórico ou acesso a repositórios privados. Os commits de sincronização da etapa anterior foram preservados.

## Alterações desta rodada

| Projeto | Revisão | Alteração |
| --- | --- | --- |
| Portal Lagoinha | [PR #2](https://github.com/diogo2104/Site-PortalLagoinha/pull/2) | [Corrige script duplicado e favicon](https://github.com/diogo2104/Site-PortalLagoinha/commit/45000121367e65382585e12e00ae8410bfbd9993); [verificador HTML, testes e CI](https://github.com/diogo2104/Site-PortalLagoinha/commit/6d75d82b348b7b9de754aca9e218fec63badd7dd) |
| Vendas React | [PR #1](https://github.com/diogo2104/Sistemas-de-Vendas-React/pull/1) | [Validação independente da configuração MySQL](https://github.com/diogo2104/Sistemas-de-Vendas-React/commit/a59fc10eb25778ceab5aa8e4279427f454d0b5fe); [jobs de frontend e backend separados](https://github.com/diogo2104/Sistemas-de-Vendas-React/commit/23245f1ed2de4457c0cd84edfba5239c0aa12fae) |

## Evidência efetivamente executada em 15/12

- Vendas Java: OpenJDK 21.0.12.1, compilação com `javac -Xlint:all -encoding UTF-8`, 26 verificações headless e 32 com Xvfb. Hashes dos dois arquivos locais coincidem com os publicados.
- Portal: 3 testes do novo verificador Python aprovados em diretórios temporários; hashes coincidentes. Auditoria estática separada das 10 páginas HTML publicadas, por referências href/src entre aspas, encontrou 58 referências locais, sem recursos ausentes nem scripts duplicados após as correções. Não verifica URLs externas, estilos CSS, comportamento em navegador ou todos os recursos dinâmicos.
- Vendas React: PHP 8.4.24 CLI. 15 cenários HTTP reais em servidor loopback, 13 verificações da função de configuração sem PDO e 5 cenários de resposta genérica de configuração inválida. Hashes do helper HTTP, teste HTTP, função de configuração, teste da função e wrapper de conexão conferidos. Sem PDO MySQL ou conexão a banco. O teste de configuração pura evita confundir falhas do driver com rejeição de configuração inválida.
- Total: 68 verificações distintas aprovadas, sem contabilizar novamente os 26 testes Swing contidos nas 32 verificações gráficas. As 58 referências HTML foram verificadas separadamente.

## Estado das revisões

| Projeto | PR | Próximo critério de liberação |
| --- | --- | --- |
| Vendas Java | [#3](https://github.com/diogo2104/sistemas-de-vendas-em-java/pull/3) | CI e revisão final |
| Mario Runner | [#2](https://github.com/diogo2104/Mario-Runner/pull/2) | CI e navegador/dispositivo real |
| Portal Lagoinha | [#2](https://github.com/diogo2104/Site-PortalLagoinha/pull/2) | CI e navegação/mídia em navegador |
| Vendas React | [#1](https://github.com/diogo2104/Sistemas-de-Vendas-React/pull/1) | Build, MySQL/InnoDB e autenticação |
| Creperia | [#1](https://github.com/diogo2104/sistem-creperia/pull/1) | Build, Ruby, persistência e autorização |
| ChocaFácil | [#5](https://github.com/diogo2104/chocafacil-mobile/pull/5) | TypeScript, SQLite integrado e Android |
| SecureTask | [#5](https://github.com/diogo2104/securetask-rust-api/pull/5) | Cargo, PostgreSQL, JWT e TLS |
| Embras | [#9](https://github.com/diogo2104/projeto-embras/pull/9) | Rails/PostgreSQL, Angular e autorização |
| Estruturador | [#3](https://github.com/diogo2104/Estruturador-de-dados/pull/3) | Lockfile e build |
| De Paula Systems | [#5](https://github.com/diogo2104/depaulasystems/pull/5) | Build, contatos e acessibilidade |
| Portfólio | [#5](https://github.com/diogo2104/portifolio/pull/5) | Build, links e revisão visual |

A consulta de PRs abertos retornou 41 branches Dependabot. A contagem não representa vulnerabilidades confirmadas. A análise administrativa dos alertas e a instalação das atualizações permanecem pendentes.

## CI: diagnóstico e próxima ação

O workflow JavaScript CI do Mario Runner está ativo. A consulta dos logs de três jobs antigos retornou HTTP 404 BlobNotFound. Nas execuções [Portal](https://github.com/diogo2104/Site-PortalLagoinha/actions/runs/49516669443) e [Vendas React](https://github.com/diogo2104/Sistemas-de-Vendas-React/actions/runs/49517116485), sobre os commits desta rodada, os jobs falharam com zero etapas e nenhum runner identificado. O segundo workflow já possui dois jobs independentes, ambos sem execução.

Não há evidência suficiente para atribuir a falha a cobrança, configuração YAML ou indisponibilidade do serviço. Consultar o resumo de execução e suas anotações na interface GitHub; verificar configurações Actions e estado administrativo da conta. Não desabilitar proteções ou comprar recursos antes do diagnóstico. Runners padrão em repositórios públicos são gratuitos segundo a documentação oficial: https://docs.github.com/en/actions/concepts/billing-and-usage.

A clonagem local por HTTPS falhou por resolução de DNS; não foi possível instalar dependências externas nem executar builds completas. Os testes executados utilizaram arquivos conferidos por hash e ambientes isolados. Nenhuma homologação comercial é declarada.

## Encaminhamento

Manter as revisões em rascunho até os critérios correspondentes serem atendidos. A auditoria de entrega deve distinguir apresentação para recrutadores, qualidade comprovada por testes e prontidão comercial. Não criar commits vazios nem integrar propostas não validadas para alcançar uma meta quantitativa.
