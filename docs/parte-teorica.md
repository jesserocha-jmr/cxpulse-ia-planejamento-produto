# CXPulse IA — Planejamento de Produto Digital com IA, MVP e Roadmap

**Disciplina:** Fundamentos de Gestão de Projetos — UniFECAF  
**Projeto:** Do Problema ao Produto: Planejamento de um Produto Digital com IA, MVP e Roadmap  
**Segmento Simulado:** E-commerce / Varejo Digital (médio e grande porte)  
**Escopo:** Planejamento estratégico de produto e projeto *(sem desenvolvimento em código)*  
**Autor:** Jesse M. Rocha  
**Data:** Dezembro de 2026  

---

## 1.1 Visão de Produto

### Descrição do Produto
O **CXPulse IA** é um produto digital B2B (SaaS) apoiado em Inteligência Artificial Generativa, concebido em um *startup studio* para atuar como copiloto analítico e operacional de equipes internas de Atendimento e Experiência do Cliente (CX) em empresas de e-commerce de médio e grande porte. A solução consolida interações multicanal desestruturadas (tickets, chats e e-mails), anonimiza dados pessoais antes do envio à IA (*Privacy by Design*), classifica automaticamente temas e criticidade, vincula cada insight a evidências rastreáveis nos atendimentos reais e propõe rascunhos de planos de ação sob validação humana obrigatória (*human-in-the-loop*).

### Público-Alvo
* **Cliente-alvo:** E-commerces e operações de varejo digital de médio e grande porte com alto volume de atendimento multicanal.
* **Usuários internos:** Gestores de CX, Analistas de Qualidade/Operações e Líderes de Logística e Produto.
* **Early Adopters:** E-commerces em crescimento acelerado ou sujeitos a fortes picos sazonais (como Black Friday e datas comemorativas) que enfrentam perda recorrente de SLA e dificuldade de diagnóstico rápido.

### Problema Resolvido
Operações de e-commerce acumulam volumes massivos e fragmentados de tickets, chats e e-mails relatando atrasos logísticos, produtos avariados, falhas no checkout, trocas e estornos. Sem uma camada estruturada de triagem e inteligência:
* O time interno depende de planilhas manuais, leitura por amostragem e tags inconsistentes no helpdesk.
* Temas críticos emergentes demoram dias para serem percebidos e priorizados.
* A lentidão para montar planos de ação gera retrabalho operacional, cancelamentos, *chargebacks* e escalada reputacional em canais públicos como o Reclame Aqui.

### Proposta Única de Valor (PUV)
> **Transforme o caos de tickets, chats e e-mails em prioridades críticas auditáveis e planos de ação rápidos, com privacidade LGPD e controle humano.**

### Fronteira Explícita de Escopo
O CXPulse IA apoia exclusivamente a **tomada de decisão interna** do time do e-commerce. O produto **não envia respostas autônomas ao cliente final (`F09`)**, preservando o controle reputacional, jurídico e operacional da empresa contratante.

*(A síntese estratégica desta seção está espelhada 1:1 no **Artefato 1 — Lean Canvas no Miro**.)*

---

## 1.2 Definição do MVP

