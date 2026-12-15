# Caso 01 | SES Leitos 2.0, gestão de leitos de UTI na rede pública estadual

| Organização | Período | Duração | Abordagem | Meu papel |
|---|---|---|---|---|
| Secretaria de Estado da Saúde de Santa Catarina | entre 2020 e 2024 | cerca de 1 ano (do levantamento à entrega) | Ágil (Scrum) | Analista de Negócios e Sistemas, atuando como PO junto aos stakeholders |

[← Voltar ao portfólio](../README.md)

---

## Resumo em 30 segundos

O controle de leitos hospitalares era só um registro manual, sem gestão. Conduzi, com um time de 6 pessoas e em cerca de 1 ano, a entrega de um sistema que deu à regulação médica visibilidade em tempo real dos leitos de UTI. Resultado, **implantação em mais de 20 hospitais**, **redução de 60% no tempo de busca por leitos** e uma rede que atende mais de 8 milhões de habitantes passou a regular a UTI com dados.

---

## 1. Contexto e objetivo

**Cenário inicial.** O sistema existente permitia apenas anotar o nome do leito e o nome do paciente. Não havia visão consolidada da ocupação, e a regulação dependia de contatos manuais entre hospitais.

**Objetivo.** Transformar o registro em uma ferramenta de gestão, com visibilidade em tempo real das internações em UTI e base para a regulação médica decidir transferências entre unidades.

## 2. Meu papel e stakeholders

Na iniciação atuei como Analista de Negócios e Sistemas na função de PO, participando das reuniões com as áreas, levantando requisitos e definindo e priorizando o backlog. Na execução, conduzi também os ritos ágeis do time.

| Stakeholder | Interesse | Como alinhei |
|---|---|---|
| Gerência de regulação de leitos | Visibilidade da ocupação e poder de decisão sobre transferências | Reuniões de definição e validação de cada entrega |
| Hospitais públicos e contratualizados (20+) | Sistema simples, que não aumentasse o trabalho do plantão | Treinamento de usuários e gestores a cada entrega |
| Time de desenvolvimento (6 pessoas) | Requisitos claros e estáveis | Refinamento, critérios de aceite (DoR e DoD) e tasks com causa raiz já investigada |
| Gestão da secretaria | Prazo, custo e resultado visível | Acompanhamento de prazos, velocity e custo hora/homem |

## 3. Planejamento e execução

- **Descoberta**, mapeamento do processo de regulação em BPMN e uso de Design Thinking para entender a rotina de quem registra e de quem regula.
- **Escopo e priorização**, backlog priorizado por valor para a regulação, começando pela visão de ocupação em tempo real e evoluindo para o apoio à decisão de transferência.
- **Cadência**, Scrum com sprints, refinamento, revisão com usuários-chave e retrospectivas.
- **Controle**, prazos, velocity do time e custo em horas por pessoa, com análise de desvios. Em paralelo, eu acompanhava até 4 equipes de cerca de 6 pessoas e decidia a alocação de pessoas entre os projetos.
- **Qualidade**, antes de repassar uma inconsistência ao desenvolvimento, eu investigava a causa com consultas SQL, análise de logs e validação de endpoints via Swagger.

```mermaid
flowchart LR
    A[Mapeamento do processo<br/>BPMN + Design Thinking] --> B[Backlog priorizado<br/>por valor]
    B --> C[Sprints<br/>Scrum]
    C --> D[Revisão com<br/>regulação e hospitais]
    D --> E[Treinamento<br/>e implantação]
    E -->|feedback de uso| B
```

**Riscos tratados**

| Risco | Impacto | Resposta |
|---|---|---|
| Baixa adesão dos usuários nos hospitais | Dados incompletos tornam o sistema inútil para a regulação | Treinamento em toda entrega e validação das telas com quem opera no plantão |
| Resistência do time técnico a mudanças de rumo | Atraso e retrabalho | Requisitos detalhados e causa raiz investigada antes de cada task |
| Inconsistência de dados entre unidades | Decisões de transferência erradas | Análise com SQL e logs, correções priorizadas no backlog |

**Ferramentas**, Scrum, BPMN, SQL, Swagger, Power BI (relatórios para os setores da saúde).

## 4. Desafios e como contornei

**Resistência dupla, do time de desenvolvimento e dos usuários.** Tratei como gestão da mudança e não como problema técnico. Com o time, reduzi a ambiguidade entregando tasks já fundamentadas, o que diminuiu discussões e retrabalho. Com os usuários, levei cada entrega acompanhada de treinamento e colhi o retorno para o backlog, para que percebessem o sistema como algo construído com eles.

## 5. Resultados e métricas

| Indicador | Antes | Depois |
|---|---|---|
| Hospitais usando o sistema | registro manual isolado | **20+ hospitais** públicos e contratualizados |
| Tempo de busca por leitos de UTI | referência | **60% menor** |
| Visão da ocupação de UTI | inexistente | **tempo real** para a regulação |
| População coberta pela rede | | **mais de 8 milhões** de habitantes |

Na avaliação da própria gerência de regulação, o sistema passou a mostrar o que está sendo internado na UTI e permitiu ao médico regulador sugerir a transferência do paciente para hospitais com menor taxa de ocupação e condições de atendimento, otimizando os leitos dos maiores hospitais do estado.

## 6. Aprendizados

- Em sistemas críticos, adoção é parte do escopo. Treinamento entra no plano, não no fim.
- Investigar a causa antes de abrir a task protege o time e acelera a entrega.
- Um indicador de negócio simples (tempo de busca por leito) comunica valor melhor que qualquer lista de funcionalidades.
