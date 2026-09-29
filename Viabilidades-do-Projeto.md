# Viabilidade Operacional
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A Viabilidade Operacional baseia-se no conhecimento necessário para a construção de um projeto. O projeto consiste no planejamento, modelagem e desenvolvimento de um Sistema Integrado de Gestão Empresarial (ERP) baseado em arquitetura Web modular.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para a execução do projeto, é necessário possuir conhecimentos relacionados ao desenvolvimento de sistemas Web, lógica de programação, modelagem de dados, desenvolvimento de interfaces e utilização de ferramentas de controle de versão. Esses conhecimentos são fundamentais para que as etapas de análise, planejamento, desenvolvimento, testes e manutenção do sistema sejam realizadas de forma adequada.

### Ferramentas Utilizadas no Projeto

| Tecnologias / Ferramenta | Conhecimento Necessário | Papel no projeto |
| :--- | :--- | :--- |
| **PHP 8.3+** | Saber como planejar e executar as demandas do projeto utilizando da linguagem de programação para o desenvolvimento do programa, por meio da interpretação, lógica e conhecimento. Ter experiência prévia em programação e áreas correlatas da tecnologia.  | Linguagem Principal |
| **Laravel 11.x / 12.x** | Saber como utilizar o framework Laravel para o desenvolvimento do projeto, por meio da utilização de suas ferramentas, recursos, estrutura e funcionalidades. Ter experiência prévia com desenvolvimento de aplicações utilizando PHP e conhecimento em frameworks backend. | Framework Backend |
| **MySQL** | Saber como utilizar o banco de dados MySQL para o armazenamento e gerenciamento das informações do projeto, por meio da criação, consulta, alteração e exclusão de dados. Ter experiência prévia com bancos de dados relacionais e conhecimento em SQL. | Banco de Dados Relacional |
| **Blade Templates & Tailwind CSS** | Saber como desenvolver e estruturar as interfaces do projeto utilizando o sistema de templates Blade e o framework Tailwind CSS, por meio da criação, organização e estilização das páginas. Ter experiência prévia com desenvolvimento frontend e conhecimento em HTML e CSS. | Camada de Apresentação (UI) |
| **Git & GitHub** | Saber como utilizar as ferramentas Git e GitHub para o controle e gerenciamento do código-fonte do projeto, por meio da criação de commits, branches, versionamento e compartilhamento do código. Ter experiência prévia com controle de versão e desenvolvimento colaborativo. | Controle de Versão |

# Viabilidade Técnica

A Viabilidade Técnica analisa os recursos tecnológicos, ferramentas, linguagens e infraestrutura necessários para construir e manter o projeto: um Sistema Integrado de Gestão Empresarial (ERP) baseado em arquitetura Web modular.

| Camada / Recurso | Tecnologia | Função no projeto | Justificativa da viabilidade |
|---|---|---|---|
| Linguagem principal | PHP 8.3+ | Implementação das regras de negócio e funcionalidades do sistema | Linguagem madura e robusta para o desenvolvimento de aplicações Web |
| Framework | Laravel | Organização da aplicação, rotas, autenticação, validações e acesso ao banco | Oferece recursos prontos e suporte a uma arquitetura modular |
| Banco de dados | MySQL | Armazenamento e gerenciamento das informações | Banco relacional capaz de lidar com grandes volumes de dados e múltiplos relacionamentos; integração nativa com o Laravel |
| Camada de apresentação | Blade Templates | Construção dinâmica das páginas | Integrado ao Laravel, permite reaproveitar componentes entre os módulos |
| Estilização | Tailwind CSS | Criação e padronização dos elementos visuais | Facilita interfaces organizadas e responsivas |
| Controle de versão | Git & GitHub | Histórico de alterações, branches e colaboração | Mantém o histórico das modificações e facilita a manutenção e evolução |
| Arquitetura | Web modular | Separação do ERP em módulos independentes | Permite expandir o sistema conforme novas necessidades e separa as responsabilidades entre camadas |

### Integração entre as tecnologias

