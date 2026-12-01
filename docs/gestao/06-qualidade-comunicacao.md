# 06 — Plano de Qualidade e Comunicação — ProfessorHub

## 1. Diretrizes Gerais de Qualidade e Comunicação
Para evitar a degradação da qualidade do software por alterações descontroladas ou divisão de tempo com outras demandas acadêmicas, foram definidos critérios objetivos de verificação para o produto e para a documentação. Além disso, estabeleceu-se um plano formal de comunicação para evitar desalinhamentos com o orientador e a banca examinadora.

---

## 2. Plano de Qualidade do Projeto (Linha de Base v1)

| Critério de Qualidade | O que é Avaliado / Métrica | Como é Verificado | Frequência | Ferramenta / Mecanismo |
| :--- | :--- | :--- | :---: | :--- |
| **Q01 — Cobertura e Aprovação de Testes** | Suíte de testes automatizados unitários e de integração | Execução automatizada com `django.test` | A cada *commit* e *pull request* | Pipeline CI no GitHub Actions |
| **Q02 — Padrão de Código Limpo** | Conformidade com PEP8 e legibilidade da camada de *Services* | Análise estática de código em Python | Contínua / A cada *commit* | `flake8` / `black` |
| **Q03 — Funcionamento dos Casos de Uso** | Requisitos funcionais (RF01 a RF38) e regras de agendamento | Testes de aceitação manual e validação funcional | A cada sprint / entrega de módulo | Inspeção em ambiente local |
| **Q04 — Conformidade da Documentação** | Estruturação do artigo final segundo o modelo SBC (4 a 6 páginas) | Validação de margens, seções, quadros e referências (Guia PMBOK) | Quinzenal e na pré-banca | Template LaTeX/Word da SBC |
| **Q05 — Integração com APIs do Google** | Comportamento com dados simulados (*mocks*) e tratamento de erros (HTTP 429) | Execução de testes de integração com *mocks* de requisições | A cada alteração na camada de serviços | Mocks nativos do Python (`unittest.mock`) |

---

## 3. Avaliação dos Critérios de Qualidade (Previsto × Realizado)

| Critério | Meta / Previsto | Resultado Realizado | Avaliação Final |
| :---: | :--- | :--- | :---: |
| **Q01** | Suíte de no mínimo 50 testes com 100% de aprovação | **51 testes automatizados executados e aprovados** (`Ran 51 tests in 56.533s - OK`) | **Atendido** |
| **Q02** | Ausência de erros críticos de sintaxe e padrão PEP8 | Código refatorado com camada de *Services* e verificado sem violações PEP8 | **Atendido** |
| **Q03** | 100% dos requisitos funcionais essenciais operacionais | Todos os 38 requisitos funcionais validados em ambiente de desenvolvimento | **Atendido** |
| **Q04** | Artigo formatado rigorosamente conforme modelo SBC | Artigo ajustado entre 4 e 6 páginas com citações do PMBOK (2017) | **Atendido** |
| **Q05** | Resiliência contra limite de cotas (HTTP 429) e falhas externas | Implementação de *Adapter*, retentativa exponencial e 9 testes com *mocks* | **Atendido** |

---

## 4. Plano de Comunicação do Projeto

| Parte Interessada | Informação a Comunicar | Frequência | Canal / Formato | Responsável |
| :--- | :--- | :---: | :--- | :--- |
| **Orientador** *(Prof. Herbert Rausch Fernandes)* | Progresso das entregas, código-fonte, dúvidas técnicas/acadêmicas e relatórios de status | Quinzenal | Reunião online/presencial, e-mail e issues no GitHub | Henrique Emerick |
| **Banca Examinadora** | Artigo final no padrão SBC, dossiê de gestão, sistema funcional e apresentação | Entrega Final | Documento PDF (Google Classroom) e defesa presencial | Henrique Emerick |
| **Professores Usuários (Comunidade)** | Protótipos de tela, fluxos de uso e validação das necessidades de agendamento | Mensal / Pontual | Entrevistas informais e testes de usabilidade | Henrique Emerick |

---

## 5. Rastreabilidade da Comunicação e Decisões
Todas as deliberações de reuniões quinzenais de orientação foram registradas em atas sucintas e issues do repositório, garantindo transparência no acompanhamento do cronograma e no controle das alterações de escopo.