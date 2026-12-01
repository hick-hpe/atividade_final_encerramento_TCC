# 🎓 ProfessorHub — Plataforma Web para Planejamento Pedagógico Docente

> **Trabalho de Conclusão de Curso (TCC)** — Curso Superior de Tecnologia em Análise e Desenvolvimento de Sistemas (TADS)  
> **Instituto Federal do Paraná (IFPR) — Campus Cascavel**  
> **Autor:** Henrique Palermo Emerick  
> **Orientador:** Prof. Herbert Rausch Fernandes  
> **Disciplina de Gestão:** Gerenciamento de Projetos · Prof. Nelson Bellincanta Filho  

---

## 📌 Sobre o Projeto

O **ProfessorHub** é uma aplicação web criada para centralizar e otimizar a organização pessoal e o planejamento pedagógico de docentes [4]. Enquanto sistemas corporativos tradicionais focam majoritariamente na gestão administrativa e burocrática das instituições de ensino, o ProfessorHub coloca as necessidades do professor no centro do desenvolvimento [4].

A plataforma permite cadastrar disciplinas, calendários acadêmicos, tarefas e avaliações, além de contar com um **algoritmo de distribuição automática de planos de aula** ao longo do período letivo e integração assíncrona com o **Google Classroom** [4].

---

## 🚀 Principais Funcionalidades

- 🔑 **Autenticação & Perfil Docente:** Login convencional e via **Google OAuth 2.0**, recuperação assíncrona de senha e gestão de perfil.
- 📅 **Calendário Acadêmico & Períodos Letivos:** Estruturação de calendários escolares, com cadastro de recessos, feriados e datas comemorativas.
- 📚 **Disciplinas & Distribuição Automática:** Cadastro de disciplinas e geração automática do cronograma de aulas de acordo com a carga horária e o calendário.
- 📝 **Planos de Aula & Ementas:** Criação, edição e vinculação de objetivos pedagógicos a datas específicas.
- 📌 **Tarefas & Avaliações:** Acompanhamento de pendências e datas de provas/trabalhos.
- 🔄 **Integração Google Classroom:** Sincronização e publicação de planos de aula via API externa com tratamento de resiliência e retentativa exponencial (*exponential backoff*).

---

## 🛠️ Arquitetura e Tecnologias

- **Linguagem & Framework:** Python 3.12 / Django (Padrão MTV + Camada de *Services*) [4]
- **Banco de Dados:** PostgreSQL [4]
- **Conteinerização:** Docker & Docker Compose
- **Processamento Assíncrono:** Celery & Celery Beat (Filas de tarefas em segundo plano)
- **Broker de Mensageria & Cache:** Redis
- **Integração de APIs:** Google OAuth 2.0 & Google Classroom REST API [4]
- **Qualidade & Testes:** Suíte nativa com **51 testes automatizados** aprovados (`django.test`) [4]

---

## 📁 Estrutura do Repositório

```text
.
├── docs/
│   └── gestao/                          # Dossiê de Gerenciamento e Encerramento do Projeto (PMBOK®)
│       ├── 01-tap.md                    # Termo de Abertura do Projeto (v1.0)
│       ├── 02-eap.md                    # Estrutura Analítica do Projeto (EAP)
│       ├── 03-diagrama-rede.png         # Diagrama de Redes e Sequência de Atividades
│       ├── 04-cronograma.md             # Análise do Caminho Crítico e Marcos
│       ├── 05-riscos.md                 # Registro e Gestão de Riscos
│       ├── 06-qualidade-comunicacao.md  # Planos de Qualidade e Comunicação
│       ├── 07-orcamento-curva-s.md      # Análise EVM (Valor Agregado em Horas) e Curva S
│       ├── 08-log-mudancas.md           # Registro e Solicitação de Mudanças
│       ├── 09-relatorio-status-final.md # Relatório Executivo com Farol por Dimensão
│       ├── 10-termo-encerramento.md     # Termo de Encerramento e Aceite Formal do Orientador
│       └── 11-licoes-aprendidas.md      # Registro de Lições Aprendidas
└── README.md                            # Apresentação do repositório