# 08 — Log e Controle de Mudanças — ProfessorHub

## 1. Diretrizes de Controle de Mudanças
Durante a execução do **ProfessorHub**, as alterações foram tratadas por meio de um processo formal de análise de impacto para evitar o crescimento desordenado do escopo (*scope creep*) e o acréscimo de recursos não solicitados (*gold plating*).

---

## 2. Registro Geral de Mudanças (Log de Mudanças)

| ID | Descrição da Mudança | Classificação | Solicitante | Registrada em | Impacto (Escopo / Prazo / Custo) | Decisão | Data Decisão |
| :---: | :--- | :---: | :---: | :---: | :--- | :---: | :---: |
| **MUD-01** | Adoção de arquitetura assíncrona (Celery/Redis) e lógica de retentativa exponencial (*exponential backoff*) para a API do Google Classroom e envio de e-mails. | **Mudança Formal** | Gerente de Projeto | 15/08/2026 | **Escopo:** Inclusão de contêineres Redis/Celery.<br>**Prazo:** +8 dias na tarefa A09.<br>**Custo:** +20 horas de esforço. | **Aprovada** | 18/08/2026 |
| **MUD-02** | Implementação do Algoritmo de Distribuição Automática de Planos de Aula vinculados ao Calendário Acadêmico e Feriados. | **Mudança Formal** | Orientador | 10/06/2026 | **Escopo:** Refinamento do algoritmo agendador.<br>**Prazo:** 0 dias no prazo final.<br>**Custo:** +10 horas de esforço. | **Aprovada** | 12/06/2026 |
| **MUD-03** | Inclusão de protótipo experimental de geração automática de conteúdo pedagógico por IA (estilo Profy). | ***Scope Creep*** *(Reconhecida retroativamente)* | Gerente de Projeto | 20/11/2026 | **Escopo:** Tentativa de adicionar IA.<br>**Prazo:** Risco de atrasar pré-banca.<br>**Custo:** +10 horas descartadas. | **Retirada** | 22/11/2026 |

---

## 3. Solicitação de Mudança Detalhada (MUD-01)

### 3.1. Dados da Solicitação
* **Código da Solicitação:** SOL-2026-001 (Referente à MUD-01)
* **Título:** Arquitetura Assíncrona e Tratamento de Cotas da API do Google Classroom
* **Solicitante:** Henrique Palermo Emerick (Gerente de Projeto)
* **Data da Solicitação:** 15/08/2026

### 3.2. Descrição e Justificativa
Durante os testes de integração com a API do Google Classroom, identificou-se que requisições síncronas sequenciais causavam estouro da cota móvel de requisições por minuto (erro HTTP 429 / *RESOURCE_EXHAUSTED*). Para resolver o problema e evitar travamentos na interface do usuário, solicita-se a alteração arquitetural para incluir uma camada de mensageria assíncrona utilizando **Celery** e **Redis**, além de padronizar a execução de requisições externas com retentativas exponenciais (*exponential backoff*) e suporte a dados simulados (*mocks*).

### 3.3. Análise de Impacto
* **Escopo:** Alteração no Diagrama de Contêineres C4 (Nível 2), incluindo os contêineres Celery Worker, Celery Beat e Redis Broker.
* **Prazo:** Aumento de 8 dias na duração da atividade `A09 (Integração Google & Celery)`. Sem impacto na data de entrega final (04/12/2026), pois a margem de segurança do cronograma absorverá a variação.
* **Custo / Esforço:** Aumento de **20 horas/homem** no desenvolvimento do pacote de integração (de 45h para 65h), absorvido pela Reserva de Contingência. Custo financeiro monetário: R$ 0,00 (uso de contêineres *open-source* Docker).
* **Riscos:** Redução do risco R01 (instabilidade de APIs externas) e R04 (falhas em tarefas de segundo plano).

### 3.4. Alternativas Consideradas
1. *Manter chamadas síncronas diretas:* Rejeitada, pois causaria falhas contínuas de HTTP 429 durante a utilização por professores.
2. *Contratar plano pago com cotas expandidas na Google Cloud:* Rejeitada, pois violaria a restrição de custo monetário R$ 0,00 do TCC.
3. *Adotar Celery + Redis com exponential backoff e Mocks:* **Selecionada**, por garantir estabilidade técnica e resiliência sem custos financeiros.
