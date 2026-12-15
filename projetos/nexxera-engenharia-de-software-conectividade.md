# Engenharia de Software e conectividade financeira na Nexxera

| Organização | Período | Abordagem | Meu papel |
|---|---|---|---|
| Nexxera, ecossistema de pagamentos, cobranças, supply chain e crédito, time de Engenharia de Software | ago/2026 a dez/2026 | Ágil, com gestão de backlog e fluxo contínuo de sustentação | Product Owner, Analista de Negócios |

[← Voltar ao portfólio](../README.md)

---

## Resumo

Atuei como Product Owner e Analista de Negócios em um conjunto de produtos de conectividade financeira: portais, APIs e processos de troca de arquivos entre empresas e instituições financeiras. Meu trabalho foi entender os problemas, priorizar o backlog, articular negócio, desenvolvimento, infraestrutura e operações, definir critérios de aceite e validar as entregas. Nos cinco projetos principais houve **63% menos conexões abertas no banco de dados**, **detecção de indisponibilidade bancária 12 vezes mais rápida**, **divergência de relatórios financeiros reduzida de 11% para zero** e **uma falha de autorização corrigida antes de chegar à produção, sem nenhum cliente afetado**.

> **Sobre a autoria.** As implementações de código foram feitas pela equipe de desenvolvimento. Coube a mim o diagnóstico com as áreas, a priorização, as regras de negócio, os critérios de aceite, o acompanhamento das soluções e a validação dos resultados. Nomes de clientes, parceiros e instituições financeiras e identificadores internos foram omitidos.

---

## Contexto e objetivo

**Cenário inicial.** Produtos críticos de conectividade, usados diariamente por empresas para enviar e receber arquivos bancários, conviviam com problemas de desempenho, falhas recorrentes, divergências de dados e mudanças de segurança. Correções e evoluções disputavam a mesma capacidade de engenharia.

**Objetivo.** Transformar problemas operacionais e necessidades de negócio em entregas de software com resultados verificáveis, equilibrando correção e evolução conforme o roadmap e a capacidade do time.

## Meu papel e stakeholders

| Stakeholder | Interesse | Como alinhei |
|---|---|---|
| Áreas de negócio solicitantes | Dados corretos e processos sem ajuste manual | Regras de negócio analisadas em conjunto e critérios de aceite acordados antes da entrega |
| Equipe de desenvolvimento | Problema bem definido e prioridade clara | Backlog priorizado no Jira, com causa investigada antes da execução |
| Infraestrutura, banco de dados e operações | Estabilidade dos ambientes | Diagnóstico conjunto e acompanhamento das correções até a normalização |
| Clientes | Continuidade do serviço | Mudanças em fases, preservando o acesso anterior durante a transição |

**Como eu priorizava.** Todos os dias eu decidia entre evolução e correção olhando o roadmap e a capacidade da engenharia. Incidentes e chamados eram priorizados pela matriz Impacto x Urgência, com comunicação transparente aos stakeholders durante as falhas.

---

## Projetos

### Otimização do portal de regras de roteamento

*Desempenho e escalabilidade*

**Contexto.** Uma migração de regras de roteamento aumentou em cerca de 1.500% o volume de variáveis. O servidor do roteador chegou a operar com cerca de sete vezes a sua capacidade, e o banco de dados atingiu 98,6% de ocupação das conexões.

**Problema.** O portal carregava todos os registros de uma vez e disparava requisições paralelas para cada registro ao gravar.

**Minha atuação.** Acompanhei o diagnóstico com as equipes de infraestrutura e banco de dados, ajudei a localizar a origem do problema no comportamento do portal e acompanhei a solução: redesenho do formulário para o modelo mestre-detalhe, paginação, gravação pontual e integração do cadastro de variáveis ao processo automatizado de implantação de clientes.

| Indicador | Resultado |
|---|---|
| Conexões abertas no banco | **63% menos** |
| Sessões travadas em transações ociosas | **68% menos** |
| Requisições por gravação | **mais de 99% menos** |

*Tecnologias usadas pela equipe:* Python, PostgreSQL, Angular, Django e Django REST.

### Estabilidade dos processos de comunicação com bancos

*Estabilidade operacional e confiabilidade*

**Contexto.** Processos de transmissão segura de arquivos entre clientes e instituições financeiras falhavam com frequência. Sessões ficavam presas ocupando memória dos servidores, e havia atrasos de mais de duas horas na importação de transferências.

**Problemas identificados.** Timeout encerrando sessões antes da hora, parâmetros de nova tentativa inadequados para arquivos grandes, lentidão para perceber a indisponibilidade de serviços bancários e mensagens pesadas voltando sem fim para as filas.

**Minha atuação.** Priorizei a análise das falhas recorrentes, acompanhei as investigações de reincidência, a revisão de timeout e de novas tentativas, a melhoria dos alertas e a correção das filas de mensagens, e validei a normalização dos processos.

| Indicador | Antes | Depois |
|---|---|---|
| Tolerância a lentidão legítima | cerca de 15 segundos | **até 300 segundos** (cerca de 20 vezes maior) |
| Tempo para detectar indisponibilidade bancária | cerca de 2 minutos | **10 segundos** (12 vezes mais rápido) |
| Atraso na importação de transferências | mais de 2 horas | **eliminado** |
| Combinações de consumidor e ambiente sem fila de erro | 44% | **zero** |

*Tecnologias usadas pela equipe:* C, SSL/TLS, Python, Oracle, Java, JBoss, SOAP, RabbitMQ e Django.

