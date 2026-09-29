# Viabilidade Econômica

Estudo de viabilidade econômica e financeira para o desenvolvimento do software por uma equipe de **6 sócios**, simulando a operação de uma microempresa de tecnologia ao longo de **30 meses (2 anos e meio)**.

---

## 1. Premissas do Projeto

| Premissa | Valor Adotado | Observação |
| :--- | :--- | :--- |
| **Duração do projeto** | 30 meses (2,5 anos) | — |
| **Tamanho da equipe** | 6 sócios | Desenvolvedores e gestores |
| **Modelo de trabalho** | Remoto / Híbrido flexível | Reduz custos de infraestrutura física |
| **Remuneração dos sócios** | R$ 10.000,00 / mês por sócio | Pró-labore bruto; o INSS do sócio (11%, limitado ao teto) é descontado do próprio pró-labore |
| **Regime tributário** | Simples Nacional — Anexo III (via Fator R) | Software/SaaS é Anexo V por padrão; com folha ≥ 28% da receita, passa ao Anexo III |
| **Alíquota efetiva** | **≈ 13,13%** sobre o faturamento bruto | 4ª faixa do Anexo III (detalhada na seção 3) |
| **Margem de lucro** | 20% sobre os custos operacionais | Reserva técnica, investimento interno e remuneração do negócio |

---

## 2. Detalhamento dos Custos (30 Meses)

| Categoria | Descrição / Itens Incluídos | Custo Mensal / Pontual | Custo Total (30 Meses) |
| :--- | :--- | :--- | ---: |
| **Investimento Inicial (CAPEX)** | 6 laptops de alta performance (R$ 10.000/un) | Pontual (Mês 1) | R$ 60.000,00 |
| **Folha de Pagamento (Sócios)** | Pró-labore de R$ 10.000,00/mês × 6 sócios | R$ 60.000,00 / mês | R$ 1.800.000,00 |
| **Benefícios** | Plano de saúde empresarial (R$ 600/sócio) e ajuda de custo para internet/home office (R$ 500/sócio) | R$ 6.600,00 / mês | R$ 198.000,00 |
| **Serviços Operacionais e Legais** | Contabilidade especializada, assessoria jurídica (contratos) e conta bancária PJ | R$ 2.000,00 / mês | R$ 60.000,00 |
| **Infraestrutura Cloud & Servidores** | AWS / Google Cloud (servidores de dev/prod, banco de dados, storage e CDN) | R$ 1.500,00 / mês | R$ 45.000,00 |
| **Licenças de Software & Ferramentas** | GitHub Team, Figma, Jira/Notion, Google Workspace, Claude, IDEs e domínios | R$ 2.000,00 / mês | R$ 60.000,00 |
| **Despesas de Escritório / Eventuais** | Coworking sob demanda (reuniões com cliente) + reserva para imprevistos | R$ 800,00 / mês | R$ 24.000,00 |
| **Subtotal dos Custos Operacionais** | **Soma de todos os custos diretos e indiretos** | **R$ 74.900,00 / mês** (média) | **R$ 2.247.000,00** |

> O INSS patronal (CPP) não aparece como custo separado porque, no Anexo III, ele já está incluído na guia única do Simples (DAS).

---

## 3. Cálculo do Imposto (Simples Nacional — Anexo III)

A alíquota do Simples não é fixa: ela depende da **Receita Bruta dos últimos 12 meses (RBT12)**.

**Fórmula da alíquota efetiva:** `(RBT12 × Alíquota nominal − Parcela a deduzir) ÷ RBT12`

### Tabela do Anexo III

