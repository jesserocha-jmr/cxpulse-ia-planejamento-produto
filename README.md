# CXPulse IA — Planejamento de Produto Digital com IA, MVP e Roadmap

> **Projeto:** Do Problema ao Produto: Planejamento de um Produto Digital com IA, MVP e Roadmap  
> **Disciplina:** Fundamentos de Gestão de Projetos — UniFECAF  
> **Segmento Simulado:** E-commerce / Varejo Digital (médio e grande porte)  
> **Escopo:** Planejamento estratégico de produto e projeto *(sem desenvolvimento em código)*  
> **Autor:** Jesse M. Rocha  
> **Data:** Dezembro de 2026  

---

## 1. Contexto e Problema Resolvido

Este repositório consolida o planejamento estratégico do **CXPulse IA**, um produto digital B2B apoiado em Inteligência Artificial Generativa incubado por um *startup studio* para resolver uma dor operacional recorrente em empresas de e-commerce de médio e grande porte:

* **O problema:** o time interno recebe volumes gigantescos e desestruturados de atendimentos multicanal (**tickets, chats e e-mails**) — envolvendo atrasos logísticos, produtos avariados, falhas no checkout, trocas e estornos — e não consegue priorizar temas críticos nem gerar planos de ação rápidos.
* **A resposta do produto:** consolidar interações, anonimizar dados pessoais antes do processamento por IA (*Privacy by Design*), classificar temas e criticidade, exibir provas rastreáveis dos atendimentos reais e gerar rascunhos de planos de ação sob validação humana obrigatória (*human-in-the-loop*).
* **Fronteira explícita de escopo:** o produto apoia exclusivamente a decisão do time interno e **não envia respostas autônomas ao cliente final (`F09`)**.

---

## 2. Acesso Rápido aos Entregáveis

