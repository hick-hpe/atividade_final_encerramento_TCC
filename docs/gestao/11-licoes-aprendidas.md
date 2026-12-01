# 11 — Registro de Lições Aprendidas — ProfessorHub

## 1. Importância do Registro de Lições Aprendidas
Conforme orienta o **Guia PMBOK® (6ª ed.)**, o registro de lições aprendidas visa capitalizar o conhecimento gerado ao longo do projeto, identificando falhas de estimativa, sucessos de arquitetura e oportunidades de melhoria para que sejam aplicados em futuros projetos de desenvolvimento de software.

---

## 2. Quadro Geral de Lições Aprendidas (Quadro 6)

| # | Área | O que aconteceu | Impacto no projeto | O que fazer no próximo projeto |
| :-: | :--- | :--- | :--- | :--- |
| **1** | **Engenharia / Riscos** | Subestimei em 44% a complexidade da integração com a API do Google Classroom e o tratamento de limites de requisição (HTTP 429), exigindo a adição inesperada de Celery e Redis. | Aumento de 20 horas de esforço no pacote A09 e atraso parcial de 8 dias no cronograma da tarefa. | **Realizar uma Prova de Conceito (PoC) técnica de 1 semana antes de estimar prazos** para integrações com APIs de terceiros e arquiteturas de mensageria assíncrona. |
| **2** | **Estimativa de Custos/Tempo** | A estimativa PERT inicial considerou apenas horas ideais de codificação, desconsiderando o tempo gasto com escrita de *mocks* de teste, depuração e documentação. | O Índice de Desempenho de Custos (IDC) caiu para 0,93, consumindo 25 horas da reserva de contingência. | **Adicionar uma margem de ajuste de 20% a 25% sobre as estimativas PERT** para cobrir especificamente a escrita de testes automatizados e refatorações. |
| **3** | **Gerenciamento de Escopo** | Surgiram ideias de implementar geração automática de conteúdo via IA (*scope creep*), que desviaram o foco do desenvolvimento por alguns dias. | Perda de aproximadamente 10 horas em protótipos que precisaram ser descartados antes da pré-banca. | **Formalizar um comitê de controle de mudanças (*Change Control Board*) desde o primeiro mês**, congelando o MVP e registrando novas ideias exclusivamente para a lista de trabalhos futuros. |
| **4** | **Gerenciamento de Qualidade** | A construção da suíte de 51 testes automatizados nativos do Django permitiu refatorar a camada de *Services* sem introduzir regressões. | 100% de aprovação na suíte de testes (`Ran 51 tests in 56.533s - OK`) e zero bugs críticos encontrados no encerramento. | **Adotar a prática de Desenvolvimento Orientado a Testes (TDD) e integração contínua (CI)** com GitHub Actions desde a primeira *sprint* de desenvolvimento. |
| **5** | **Gerenciamento de Comunicação** | A instituição de reuniões quinzenais fixas com o orientador e o envio prévio de pautas e relatórios de status evitaram desalinhamentos. | Aprovação sem ressalvas na pré-banca e validação contínua da modelagem C4 e do DER. | **Manter a rotina de envio de Relatórios de Status quinzenais** em todos os projetos com patrocinadores externos, documentando decisões em *issues* do repositório. |