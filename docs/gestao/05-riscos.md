# 05 — Registro e Gerenciamento de Riscos — ProfessorHub

## 1. Diretrizes de Gerenciamento de Riscos
O gerenciamento de riscos do **ProfessorHub** foi conduzido com base nos princípios do **Guia PMBOK® (6ª ed.)**, classificando as incertezas em **riscos internos** (sob controle do gerente do projeto) e **riscos externos** (decorrentes de fatores fora do controle direto).

---

## 2. Registro de Riscos do Projeto (Linha de Base v1)

| ID | Risco | Categoria | Probabilidade | Impacto | Resposta Planejada | Estratégia Adotada |
| :---: | :--- | :---: | :---: | :---: | :--- | :--- |
| **R01** | Mudança na API externa do Google Classroom ou regras do OAuth 2.0 | Externo | Média | Alto | **Mitigar:** Criar camada de abstração (*Adapter*) e utilizar dados simulados (*mocks*). | Mapeado no plano de riscos inicial. |
| **R02** | Indisponibilidade do orientador em etapas críticas do projeto | Externo | Média | Médio | **Mitigar:** Agendar reuniões quinzenais fixas com pauta prévia e envio de relatórios. | Mapeado no plano de comunicação. |
| **R03** | Sobrecarga de tarefas acadêmicas/estágio reduzindo horas de desenvolvimento | Interno | Alta | Alto | **Mitigar:** Definir cronograma semanal com blocos fixos de desenvolvimento de software. | Mapeado na gestão de tempo. |
| **R04** | Falha na configuração de filas Celery/Redis e estouro de cotas (HTTP 429) | Interno | Baixa | Médio | **Aceitar / Mitigar:** Implementar *fallback* síncrono temporário e retentativa exponencial. | Mapeado com ajuste na arquitetura. |
| **R05** | Débito técnico e baixa cobertura de testes automatizados | Interno | Média | Alto | **Evitar:** Pipeline CI no GitHub Actions barrando *pull requests* sem testes unitários. | Mapeado no controle de qualidade. |

---

## 3. Análise do Cenário de Risco Materializado

### Materialização do Risco R01 (Integração com Google Classroom):
* **O que aconteceu:** Durante a fase de desenvolvimento do módulo de sincronização pedagógica, ocorreu uma alteração nas exigências de autenticação OAuth 2.0 e limitação móvel de requisições da API do Google Classroom (erro HTTP 429 / *RESOURCE_EXHAUSTED*).
* **Aplicação da Resposta Planejada:** A estratégia de **mitigação** funcionou com êxito. A aplicação da camada de abstração (*Adapter*) isolou o restante do sistema, permitindo dar continuidade aos módulos de disciplinas e tarefas utilizando dados simulados (*mocked data*) enquanto a autenticação assíncrona era ajustada.
* **Impacto no Projeto:** O evento provocou um atraso técnico de **8 dias**. Esse atraso foi totalmente absorvido pela margem de segurança do cronograma e comunicado formalmente ao orientador na reunião quinzenal de acompanhamento.

---

## 4. Avaliação dos Riscos e Transição de Postura
A implementação formal do registro de riscos permitiu migrar de uma condução puramente reativa para uma **gestão preventiva e estruturada**. As ações de mitigação garantiram que, mesmo diante da instabilidade de serviços externos, o projeto atingisse o encerramento com 100% da suíte de 51 testes automatizados homologada e aprovada.