```mermaid
flowchart TB
    U([Usuário / Navegador]) --> V

    subgraph Apresentacao[Camada de Apresentação]
        V[Blade Templates]
        T[Tailwind CSS]
        T -.estiliza.-> V
    end

    subgraph Aplicacao[Camada de Aplicação - PHP 8.3+ com Laravel]
        R[Rotas e Autenticação]
        N[Regras de Negócio e Validações]
        subgraph Modulos[Arquitetura Web Modular]
            M1[Cadastros]
            M2[Estoque]
            M3[Vendas]
            M4[Financeiro]
            M5[Fiscal]
        end
        R --> N --> Modulos
    end

    subgraph Dados[Camada de Dados]
        DB[(MySQL)]
    end

    V --> R
    Modulos --> DB

    G[Git & GitHub] -.versiona o código de.-> Aplicacao
    G -.versiona o código de.-> Apresentacao
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A Viabilidade Técnica baseia-se na análise dos recursos tecnológicos, ferramentas, linguagens e infraestrutura necessários para a construção e funcionamento do projeto. O projeto consiste no planejamento, modelagem e desenvolvimento de um Sistema Integrado de Gestão Empresarial (ERP) baseado em arquitetura Web modular, sendo necessário avaliar se as tecnologias escolhidas são adequadas para atender às necessidades do sistema.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A utilização do PHP 8.3+ como linguagem principal apresenta viabilidade técnica devido à sua capacidade de desenvolver aplicações Web robustas, permitindo a implementação das regras de negócio e funcionalidades necessárias para o sistema, onde o Laravel complementa essa estrutura fornecendo recursos para organização da aplicação, gerenciamento de rotas, autenticação, validações, acesso ao banco de dados e desenvolvimento de uma arquitetura modular.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Para o armazenamento e gerenciamento das informações, o MySQL apresenta-se como uma solução adequada por ser um banco de dados relacional capaz de trabalhar com grandes volumes de informações e diferentes relacionamentos entre os dados, onde sua integração com o Laravel permite realizar operações de persistência, consulta e manipulação das informações de forma estruturada.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Na camada de apresentação, a utilização de Blade Templates & Tailwind CSS possibilita o desenvolvimento de interfaces organizadas, responsivas e adequadas aos diferentes módulos do sistema. O Blade permite a construção dinâmica das páginas, enquanto o Tailwind facilita a criação e padronização dos elementos visuais da aplicação.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O uso do Git & GitHub também apresenta viabilidade técnica para o projeto, possibilitando o controle de versões, gerenciamento das alterações realizadas no código-fonte, criação de branches e colaboração durante o desenvolvimento. Dessa forma, é possível manter um histórico das modificações e facilitar a manutenção e evolução do sistema.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Além das tecnologias de desenvolvimento, a arquitetura Web modular permite que os diferentes módulos do ERP sejam desenvolvidos e mantidos de maneira organizada, possibilitando a expansão do sistema conforme novas necessidades sejam identificadas. A separação das responsabilidades entre as camadas da aplicação também contribui para a manutenção, escalabilidade e evolução do projeto.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dessa forma, considerando as tecnologias selecionadas, os recursos disponíveis e a arquitetura proposta, conclui-se que o projeto apresenta viabilidade técnica, uma vez que as ferramentas escolhidas são compatíveis entre si e possuem os recursos necessários para o desenvolvimento, implantação, manutenção e futura expansão.

# Viabilidade de Cronograma

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A viabilidade do cronograma considera o desenvolvimento da primeira versão funcional do ERP entre setembro e dezembro de 2026, contemplando as etapas de levantamento de requisitos, modelagem, implementação da arquitetura, desenvolvimento dos módulos do MVP, integração, testes e implantação.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;O cronograma foi elaborado considerando que o sistema será desenvolvido como um Monólito Modular, com suporte à arquitetura Multi-Tenant desde o início, permitindo que a solução seja inicialmente utilizada em uma empresa e posteriormente expandida para o modelo SaaS, onde também são consideradas as decisões arquiteturais relacionadas ao isolamento entre módulos, prevenção de problemas de performance e utilização de eventos e contratos para comunicação entre os domínios. Ele apresenta viabilidade concentrando-se inicialmente nos módulos de PDV, Estoque e Clientes, e a utilização do Laravel, juntamente com a estrutura de Monólito Modular, permite que os módulos sejam desenvolvidos de forma organizada sem exigir a complexidade de uma arquitetura baseada em microsserviços.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A adoção do Multi-Tenancy desde o início do projeto também deve ser considerada uma atividade prioritária, pois seu desenvolvimento posterior poderia exigir alterações significativas na estrutura de dados e nas regras de acesso. Por isso, a criação da estrutura de tenants e do isolamento dos dados ocorre já na fase de arquitetura, antes da implementação completa dos módulos de negócio.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Da mesma forma, a utilização de Eventos de Domínio, Contratos e Interfaces permite estabelecer desde o começo uma comunicação desacoplada entre os módulos, onde uma venda concluída no PDV poderá gerar um evento responsável por acionar a baixa do estoque, sem que o módulo precise manipular diretamente os modelos internos do módulo de Estoque.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Por fim, os testes serão realizados progressivamente durante o desenvolvimento, sendo intensificados em dezembro. Essa estratégia permite identificar problemas de integração, isolamento de dados, regras de negócio e desempenho antes da implantação.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Assim, a primeira fase do projeto, iniciada em setembro de 2026, será destinado principalmente ao planejamento, outubro à construção da base arquitetural, outubro à novembro ao desenvolvimento do MVP e dezembro à integração, testes, documentação e implantação. Ao final desse período, espera-se obter uma primeira versão funcional do ERP, preparada estruturalmente para receber os demais módulos previstos no projeto no futuro, como Financeiro, Orçamentos e emissão de documentos fiscais, em etapas posteriores.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Na segunda fase, prevista para ocorrer entre fevereiro e junho de 2027, o projeto será direcionado à expansão e ao aprimoramento do ERP a partir da primeira versão funcional desenvolvida na etapa anterior. Nesse período, serão priorizadas a implementação dos módulos de Financeiro, Orçamentos e emissão de documentos fiscais, além da evolução das funcionalidades existentes de PDV, Estoque e Clientes. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Também serão realizados aprimoramentos na arquitetura Multi-Tenant, visando preparar o sistema para atender diferentes empresas de forma segura e independente, bem como melhorias de desempenho, usabilidade e segurança, onde a integração entre os novos módulos e os módulos já existentes será realizada por meio dos eventos, contratos e interfaces definidos na arquitetura inicial, mantendo o baixo acoplamento entre os domínios.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ao final destes períodos, espera-se obter uma versão mais completa e consolidada do ERP, com maior cobertura das necessidades operacionais e comerciais do público-alvo e uma estrutura preparada para sua futura disponibilização como solução SaaS.

# Viabilidade Econômica

Estudo de viabilidade econômica e financeira para o desenvolvimento de um projeto de software corporativo por uma equipe de **6 sócios**, simulando a operação de uma microempresa de tecnologia ao longo de **2 anos e meio (30 meses)**.

---

## 1. Premissas do Projeto

* **Duração do Projeto:** 30 meses (2,5 anos)
* **Tamanho da Equipe:** 6 sócios desenvolvedores/gestores
* **Modelo de Trabalho:** Remoto / Híbrido Flexível (otimização de custos de infraestrutura física)
* **Remuneração dos Sócios:** R$ 10.000,00 / mês por sócio (Pró-labore)
* **Regime Tributário:** Simples Nacional (Anexo V com Fator R enquadrado no Anexo III, alíquota efetiva estimada em **8%** sobre o faturamento bruto)
* **Margem de Lucro da Empresa:** 20% sobre os custos operacionais (destinada a reserva técnica, investimento interno e remuneração do negócio)

---

# Detalhamento Financeiro do Projeto

## 2. Detalhamento dos Custos (30 Meses)

| Categoria | Descrição / Itens Incluídos | Custo Mensal / Pontual | Custo Total (30 Meses) |
| :--- | :--- | :--- | :--- |
| **Investimento Inicial (CAPEX)** | 6 Laptops de alta performance (R$ 10.000/un) | Pontual (Mês 1) | R$ 60.000,00 |
| **Folha de Pagamento (Sócios)** | Pro-labore de R$ 10.000,00/mês × 6 sócios | R$ 60.000,00 / mês | R$ 1.800.000,00 |
| **Encargos e Benefícios** | INSS (Pró-labore), plano de saúde básico e ajuda de custo para internet/home office (R$ 500/sócio) | R$ 6.200,00 / mês | R$ 186.000,00 |
| **Serviços Operacionais e Legais** | Contabilidade especializada, assessoria jurídica (contratos) e conta bancária PJ | R$ 2.000,00 / mês | R$ 60.000,00 |
| **Infraestrutura Cloud & Servidores** | AWS / Google Cloud (Servidores de dev/prod, banco de dados, storage e CDN) | R$ 1.500,00 / mês | R$ 45.000,00 |
| **Licenças de Software & Ferramentas** | GitHub Team, Figma, Jira/Notion, Google Workspace, Claude, IDEs e domínios | R$ 2.000,00 / mês | R$ 60.000,00 |
| **Despesas de Escritório / Eventuais** | Coworking sob demanda (reuniões com cliente) + reserva para imprevistos | R$ 800,00 / mês | R$ 24.000,00 |
| **Subtotal dos Custos Operacionais** | **Soma de todos os custos diretos e indiretos** | — | **R$ 2.235.000,00** |

---

## 3. Formação do Preço Final do Software

Para determinar o valor total a ser cobrado do cliente, adiciona-se a margem de lucro e calcula-se a incidência de impostos sobre a receita bruta (aplicando os 8% "por dentro"):

```text
1. Subtotal de Custos Operacionais:    R$ 2.235.000,00
2. Margem de Lucro (20%):              R$   447.000,00
------------------------------------------------------
3. Subtotal antes dos Impostos:        R$ 2.682.000,00
4. Impostos (Simples Nacional ~8%):    R$   233.217,39
------------------------------------------------------
VALOR TOTAL DO CONTRATO:               R$ 2.915.217,39
```

---

## 4. Resumo Financeiro Executivo

* **Valor Total do Contrato:** `R$ 2.915.217,39`
* **Mensalidade Média do Cliente:** `R$ 97.173,91 / mês`
* **Custo Operacional Mensal Médio:** `R$ 74.500,00 / mês` *(Subtotal de Custos / 30 meses)*
* **Custo Médio por Sócio:** `R$ 16.195,65 / mês` *(Mensalidade média dividida pelos 6 sócios)*