| Faixa | Receita Bruta em 12 Meses | Alíquota Nominal | Parcela a Deduzir |
| :---: | :--- | :---: | ---: |
| 1ª | Até R$ 180.000,00 | 6,00% | — |
| 2ª | De R$ 180.000,01 a R$ 360.000,00 | 11,20% | R$ 9.360,00 |
| 3ª | De R$ 360.000,01 a R$ 720.000,00 | 13,50% | R$ 17.640,00 |
| **4ª** | **De R$ 720.000,01 a R$ 1.800.000,00** | **16,00%** | **R$ 35.640,00** |
| 5ª | De R$ 1.800.000,01 a R$ 3.600.000,00 | 21,00% | R$ 125.640,00 |
| 6ª | De R$ 3.600.000,01 a R$ 4.800.000,00 | 33,00% | R$ 648.000,00 |

### Aplicação ao projeto

| Item | Cálculo | Valor |
| :--- | :--- | ---: |
| Receita bruta anual (RBT12) | Valor do contrato ÷ 30 × 12 | R$ 1.241.571,43 |
| Faixa de enquadramento | Entre R$ 720 mil e R$ 1,8 milhão | 4ª faixa |
| Imposto anual | R$ 1.241.571,43 × 16% − R$ 35.640,00 | R$ 163.011,43 |
| **Alíquota efetiva** | R$ 163.011,43 ÷ R$ 1.241.571,43 | **≈ 13,13%** |
| DAS médio mensal | R$ 163.011,43 ÷ 12 | R$ 13.584,29 |

### Verificação do Fator R

| Item | Cálculo | Valor |
| :--- | :--- | ---: |
| Folha de salários em 12 meses | R$ 60.000,00 × 12 (pró-labore) | R$ 720.000,00 |
| Receita bruta em 12 meses | — | R$ 1.241.571,43 |
| **Fator R** | Folha ÷ Receita | **≈ 58%** |
| Resultado | 58% ≥ 28% | Enquadrado no **Anexo III** ✅ |

> Se o Fator R ficasse abaixo de 28%, a empresa seria tributada pelo Anexo V, e a alíquota efetiva nesta mesma receita subiria para cerca de 19,1%.

---

## 4. Formação do Preço Final do Software

O imposto é calculado "por dentro", ou seja, incide sobre o próprio valor cobrado do cliente: **Preço = Subtotal ÷ (1 − alíquota efetiva)**.

| Etapa | Componente | Cálculo | Valor |
| :---: | :--- | :--- | ---: |
| 1 | Subtotal de Custos Operacionais | Soma da tabela de custos | R$ 2.247.000,00 |
| 2 | Margem de Lucro | 20% × R$ 2.247.000,00 | R$ 449.400,00 |
| 3 | **Subtotal antes dos Impostos** | (1) + (2) | **R$ 2.696.400,00** |
| 4 | Impostos (Simples Nacional ≈ 13,13%) | R$ 163.011,43/ano × 2,5 anos | R$ 407.528,57 |
| 5 | **Valor Total do Contrato** | (3) + (4) | **R$ 3.103.928,57** |

---

## 5. Resumo Financeiro Executivo

| Indicador | Valor | Forma de Cálculo |
| :--- | ---: | :--- |
| **Valor Total do Contrato** | R$ 3.103.928,57 | Preço final com margem e impostos |
| **Mensalidade Média do Cliente** | R$ 103.464,29 / mês | Valor total ÷ 30 meses |
| **Custo Operacional Mensal Médio** | R$ 74.900,00 / mês | Subtotal de custos ÷ 30 meses |
| **Imposto Mensal Médio (DAS)** | R$ 13.584,29 / mês | Imposto anual ÷ 12 |
| **Lucro Mensal Médio** | R$ 14.980,00 / mês | Margem de lucro ÷ 30 meses |
| **Receita Média por Sócio** | R$ 17.244,05 / mês | Mensalidade média ÷ 6 sócios |

> **Observação:** os valores seguem as regras do Simples Nacional vigentes em 2026. A Reforma Tributária (EC 132/2023) prevê a transição gradual de PIS/Cofins e ISS para CBS e IBS a partir de 2027. As empresas do Simples continuam recolhendo pela guia única, mas as alíquotas podem ser ajustadas ao longo da transição.