Para validar o produto com rapidez e baixo risco junto ao cliente piloto — seguindo a abordagem incremental do **Scrum Guide (2020)** e a gestão rigorosa de escopo do **PMI** —, as funcionalidades candidatas foram avaliadas combinando a **Matriz Valor x Viabilidade** e a técnica **MoSCoW** (*Must Have, Should Have, Could Have, Won't Have*).

A decisão central do recorte foi começar com **ingestão em lote (CSV/JSON)** na V1 (`F01`), evitando o custo e o atraso de integrações nativas via API antes de provar a precisão e a utilidade real dos insights. Em contrapartida, **anonimização LGPD (`F02`)**, **rastreabilidade auditável (`F04`)** e **validação humana obrigatória (`F05`)** foram mantidas como inegociáveis já no MVP, por serem pilares de segurança e confiança.

### Matriz de Escopo, Prioridade e Critérios de Aceitação

| ID | Funcionalidade | Escopo V1 | Prioridade (MoSCoW) | Valor x Viabilidade | Critérios de Aceitação / Justificativa |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **F01** | Ingestão em Lote Multicanal (CSV/JSON) | **No MVP** | Must Have (Alta) | Alto Valor / Alta Viabilidade | Aceitar upload CSV/JSON (UTF-8) até 10.000 interações (`id_interacao`, `canal`, `data`, `texto`); validar arquivo e exibir relatório de linhas inválidas sem travar o lote; unificar tickets, chats e e-mails em esquema único. |
| **F02** | Anonimização Automática de PII (LGPD) | **No MVP** | Must Have (Alta) | Alto Valor / Alta Viabilidade | Mascarar automaticamente CPF, e-mail, telefone, CEP e nomes (`[CPF]`, `[EMAIL]`, `[TEL]`) antes da chamada à IA; garantir via log técnico que nenhum PII bruto seja enviado à API externa; operar com política de não retreinamento do fornecedor de LLM. |
| **F03** | Classificação de Temas e Detecção de Criticidade | **No MVP** | Must Have (Alta) | Alto Valor / Média-Alta Viabilidade | Classificar 100% das interações válidas na taxonomia de e-commerce (Atraso Logístico, Avaria, Checkout/Pagamento, Troca/Devolução, Estorno, Outros); calcular volume, % e criticidade (`Alta`, `Média`, `Baixa`); registrar data e versão do prompt/modelo. |
| **F04** | Painel de Priorização com Rastreabilidade Auditável | **No MVP** | Must Have (Alta) | Alto Valor / Alta Viabilidade | Exibir ranking de temas críticos filtrável por período e canal (`Ticket`, `Chat`, `E-mail`); mostrar ao menos 5 amostras anonimizadas (ou 100% se menor que 5) dos atendimentos originais por insight; sinalizar *"Evidência Insuficiente — Revisão Manual"* em baixo volume/confiança. |
| **F05** | Rascunho de Plano de Ação (*Human-in-the-Loop*) | **No MVP** | Must Have (Alta) | Alto Valor / Média-Alta Viabilidade | Gerar rascunho com resumo, impacto quantitativo, área sugerida e ações recomendadas; iniciar como `Aguardando Revisão Humana` e só passar a `Aprovado` após validação/edição do gestor; permitir cópia ou exportação (Markdown/PDF). |
| **F06** | Feedback de Qualidade e Controle de Acesso | **No MVP** | Must Have (Média-Alta) | Médio-Alto Valor / Alta Viabilidade | Permitir marcar cada insight como `Útil/Correto` ou `Impreciso` com motivo; separar perfis `Administrador` e `Gestor/Analista`; gravar log de auditoria (usuário, data/hora e ação) para uploads e aprovações. |
| **F07** | Integrações Nativas via API (Helpdesks) e Alertas em Tempo Real | Fora do MVP (Fase 2) | Should Have (Pós-MVP) | Alto Valor / Baixa Viabilidade na V1 | Postergado para a Fase 2: exige validar precisão e valor dos insights no piloto antes de investir em conectores Zendesk/Intercom e alertas Slack/Teams. |
| **F08** | Análise Preditiva Integrada ao ERP (Churn / Chargeback) | Fora do MVP (Fase 3) | Could Have (Escala) | Alto Valor / Baixa Viabilidade na V1 | Postergado para a Fase 3: depende de maturidade histórica de dados classificados e integração com dados financeiros/pedidos. |
| **F09** | Respostas Autônomas ao Cliente Final | **Fora de Escopo** | Won't Have | Alto Risco / Desalinhado ao Escopo | Excluído permanentemente: foge do foco de apoio à decisão interna e eleva risco reputacional e jurídico. |

---

## 1.3 Roadmap do Produto

O Roadmap do **CXPulse IA** organiza a evolução em **3 fases progressivas** ao longo de **24 semanas (12 Sprints de 2 semanas)**, partindo da validação rápida com um cliente piloto até a prontidão comercial em arquitetura *multi-tenant*. O avanço entre as fases não é automático por calendário: ele é governado pelos *Stage Gates* definidos na Seção 1.4.

> **Premissas de Execução (Prazo, Equipe e Custos)**
> * **Prazo indicativo:** 6 semanas (3 Sprints) para entrega e validação do MVP auditável; 24 semanas (12 Sprints) até a prontidão de escala *multi-tenant*, condicionado aos *Stage Gates* do Ciclo de Vida.
> * **Equipe enxuta (Startup Studio — 4 a 5 pessoas):** 1 Product Manager / Project Manager, 1 Tech Lead (Arquitetura, IA e Segurança), 1 a 2 Engenheiros de Software (Full-Stack/Integrações) e 1 Analista de Dados/Qualidade de IA. **Do lado do cliente (dedicação parcial):** Gestor de CX (patrocinador), Analistas de Operações/Curadoria e DPO/Jurídico para validação LGPD.
> * **Modelo e controle de custos:** investimento concentrado na equipe enxuta do *startup studio* (custo fixo controlado por Sprints) e em consumo variável de APIs de LLM e nuvem — mantido sob teto rigoroso na V1 pelo processamento em lote (`F01`), pré-filtragem de ruído e monitoramento de custo por mil interações (`R05` e *Gate 2*). *(O orçamento nominal em R$ é dimensionado na fase de contratação comercial após o volume real apurado no Gate 1.)*

### Fase 1 — Fundações e MVP Auditável (Semanas 1–6 | Sprints 1–3)
* **Objetivo:** Entregar uma versão funcional, segura e auditável para validar em ambiente piloto se a IA classifica temas críticos com precisão e acelera planos de ação reais.
* **Entregáveis:**
  1. Ingestão Multicanal em Lote — CSV/JSON (`F01` | Semanas 1–2): unificar tickets, chats e e-mails sem travar em APIs.
  2. Anonimização Automática de PII — LGPD (`F02` | Semanas 1–2): garantir conformidade legal antes de chamar a IA.
  3. Motor de Classificação e Criticidade (`F03` | Semanas 3–4): detectar ofensores e picos de recorrência no e-commerce.
  4. Painel Priorizado + Rastreabilidade (`F04` | Semanas 3–4): combater alucinação com provas nos tickets originais.
  5. Planos de Ação (*Human-in-the-Loop*) + Feedback/Acesso (`F05 / F06` | Semanas 5–6): acelerar decisões com aprovação humana e auditoria.
* **Marco de saída:** Aprovação no **Gate 2 (Validação)**.

### Fase 2 — Operação Contínua e Automação (Semanas 7–14 | Sprints 4–7)
* **Objetivo:** Eliminar o esforço manual de exportação/upload e incorporar o CXPulse IA à rotina diária de monitoramento de CX.
* **Entregáveis:**
  6. Conectores Nativos via API — Helpdesk/Chat/E-mail (`F07` | Semanas 7–10): eliminar upload manual e automatizar ingestão diária.
  7. Alertas de Crise em Tempo Real — Slack/Teams (`F07` | Semanas 11–12): reduzir tempo de reação a picos críticos operacionais.
  8. Calibração de Taxonomia, Prompts e Custos de IA (Evolução `F03/F06` | Semanas 13–14): sustentar precisão da IA e previsibilidade de tokens.
* **Marco de saída:** Aprovação no **Gate 3 (Entrega)**.

### Fase 3 — Inteligência Preditiva e Escala Comercial (Semanas 15–24 | Sprints 8–12)
* **Objetivo:** Conectar sinais de atendimento a indicadores financeiros do negócio e preparar o produto para operar com múltiplos clientes de e-commerce.
* **Entregáveis:**
  9. Análise Preditiva de Churn e Chargeback integrada ao ERP (`F08` | Semanas 15–18): antecipar perdas financeiras a partir dos sinais de CX.
  10. Painel de Impacto dos Planos de Ação (Evolução `F05` | Semanas 19–21): medir redução real de recorrência pós-ação.
  11. Arquitetura *Multi-tenant* e Playbook de Onboarding (Escala Comercial | Semanas 22–24): replicar o produto com segurança para novos e-commerces.
* **Marco de saída:** Governança contínua de portfólio e revisão trimestral.

---

## 1.4 Ciclo de Vida da Aplicação e Critérios de Avanço (Stage Gates)

Integrando os *Phase Gates* do **PMI** ao controle empírico (transparência, inspeção e adaptação) do **Scrum Guide (2020)**, o ciclo de vida do CXPulse IA é estruturado em **4 estágios** com critérios objetivos e mensuráveis para autorizar cada transição:

| Estágio do Ciclo de Vida | Momento no Roadmap | Foco Principal | Critério Objetivo de Avanço (Stage Gate) |
| :--- | :--- | :--- | :--- |
| **1. Descoberta** | Pré-Fase 1 | Entender a operação real do cliente, mapear canais, definir taxonomia e validar requisitos legais. | **Gate 1:** Amostra real anonimizada com ≥ 2.000 interações; taxonomia de e-commerce (≥ 5 macrotemas) aprovada pelo Gestor de CX; checklist LGPD e política de não retreinamento validados com o DPO. |
| **2. Validação** | Fase 1 (MVP) | Construir e pilotar o MVP (`F01`–`F06`) medindo precisão, segurança, ganho de tempo e uso real. | **Gate 2:** Precisão/utilidade dos insights ≥ 80% na curadoria interna; 0% de vazamento de PII; redução ≥ 50% no tempo de montagem de planos de ação; adoção semanal ≥ 70% e custo por mil interações dentro do teto definido. |
| **3. Entrega** | Fase 2 (Operação Contínua) | Consolidar a operação diária automatizada com APIs, alertas e estabilidade em produção. | **Gate 3:** 60 dias consecutivos de operação estável sem incidentes críticos; uso semanal ativo ≥ 75%; evidência documentada de melhoria operacional; governança de IA e plano de resposta a incidentes testados. |
| **4. Evolução** | Fase 3 (Escala e Preditivo) | Expandir valor preditivo, comprovar ROI contínuo e escalar comercialmente para novos clientes. | **Governança Contínua:** Precisão sustentada ≥ 85%; margem positiva com controle de consumo de tokens; tempo de onboarding de novos clientes inferior a 2 semanas; revisão trimestral de portfólio e riscos. |

---

## 1.5 Gerenciamento de Riscos

Seguindo as diretrizes de gerenciamento de riscos do **PMI**, foram mapeados **8 riscos prioritários (`R01`–`R08`)** avaliados em escala qualitativa 3×3 (**Probabilidade:** Baixa, Média, Alta × **Impacto:** Baixo, Médio, Alto), priorizando no topo os **3 riscos críticos** (`R01`, `R02` e `R07`), com plano de mitigação preventivo, contingência e responsável (*Risk Owner*) definido.

| ID | Categoria | Risco | Probabilidade | Impacto | Plano de Mitigação e Controle | Responsável |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **R01** | IA / Técnico | Alucinação de insights ou conclusões sem lastro nos atendimentos reais | **Alta** | **Alto** | Rastreabilidade até amostras reais anonimizadas (`F04`), revisão humana obrigatória (`F05`), fallback *"Evidência Insuficiente"* e meta ≥ 80% de precisão no Gate 2. | Tech Lead (IA) & Product Manager |
| **R02** | Segurança / LGPD | Vazamento de dados pessoais (PII) para APIs de IA ou uso em retreinamento | **Média** | **Alto** | Mascaramento automático de PII antes da IA (`F02`), APIs corporativas sem retreinamento, RBAC/logs (`F06`) e resposta a incidentes (0% PII no Gate 2). | Tech Lead (Segurança) & DPO do Cliente |
| **R07** | Organizacional | Resistência à adoção pelo time interno de CX/Operações | **Alta** | **Alto** | Envolver líderes desde a Descoberta (Gate 1), posicionar como copiloto sob decisão humana (`F05`), capacitar com casos reais e monitorar adoção (≥ 70% Gate 2; ≥ 75% Gate 3). | Product Manager & Gestor de CX |
| **R03** | Dados / Operacional | Baixa qualidade, ruído ou fragmentação nos dados de entrada | **Alta** | **Médio** | Validador de esquema no upload (`F01`), normalização prévia, categoria *"Outros / Revisão Manual"* (`F03`) e calibração com ≥ 2.000 interações (Gate 1). | Analista de Dados & Operações de CX |
| **R05** | Financeiro / IA | Escalada imprevisível do custo variável de tokens de LLM | **Média** | **Alto** | Limitar lotes no MVP (`F01`), filtrar ruído textual, combinar modelos leves/avançados, monitorar custo por mil interações (Gate 2) e aplicar tetos por faixa. | Product Manager & Tech Lead |
| **R04** | IA / Qualidade | *Drift* de qualidade e viés de categorização em novos cenários | **Média** | **Médio** | Feedback contínuo (`F06`), versionamento de prompts/taxonomia (Fase 2), auditoria amostral e recalibração abaixo da meta (80% piloto / 85% escala). | Product Manager & Curadoria de CX |
| **R06** | Estratégico / Técnico | Dependência de fornecedor único de LLM (*vendor lock-in*) | **Média** | **Médio** | Camada de abstração desacoplada para chamadas de LLM, prompts portáveis e modelo secundário de contingência na Fase 2/3. | Tech Lead / Arquiteto de Soluções |
| **R08** | Projeto / Escopo | Inflação de escopo (*scope creep*) no piloto do MVP | **Média** | **Médio** | Fronteira explícita MoSCoW e Roadmap, governança rígida dos *Stage Gates*, manter `F07`/`F08` para fases futuras e `F09` fora de escopo. | Product Manager / Project Manager |

---

## 1.6 Gestão de Produtos e Inteligência Artificial

Produtos baseados em IA Generativa possuem comportamento probabilístico e custos variáveis proporcionais ao uso, exigindo práticas específicas de governança desde a concepção.

### Riscos Específicos de IA e Confiabilidade
* **Combate à alucinação (`R01`):** nenhum insight ou recomendação é exibido como caixa-preta. Todo agrupamento exige lastro em amostras reais anonimizadas (`F04`), acionando o estado *"Evidência Insuficiente — Revisão Manual"* quando o volume ou a confiança forem baixos.
* **Qualidade de dados e *drift* (`R03`, `R04`):** mudanças sazonais, novos produtos ou campanhas alteram o vocabulário dos clientes. O ciclo de feedback (`F06`) alimenta auditorias amostrais contínuas e versionamento de prompts e taxonomia.
* **Economia de tokens e independência tecnológica (`R05`, `R06`):** pré-filtragem de ruído, roteamento entre modelos leves (triagem) e avançados (síntese de planos), monitoramento de custo por mil interações e camada de abstração para evitar *vendor lock-in*.

### Ética, Privacidade e Segurança (LGPD)
* **Privacy by Design (`F02`):** dados pessoais identificáveis (CPF, e-mail, telefone, CEP e nomes) são mascarados automaticamente antes de qualquer chamada externa a provedores de LLM.
* **Proteção contratual e técnica:** uso exclusivo de APIs corporativas com política explícita de não utilização dos dados do cliente para retreinamento de modelos.
* **Governança de acesso (`F06`):** segregação de perfis (*Administrador* vs. *Gestor/Analista*) e trilha completa de auditoria de uploads, revisões e aprovações.

### Impacto Organizacional — Matriz IA vs. Humanos
O posicionamento do CXPulse IA como **copiloto** evita o temor de substituição da equipe e mantém a responsabilidade decisória onde ela deve estar: nas lideranças humanas.

| Atividade no Fluxo de CX | Papel da IA (CXPulse IA) | Papel dos Humanos (Time Interno) |
| :--- | :--- | :--- |
| **Leitura e consolidação multicanal** | Processar milhares de tickets, chats e e-mails em minutos após anonimização. | Exportar/conectar fontes válidas e definir regras de negócio e LGPD. |
| **Classificação e priorização** | Agrupar temas recorrentes, calcular criticidade e apontar picos anômalos com amostras reais. | Auditar evidências, marcar imprecisões (`F06`) e calibrar a taxonomia do e-commerce. |
| **Planos de ação** | Redigir rascunhos estruturados com resumo do problema, impacto e sugestões iniciais. | Revisar, editar, aprovar formalmente (`F05`), priorizar orçamento e executar correções. |
| **Comunicação com cliente final** | **Não atua (`F09` fora de escopo).** | Conduzir integralmente o relacionamento, respostas e tratativas sensíveis com clientes. |

---

## Referências Metodológicas

* **UniFECAF** — Disciplina *Fundamentos de Gestão de Projetos* (material base e diretrizes do projeto prático).
* **PMI — Project Management Institute** — Fundamentos de gerenciamento de projetos, ciclo de vida com *Phase Gates*, gestão de escopo e gestão de riscos ([pmi.org](https://www.pmi.org)).
* **Scrum Guide (2020)** — Ken Schwaber & Jeff Sutherland: empirismo, Meta do Produto (*Product Goal*), Sprints curtos e entrega incremental ([scrumguides.org](https://scrumguides.org)).

---

## Links dos Entregáveis do Projeto

* **Artefato 1 — Lean Canvas (Miro):** https://miro.com/app/board/uXjVE-hpSS4=/?share_link_id=663337497618
* **Artefatos 2, 3 e 4 — Hub de Planejamento (Notion):** https://app.notion.com/p/CXPulse-IA-Hub-de-Planejamento-de-Produto-4466f861d6448075b762d8860e9ef551
* **Repositório Central (GitHub):** https://github.com/jesserocha-jmr/cxpulse-ia-planejamento-produto
* **Vídeo Pitch Executivo (YouTube):** https://youtu.be/RM9aul4ADtc