### Confiabilidade dos relatórios de comissionamento

*Integridade de dados e processos financeiros*

**Contexto.** Um sistema controla as instalações de software de conectividade nos clientes de uma instituição financeira e calcula as comissões das empresas instaladoras.

**Problema.** Os relatórios de comissionamento e de ativos identificavam errado as empresas instaladoras, e a área de negócio corrigia os dados à mão antes de enviá-los. A análise mostrou que cerca de 36% dos vínculos apontavam para solicitações antigas, de 2020 ou antes.

**Minha atuação.** Analisei as regras de negócio de identificação das instaladoras, acompanhei a separação entre instaladora vigente e data da primeira instalação, incluí essa data no relatório de ativos, alinhei os critérios de aceite com a área de negócio e acompanhei as rodadas extras de correção e validação.

| Indicador | Resultado |
|---|---|
| Divergência na identificação de instaladoras | de cerca de 11% para **zero** |
| Registros com divergência de datas corrigidos | cerca de **1,7%** da base |
| Ritmo de entrega | **3 entregas em 18 dias** |

*Tecnologias usadas pela equipe:* Java, JBoss, Oracle e PL/SQL.

### Adequação de autenticação e controle de acesso

*Segurança e gestão de identidade*

**Contexto.** Uma atualização do provedor de identidade, ainda em homologação, causou falhas de autorização em caixas postais novas usadas pela API de arquivos. O Portal do Desenvolvedor também tinha problemas de permissão para administradores recém-promovidos.

**Problema.** A mudança no modelo de autorização do provedor afetava dois sistemas que dividiam a mesma infraestrutura de autenticação.

**Minha atuação.** Acompanhei o diagnóstico conjunto dos dois sistemas e a identificação do impacto da atualização. Acompanhei também a adequação do modelo de permissões, preservando as permissões existentes, e as revisões de código. Validei as correções antes da atualização em produção.

| Indicador | Resultado |
|---|---|
| Sistemas adequados | **2, a partir de um único diagnóstico** |
| Clientes afetados | **zero**, correção feita antes da produção |
| Cobertura de testes no backend do Portal do Desenvolvedor | cerca de **82%** |

*Tecnologias usadas pela equipe:* API REST, Keycloak, autorização UMA, Angular e Django.

### Modernização da autenticação do portal de troca de arquivos

*Segurança, identidade digital e experiência do usuário*

**Contexto.** O portal usado por empresas clientes de instituições financeiras tinha um login compartilhado entre vários usuários da mesma empresa, e um teste de intrusão apontou problemas nesse modelo.

**Desafio.** Modernizar a autenticação sem interromper clientes que usam o portal todos os dias para enviar e receber arquivos bancários.

**Minha atuação.** Acompanhei a estratégia de transição para identidades individuais e organizei a implantação em fases. Acompanhei a integração com pré-cadastro e biometria facial, mantendo o login anterior durante a transição. Também acompanhei a comunicação e a ativação gradual dos clientes, e monitorei os defeitos e ajustes da implantação.

| Indicador | Resultado |
|---|---|
| Modelo de acesso | transição gradual do login compartilhado para **identidade individual** |
| Chamadas externas desnecessárias | **eliminadas** quando a verificação anti-robô estava desligada |
| Defeitos encontrados em testes | **corrigidos em até 10 dias** |

*Tecnologias usadas pela equipe:* Angular, Python, API REST, biometria facial, Keycloak e SSO.

---

## Frentes complementares

Frentes de integração que também acompanhei. Ainda não têm resultados consolidados, por isso estão descritas sem indicadores.

- **Integração com adquirente de cartões**, adequação do fluxo de redirecionamento e autenticação nos ambientes de desenvolvimento, homologação e produção, incluindo questões de certificados digitais e comunicação HTTPS em homologação, até a entrada do novo fluxo em produção.
- **Integração de serviço web de conectividade**, investigação de timeouts envolvendo o provedor de identidade, análise de autenticação WS-Security (Username Token com PasswordDigest) e acompanhamento de testes com SoapUI.

Outros produtos acompanhados no período: portal de implantação de clientes, console administrativo, transmissor de arquivos, portal web de troca de arquivos, API de arquivos e Portal do Desenvolvedor.

---

## Resultados consolidados

Indicadores de acompanhamento de nove produtos e frentes no período:

| Indicador | Resultado |
|---|---|
| Frentes que zeraram a recorrência do problema tratado | **6 de 9**, e mais 1 se manteve estável |
| Mediana de resolução dos chamados encerrados | de **8 dias para 1 dia** |
| Produtos com evolução ou resultados mistos nos indicadores | 8 de 9 |

*A mediana considera apenas os chamados já resolvidos no conjunto analisado.*

Algumas entregas também trouxeram automação de testes, validação de merges e melhorias na gestão de filas de erro.

**Ferramentas**, Jira (backlog, prioridades, entregas e versões), GitLab (merge requests e acompanhamento das entregas), Claude Code (apoio à análise de aplicações e do fluxo de desenvolvimento, com automação por MCP) e Google Workspace.

## Aprendizados

- Um bom diagnóstico vale por várias correções. Um único diagnóstico resolveu dois sistemas.
- Em sustentação, o indicador certo (recorrência, tempo de resolução) mostra valor que a lista de tarefas esconde.
- Mudanças de segurança em produtos críticos pedem transição gradual e preservação do acesso antigo até o novo estar estável.