| Entregável | Ferramenta / Arquivo | Acesso |
| :--- | :--- | :--- |
| **1. Parte Teórica Completa (Seções 1.1 a 1.6)** | Markdown / PDF (GitHub) | [Ver Parte Teórica (.md)](./docs/parte-teorica.md) \| [Baixar PDF](./docs/parte-teorica.pdf) |
| **2.1 Canvas de Visão de Produto (Lean Canvas)** | Miro (link público) | [Abrir Lean Canvas no Miro](https://miro.com/app/board/uXjVE-hpSS4=/?share_link_id=663337497618) |
| **2.2 Hub de Artefatos (MVP, Roadmap Visual e Matriz de Riscos)** | Notion (link público) | [Abrir Hub no Notion](https://app.notion.com/p/CXPulse-IA-Hub-de-Planejamento-de-Produto-4466f861d6448075b762d8860e9ef551) |
| **3. Vídeo Pitch Executivo (até 4 minutos)** | YouTube (não listado/público) | [Assistir ao Vídeo Pitch]([URL_YOUTUBE]) |

---

## 3. Lógica do Planejamento (Fonte Única da Verdade)

O planejamento foi estruturado integrando os fundamentos do **PMI (Project Management Institute)** — gestão de escopo, ciclo de vida com *Phase Gates* e gestão de riscos — aos princípios do **Scrum Guide (2020)** — Meta do Produto (*Product Goal*), entrega incremental em Sprints de 2 semanas e controle empírico por inspeção e adaptação.

Todos os documentos operam sob **rastreabilidade ponta a ponta** (códigos `F01`–`F09`, `Gates 1–3` e `R01`–`R08`):

1. **Da Dor à Visão (Seção 1.1 ↔ Lean Canvas):** ancora o problema, o público interno, a proposta única de valor, os direcionadores de custo de IA e as métricas-chave.
2. **Da Visão ao MVP Enxuto (Seção 1.2 ↔ Documento de MVP):** aplica **Matriz Valor x Viabilidade + MoSCoW** para recortar 6 funcionalidades essenciais (`F01`–`F06`) que validam valor rápido via upload em lote (CSV/JSON), sem abrir mão de LGPD (`F02`), rastreabilidade (`F04`) e validação humana (`F05`).
3. **Do MVP à Evolução Governada (Seções 1.3 e 1.4 ↔ Roadmap Visual):** organiza a evolução em **3 fases (24 semanas / 12 Sprints)** com um squad enxuto (4 a 5 pessoas no *startup studio* + apoio parcial do cliente), condicionando cada avanço aos **4 estágios do Ciclo de Vida** (Descoberta, Validação, Entrega e Evolução) e seus critérios mensuráveis (*Gates 1, 2 e 3*).
4. **Da Incerteza ao Controle (Seções 1.5 e 1.6 ↔ Matriz de Riscos):** mapeia **8 riscos críticos e prioritários (`R01`–`R08`)** em escala qualitativa 3×3, conectando controles técnicos de IA (alucinação, *drift*, ruído, custo de tokens e *vendor lock-in*), privacidade LGPD e divisão explícita de responsabilidades entre IA e humanos.

---

## 4. Como Interpretar os Artefatos Práticos

### 4.1 Lean Canvas — Visão de Produto (Miro)
* **O que observar:** leitura da esquerda para a direita (Problema e Segmentos → Proposta Única de Valor → Solução, Canais e Vantagem Injusta), encerrando na base financeira (Estrutura de Custos com tokens de LLM vs. Fontes de Receita SaaS).
* **Conexão teórica:** espelha integralmente a **Seção 1.1**.

![Lean Canvas do CXPulse IA](./prints/01-lean-canvas.png)

---

### 4.2 Documento de MVP — Funcionalidades, Prioridades e Critérios de Aceitação (Notion)
* **O que observar:**
  * Etiquetas **verdes (`No MVP` / `Must Have`)**: as 6 entregas obrigatórias da V1 (`F01`–`F06`), cada uma com critérios de aceitação verificáveis.
  * Etiquetas **amarelas (`Fora do MVP`)**: itens deliberadamente postergados para a Fase 2 (`F07` — APIs e alertas) e Fase 3 (`F08` — preditivo integrado ao ERP).
  * Etiqueta **vermelha (`Fora de Escopo`)**: exclusão permanente de respostas autônomas ao cliente final (`F09`).
* **Conexão teórica:** espelha integralmente a **Seção 1.2**.

![Documento de MVP do CXPulse IA](./prints/02-documento-mvp.png)

---

### 4.3 Roadmap Visual e Ciclo de Vida (Notion)
* **O que observar:** quadro Kanban (*Board View*) dividido em **3 colunas de evolução** (Fase 1: Semanas 1–6; Fase 2: Semanas 7–14; Fase 3: Semanas 15–24), com cada cartão vinculado ao respectivo ID do MVP, horizonte indicativo e objetivo de valor. Logo abaixo do quadro, o resumo dos **4 estágios do Ciclo de Vida e Stage Gates** indica as métricas obrigatórias para liberar a fase seguinte (como `≥ 80%` de precisão e `0%` de vazamento de PII no *Gate 2*).
* **Conexão teórica:** espelha integralmente as **Seções 1.3 e 1.4**.

![Roadmap Visual do CXPulse IA](./prints/03-roadmap-visual.png)

---

### 4.4 Matriz de Riscos (Notion)
* **O que observar:** tabela ordenada por severidade (destacando no topo os 3 riscos críticos: `R01` Alucinação, `R02` Vazamento de PII/LGPD e `R07` Resistência à Adoção), contendo obrigatoriamente **Risco, Probabilidade, Impacto, Plano de Mitigação e Responsável** (*Risk Owner*).
* **Conexão teórica:** espelha integralmente as **Seções 1.5 e 1.6**.

![Matriz de Riscos do CXPulse IA](./prints/04-matriz-riscos.png)

---

## 5. Estrutura do Repositório

```text
├── README.md                   # Mapa executivo e guia de interpretação dos artefatos
├── docs/
│   ├── parte-teorica.md        # Documento teórico completo (Seções 1.1 a 1.6)
│   └── parte-teorica.pdf       # Versão final formatada para leitura/entrega
└── prints/
    ├── 01-lean-canvas.png      # Captura do Lean Canvas (Miro)
    ├── 02-documento-mvp.png    # Captura do Documento de MVP (Notion)
    ├── 03-roadmap-visual.png   # Captura do Roadmap Visual + Gates (Notion)
    └── 04-matriz-riscos.png    # Captura da Matriz de Riscos (Notion)
```

---

## 6. Referências Metodológicas

* **UniFECAF** — Disciplina *Fundamentos de Gestão de Projetos*.
* **PMI — Project Management Institute** — Conceitos base de gerenciamento de projetos, ciclo de vida e riscos ([pmi.org](https://www.pmi.org)).
* **Scrum Guide (2020)** — Empirismo, Meta do Produto, entrega incremental e ciclos curtos de validação ([scrumguides.org](https://scrumguides.org)).
