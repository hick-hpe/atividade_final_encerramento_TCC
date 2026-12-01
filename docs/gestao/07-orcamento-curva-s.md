# 07 — Orçamento e Análise de Valor Agregado (EVM) — ProfessorHub

## 1. Diretriz de Custeio e Linha de Base
O projeto **ProfessorHub** foi desenvolvido de forma individual, sem desembolso financeiro direto (Custo Monetário R$ 0,00), utilizando infraestrutura *open-source* (Django, PostgreSQL, Docker, Redis) e o *Free Tier* de APIs do Google Cloud. 

Por esse motivo, o Gerenciamento de Valor Agregado (EVM) adota como unidade de medida o **Esforço em Horas de Trabalho (Horas/Homem)**, definindo o Orçamento no Término (ONT / BAC) em **320 horas**.

---

## 2. Indicadores Globais de EVM no Encerramento
Abaixo apresentam-se os valores calculados na data de encerramento do projeto:

| Indicador EVM | Sigla | Valor (Horas) | Interpretação / Significado |
| :--- | :---: | :---: | :--- |
| **Orçamento no Término** | `ONT` / `BAC` | **320 h** | Total de horas planejadas na linha de base original. |
| **Valor Planejado** | `VP` / `PV` | **320 h** | Esforço que deveria ter sido realizado até a data final (100%). |
| **Valor Agregado** | `VA` / `EV` | **320 h** | Trabalho efetivamente entregue e homologado (100% da EAP). |
| **Custo Real** | `CR` / `AC` | **345 h** | Esforço em horas realmente consumido no desenvolvimento. |
| **Variação de Custo** | `VC` / `CV` | **-25 h** | $VC = VA - CR$ ($320 - 345 = -25h$). Houve estouro de 25h no esforço. |
| **Variação de Prazo** | `VPr` / `SV` | **0 h** | $VPr = VA - VP$ ($320 - 320 = 0h$). 100% do escopo entregue na data. |
| **Índice de Desempenho de Custos** | `IDC` / `CPI` | **0,93** | $IDC = \frac{VA}{CR} = \frac{320}{345} \approx 0,93$. Eficiência de 93% no esforço. |
| **Índice de Desempenho de Prazos** | `IDP` / `SPI` | **1,00** | $IDP = \frac{VA}{VP} = \frac{320}{320} = 1,00$. Cumprimento de 100% do cronograma. |

---

## 3. Estimativa no Término (ENT / EAC) vs. Custo Real Final
* **ENT prevista no meio do projeto (fórmula $ENT = \frac{ONT}{IDC}$):** 
  $$ENT = \frac{320}{0,93} \approx 344,1 \text{ horas}$$
* **Custo Real Final (CR):** 345 horas.
* **Avaliação da Previsão:** A fórmula $ENT = \frac{ONT}{IDC}$ foi extremamente precisa, prevendo uma necessidade final de 344,1 horas frente às 345 horas reais consumidas. Isso confirma que a variação de desempenho observada durante a fase de integração manteve-se constante até o término do projeto.

---

## 4. Uso da Reserva de Contingência
* **Reserva de Contingência de Horas:** 40 horas previstas na linha de base inicial.
* **Uso Real:** Foram consumidas **25 horas** da reserva de contingência para absorver os impactos do **Risco R04** (esgotamento de cotas de requisição HTTP 429 da API do Google Classroom e complexidade na arquitetura assíncrona Celery/Redis).

---

## 5. Horas Estimadas (PERT) × Horas Realizadas por Pacote (Quadro 4)

| Pacote da EAP | PERT (h) | Realizado (h) | Desvio (%) | Causa Principal / Explicação |
| :--- | :---: | :---: | :---: | :--- |
| **1. Gestão e Requisitos** | 30 h | 25 h | -16,7% | Elicitação ágil conduzida diretamente com o orientador. |
| **2. Modelagem (DER, C4, UML)** | 35 h | 30 h | -14,3% | Reutilização de modelos padronizados em PlantUML. |
| **3. Setup da Infraestrutura** | 25 h | 25 h | 0,0% | Execução dentro do planejado via Docker Compose. |
| **4. Módulo de Autenticação** | 45 h | 55 h | **+22,2%** | **[Desvio 2]** Complexidade no fluxo de *Refresh Tokens* do OAuth 2.0. |
| **5. Calendário e Disciplinas** | 45 h | 40 h | -11,1% | Desenvolvimento fluido das views nativas do Django. |
| **6. Algoritmo de Distribuição** | 45 h | 55 h | **+23,3%** | **[Desvio 3]** Ajuste de regras de borda para feriados e recessos letivos. |
| **7. Integração Google & Celery** | 45 h | 65 h | **+44,4%** | **[Desvio 1]** Tratamento de limite de requisições (HTTP 429) e filas Redis. |
| **8. Suíte de 51 Testes** | 30 h | 30 h | 0,0% | Suíte nativa do Django executada sem gargalos técnicos. |
| **9. Documentação e Artigo** | 20 h | 20 h | 0,0% | Redação do dossiê final e artigo SBC no prazo. |
| **TOTAL** | **320 h** | **345 h** | **+7,8%** | **Estouro total de 25h absorvido pela reserva.** |
