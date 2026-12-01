# Estrutura Analítica do Projeto (EAP) — ProfessorHub

```
1. ProfessorHub — Plataforma Web para Planejamento Pedagógico
   ├── 1.1. Gerenciamento e Governança do Projeto
   │    ├── 1.1.1. Elaboração e Validação do Termo de Abertura (TAP)
   │    ├── 1.1.2. Elicitação de Requisitos e Análise Comparativa (Chalk, Teachy, Profy)
   │    ├── 1.1.3. Elaboração do Plano de Riscos, Qualidade e Comunicação
   │    └── 1.1.4. Definição do Orçamento, Cronograma e Linha de Base (Baseline v1)
   │
   ├── 1.2. Especificação e Modelagem Arquitetural
   │    ├── 1.2.1. Especificação dos Casos de Uso UML (UC01 a UC27)
   │    ├── 1.2.2. Modelagem de Dados Relacional (DER / Diagrama Entidade-Relacionamento)
   │    ├── 1.2.3. Modelagem de Arquitetura C4 Model (Nível 1 - Contexto e Nível 2 - Contêineres)
   │    └── 1.2.4. Mapeamento de Sequência de Mensagens (Fluxo Google OAuth 2.0)
   │
   ├── 1.3. Ambiente de Infraestrutura e Arquitetura Base
   │    ├── 1.3.1. Setup da Aplicação Django (Padrão MTV + Camada de Services)
   │    ├── 1.3.2. Configuração do SGBD PostgreSQL e Migrações
   │    ├── 1.3.3. Conteinerização do Ambiente com Docker e Docker Compose
   │    └── 1.3.4. Estruturação da Mensageria Assíncrona (Celery, Celery Beat e Redis)
   │
   ├── 1.4. Desenvolvimento dos Módulos Funcionais
   │    ├── 1.4.1. Módulo de Autenticação e Perfil Docente
   │    │    ├── 1.4.1.1. Cadastro de Usuário e Login Convencional
   │    │    ├── 1.4.1.2. Envio Assíncrono de E-mail de Ativação e Recuperação de Senha
   │    │    └── 1.4.1.3. Gestão de Perfil Docente e Exclusão de Conta
   │    ├── 1.4.2. Módulo de Calendário Acadêmico e Períodos Letivos
   │    │    ├── 1.4.2.1. Cadastro de Calendários e Intervalos de Datas Letivas
   │    │    └── 1.4.2.2. Gestão de Feriados e Datas Importantes
   │    ├── 1.4.3. Módulo de Disciplinas e Distribuição Automática
   │    │    ├── 1.4.3.1. Configuração de Disciplinas, Carga Horária e Dias de Aula
   │    │    └── 1.4.3.2. Algoritmo de Agendamento e Distribuição Automática de Planos
   │    ├── 1.4.4. Módulo de Planos de Aula, Ementas e Objetivos
   │    │    ├── 1.4.4.1. Interface de Edição de Planos de Aula (Título, Data, Conteúdo)
   │    │    └── 1.4.4.2. Vinculação de Objetivos Pedagógicos e Ementas
   │    └── 1.4.5. Módulo de Gestão de Tarefas e Avaliações
   │         ├── 1.4.5.1. Cadastro e Acompanhamento de Tarefas Docentes
   │         └── 1.4.5.2. Agendamento e Vinculação de Avaliações Acadêmicas
   │
   ├── 1.5. Integrações com APIs Externas
   │    ├── 1.5.1. Integração com API de Autenticação Google (OAuth 2.0)
   │    ├── 1.5.2. Integração com API do Google Classroom (Importação de Turmas)
   │    └── 1.5.3. Publicação Assíncrona de Planos de Aula no Google Classroom
   │
   ├── 1.6. Qualidade, Testes Automatizados e Homologação
   │    ├── 1.6.1. Suíte de Testes de Autenticação (16 testes) e Recuperação (14 testes)
   │    ├── 1.6.2. Suíte de Testes de Calendários (10 testes) e Disciplinas (2 testes)
   │    ├── 1.6.3. Suíte de Testes de Integração com APIs do Google (9 testes com Mocks)
   │    └── 1.6.4. Execução da Suíte Completa de 51 Testes Automatizados (Status OK)
   │
   └── 1.7. Documentação Acadêmica e Encerramento do Projeto
        ├── 1.7.1. Redação do Artigo Científico no Modelo SBC (4 a 6 páginas)
        ├── 1.7.2. Consolidação da Pasta docs/gestao/ no Repositório Git
        ├── 1.7.3. Emissão do Termo de Encerramento e Aceite do Orientador
        ├── 1.7.4. Registro de Lições Aprendidas
        └── 1.7.5. Apresentação Individual de Encerramento da Gestão
```