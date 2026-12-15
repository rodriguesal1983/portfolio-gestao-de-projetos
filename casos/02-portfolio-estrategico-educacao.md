# Caso 02 | Governança de portfólio estratégico na educação estadual

| Organização | Período | Abordagem | Meu papel |
|---|---|---|---|
| Secretaria de Estado do Planejamento de Santa Catarina (EPROJ/SEPLAN), alocado na Secretaria de Estado da Educação de Santa Catarina | out/2025 a ago/2026 | Tradicional/híbrida, com metodologia de projetos públicos baseada no PMBOK | Especialista em Gestão de Projetos (PMO) |

[← Voltar ao portfólio](../README.md)

---

## Resumo em 30 segundos

Atuei no PMO responsável pelo portfólio estratégico da educação estadual, com **mais de 50 projetos** em andamento ao mesmo tempo. Estruturei projetos com artefatos padronizados, monitorei prazos, riscos e indicadores e levei à alta gestão uma visão confiável do andamento. Também usei **Python e pandas** para cruzar bases de dados e apoiar decisões que antes dependiam de conferência manual.

---

## 1. Contexto e objetivo

**Cenário inicial.** Muitos projetos simultâneos, de áreas diferentes, com níveis desiguais de maturidade. Parte deles não tinha escopo, cronograma ou riscos formalizados, o que dificultava saber o que estava atrasado e por quê.

**Objetivo.** Dar previsibilidade ao portfólio, padronizar a forma de planejar e acompanhar os projetos e oferecer informação confiável para decisão da alta gestão.

## 2. Meu papel e stakeholders

Atuei como especialista de PMO, sem autoridade hierárquica sobre as equipes. Minha influência vinha do método, dos dados e da proximidade com os gerentes de cada iniciativa.

| Stakeholder | Interesse | Como alinhei |
|---|---|---|
| Alta gestão da secretaria | Saber o que avança, o que trava e onde decidir | Reportes periódicos com status, riscos e indicadores |
| Gerentes e equipes dos projetos | Menos burocracia, mais apoio prático | Artefatos enxutos (PM Canvas) e apoio direto na estruturação |
| Secretaria de Estado do Planejamento de Santa Catarina | Aderência à metodologia estadual | Registro e atualização no sistema estadual de gestão de projetos |
| Outras secretarias e parceiros | Integração em programas intersetoriais | Reuniões de alinhamento e acompanhamento conjunto |

## 3. Planejamento e execução

- **Estruturação**, PM Canvas, EAP, cronograma e matriz de riscos para cada iniciativa, conforme a metodologia estadual.
- **Processos**, mapeamento em BPMN para padronizar a execução e expor gargalos.
- **Monitoramento**, acompanhamento de prazos, percentual de execução, riscos e indicadores, com atualização no sistema estadual.
- **Dados para decisão**, cruzamento de bases com Python, pandas e openpyxl. Exemplo, comparação entre a cobertura de um programa de segurança escolar e os contratos de vigilância existentes, para identificar sobreposições e lacunas por escola. Também consolidei planilhas de investimentos por município.
- **Documentação técnica**, diagramas em Mermaid, gerados com apoio de IA, para requisitos de software.

```mermaid
flowchart TD
    A[Demanda ou projeto novo] --> B[Estruturação<br/>PM Canvas, EAP, cronograma, riscos]
    B --> C[Registro no sistema<br/>estadual de projetos]
    C --> D[Monitoramento<br/>prazos, execução, riscos, indicadores]
    D --> E{Desvio?}
    E -->|sim| F[Plano de ação<br/>com o gerente do projeto]
    F --> D
    E -->|não| G[Reporte à alta gestão]
```

**Ferramentas**, sistema estadual de gestão de projetos, Excel, Google Workspace, Python (pandas, openpyxl), BPMN, Mermaid.

## 4. Desafios e como contornei

**Influência sem autoridade.** As equipes não respondiam ao PMO. A estratégia foi mostrar utilidade antes de cobrar, ajudando a montar o planejamento junto com o gerente do projeto e transformando o artefato em ferramenta dele, não do PMO.

**Volume.** Com mais de 50 projetos, acompanhar tudo no mesmo nível era inviável. Concentrei o esforço nos projetos de maior visibilidade e risco e usei automação com Python para reduzir o trabalho manual de consolidação.

## 5. Resultados e métricas

| Indicador | Resultado |
|---|---|
| Projetos estratégicos acompanhados | **50+** |
| Artefatos padronizados no portfólio | PM Canvas, EAP, matriz de riscos e cronograma |
| Análises de dados automatizadas | cruzamento de bases de segurança escolar e consolidação de investimentos municipais |

**Projetos do portfólio detalhados neste repositório**

| Projeto | Destaque | Caso |
|---|---|---|
| Escola de Formação Continuada | projeto institucionalizado e em execução | [Caso 03](03-escola-de-formacao-continuada.md) |
| Programa Estadual de Combate à Violência contra a Mulher | 830 de 1.038 escolas alcançadas em uma das ações | [Caso 04](04-programa-combate-violencia-contra-mulher.md) |
| Escolas Cívico-Militares | 33 escolas, acima da meta de 21 | [Caso 05](05-escolas-civico-militares.md) |
| Universidade Gratuita | 184.414 beneficiados | [Caso 06](06-universidade-gratuita.md) |
| FUMDESC e UNIEDU | 55.209 beneficiados no FUMDESC | [Caso 07](07-fumdesc-e-uniedu.md) |

## 6. Aprendizados

- PMO que só cobra relatório perde a equipe. PMO que ajuda a planejar ganha dados melhores.
- Priorizar o acompanhamento por risco e visibilidade é o que torna um portfólio grande gerenciável.
- Um script de cruzamento de dados pode valer mais que semanas de conferência manual.
