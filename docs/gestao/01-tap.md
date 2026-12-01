# Termo de Abertura do Projeto (TAP) - Version 1.0

## 1. Informações do Projeto
* **Nome do Projeto:** ProfessorHub — Plataforma Web para Planejamento Pedagógico Docente
* **Gerente do Projeto:** Henrique Palermo Emerick
* **Patrocinador / Orientador:** Prof. Herbert Rausch Fernandes
* **Instituição:** Instituto Federal do Paraná (IFPR) — Campus Cascavel
* **Curso:** Tecnologia em Análise e Desenvolvimento de Sistemas (TADS)
* **Data de Aprovação Inicial:** 20/03/2026

---

## 2. Propósito e Justificativa do Projeto
O planejamento pedagógico constitui elemento central da prática docente. No entanto, softwares educacionais convencionais costumam priorizar a gestão administrativa institucional, deixando a organização pessoal do professor em segundo plano. Além disso, a escassez de tempo e a burocracia excessiva dificultam a elaboração contínua de planos de aula. 

O **ProfessorHub** surge para solucionar essa lacuna, oferecendo uma plataforma web gratuita voltada à organização pessoal do professor, centralizando o gerenciamento de disciplinas, planos de aula, tarefas, avaliações e calendários acadêmicos em um único ambiente digital.

---

## 3. Objetivos do Projeto
* Desenvolver e implantar uma aplicação web responsiva para planejamento docente utilizando o framework **Django** com padrão arquitetural **MTV** e camada adicional de **Services**.
* Implementar a persistência de dados relacional em **PostgreSQL** e conteinerização completa da aplicação via **Docker**.
* Configurar processamento assíncrono e agendamento de tarefas em segundo plano utilizando **Celery**, **Celery Beat** e **Redis**.
* Integrar a plataforma às APIs do Google para autenticação segura via **OAuth 2.0** e consulta/sincronização com o **Google Classroom**.
* Desenvolver um algoritmo de **distribuição automática de aulas** ao longo do período letivo cadastrado.
* Garantir a qualidade do software por meio de uma suíte de no mínimo **50 testes automatizados** (unitários e de integração) aprovados.

---

## 4. Descrição do Escopo e Principais Entregáveis
### Dentro do Escopo:
1. **Módulo de Autenticação e Conta Docente:** Registro, login convencional e via Google OAuth 2.0, recuperação e redefinição de senha e gestão de perfil (RF01 a RF06).
2. **Módulo de Calendário Acadêmico:** Cadastro de calendários letivos, períodos e datas importantes (recessos/feriados) com sincronização automática do cronograma de aulas (RF24 a RF33).
3. **Módulo de Disciplinas e Planos de Aula:** Cadastro de disciplinas, configuração de carga horária e dias de aula, além da criação e edição de planos de aula vinculados (RF07 a RF17).
4. **Módulo de Tarefas e Avaliações:** Acompanhamento de demandas e datas de provas/trabalhos vinculados às disciplinas e aulas (RF18 a RF23 e RF34 a RF38).
5. **Integração com Google Classroom:** Leitura de turmas cadastradas na conta do docente e publicação de planos de aula.
6. **Suíte de Testes Automatizados:** Implementação dos testes nativos do Django cobrindo autenticação, calendário, disciplinas e integrações.

### Fora do Escopo:
* Geração automática de conteúdo pedagógico por Inteligência Artificial (ex.: Profy).
* Aplicativo móvel nativo (iOS/Android) — a aplicação será exclusivamente web responsiva.
* Módulo de comunicação direta ou chat entre professores e estudantes.

---

## 5. Requisitos de Alto Nível
* **RNF01:** Desenvolvimento obrigatório utilizando o framework Django.
* **RNF02:** Armazenamento de dados em SGBD PostgreSQL.
* **RNF03:** Autenticação obrigatória para áreas restritas do sistema.
* **RNF04:** Garantia de integridade e consistência dos dados de agendamento de aulas.
* **RNF05:** Versionamento do código-fonte via Git e hospedagem no GitHub.
* **RNF11:** Suporte a acessos simultâneos sem degradação significativa de desempenho.

---

## 6. Riscos Iniciais Identificados
* **R01 — Requisitos Incompletos:** Mudanças na especificação dos módulos pedagógicos durante os encontros de orientação.
* **R02 — Complexidade no OAuth 2.0:** Dificuldades na gestão e renovação assíncrona de *Refresh Tokens*.
* **R03 — Esgotamento de Cotas de API (HTTP 429):** Ultrapassagem do limite de requisições por segundo na API do Google Classroom.
* **R04 — Erros na Distribuição Automática:** Falhas de cálculo ao mapear datas letivas e feriados na geração do cronograma.
* **R05 — Atrasos no Cronograma de TCC:** Sobreposição de demandas acadêmicas comprometendo as entregas bimestrais.

---

## 7. Marcos Principais do Cronograma (Baseline v1)
| Marco | Entrega Prevista | Data Alvo |
| :--- | :--- | :---: |
| **M1** | Homologação do TAP e Especificação de Requisitos | 20/04/2026 |
| **M2** | Conclusão da Modelagem (DER, Casos de Uso e Modelo C4) | 25/05/2026 |
| **M3** | MVP da Aplicação (Autenticação, Disciplinas e Calendário) | 15/07/2026 |
| **M4** | Integração com Google Classroom e Arquitetura Celery/Redis | 31/08/2026 |
| **M5** | Finalização da Suíte de 51 Testes Automatizados e Pré-Banca | 20/10/2026 |
| **M6** | Entrega do Dossiê de Gestão, Artigo SBC e Banca Final | 04/12/2026 |

---

## 8. Orçamento Estimado Inicial (Resumo)
* **Recursos Humanos (Mão de Obra):** 320 horas estimadas (desenvolvimento individual acadêmico — sem desembolso financeiro).
* **Infraestrutura e Licenciamento:** R$ 0,00 (Uso exclusivo de tecnologias open-source: Django, PostgreSQL, Docker, Redis e Free Tier das APIs do Google Cloud / GitHub).
* **Custos Operacionais / Terceiros:** R$ 0,00.
* **Reserva de Contingência Financeira:** R$ 0,00.
* **Custo Financeiro Total Previsto (ONT):** R$ 0,00.

> *Nota de Gestão:* Como o projeto não possui orçamento monetário, o controle e monitoramento de custos (EVM / Valor Agregado) são realizados com base na métrica de **Horas**, onde ONT = 320 horas.

---

## 9. Critérios de Sucesso do Projeto
1. Cobertura funcional completa dos requisitos essenciais de planejamento e agendamento.
2. Suíte de testes automatizados executada com **100% de aprovação (status OK)**.
3. Integração com Google OAuth 2.0 e Google Classroom operando sem erros críticos.
4. Homologação final e aceite formal assinado pelo patrocinador/orientador.