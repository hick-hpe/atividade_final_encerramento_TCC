### 4.1 Verificação de Coerência entre Artefatos

| Pacote da EAP | Atividade no diagrama de rede | Estava no caminho crítico? | Custo no orçamento (R$) | Risco associado | Critério de qualidade associado |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **1. 1.1.2 Elicitação de Requisitos e Análise Comparativa** | `A02` — Entrevistas informais e levantamento de requisitos | **Não** | **R$ 0,00** *(25h)* | **R03** — Sobrecarga de tarefas acadêmicas/estágio reduzindo horas | **Q03** — 100% dos requisitos funcionais (RF01 a RF38) validados |
| **2. 1.4.1 Módulo de Autenticação e Perfil Docente** | `A05` — Autenticação convencional e Google OAuth 2.0 | **Sim** | **R$ 0,00** *(55h)* | **R01** — Mudança nas regras da API do Google e OAuth 2.0 | **Q01** — Aprovação nos 30 testes automatizados de autenticação e senha |
| **3. 1.4.3.2 Algoritmo de Distribuição Automática de Planos** | `A07` — Algoritmo de agendamento de aulas no calendário | **Sim** | **R$ 0,00** *(55h)* | **R04** — Falhas na lógica de distribuição em recessos e feriados | **Q03** — Garantia de integridade e consistência nos agendamentos (RNF04) |
| **4. 1.5.2 Integração Google Classroom e Celery/Redis** | `A09` — Integração assíncrona com API do Google Classroom | **Sim** | **R$ 0,00** *(65h)* | **R01 / R04** — Esgotamento de cotas de requisição (HTTP 429 / Rate Limit) | **Q05** — Retentativa exponencial (*backoff*) e 9 testes com *mocks* aprovados |
| **5. 1.6.4 Execução da Suíte de Testes Automatizados** | `A10` — Execução da suíte completa em Django | **Sim** | **R$ 0,00** *(30h)* | **R05** — Débito técnico e baixa cobertura de testes automatizados | **Q01** — 100% de aprovação na suíte de 51 testes (`Ran 51 tests in 56.533s - OK`) |

