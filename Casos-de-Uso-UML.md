# Diagrama UML de Casos de Uso — MERP

## 1. Objetivo

Este documento apresenta o diagrama UML de casos de uso do MERP. O diagrama representa, de forma visual, as principais funcionalidades previstas para o sistema e os tipos de usuários que podem interagir com elas.

O modelo foi elaborado com base na documentação e no backlog do projeto. Portanto, ele representa tanto funcionalidades descritas para o sistema quanto funcionalidades planejadas.

## 2. Atores do sistema

Os atores representam os perfis de usuário que interagem com o ERP.

| Ator | Descrição |
|---|---|
| **Usuário não autenticado** | Pessoa que ainda não entrou no sistema. Pode realizar cadastro, acessar a tela de login e solicitar recuperação de senha. |
| **Operador de Caixa** | Usuário voltado às atividades operacionais do dia a dia, como consultar estoque e clientes e registrar vendas no PDV. |
| **Gerente** | Usuário com permissões ampliadas para gerenciar cadastros, movimentações de estoque, compras, financeiro e relatórios, além das atividades atribuídas ao operador. |
| **Administrador** | Usuário responsável pela administração do sistema, incluindo aprovação de cadastros, gerenciamento de usuários e permissões e configuração dos dados da empresa. |

### Hierarquia de permissões

No diagrama, a generalização entre os atores indica uma hierarquia de permissões:

- O **Gerente** herda as permissões atribuídas ao **Operador de Caixa** e possui permissões adicionais.
- O **Administrador** herda as permissões atribuídas ao **Gerente** e possui permissões administrativas adicionais.

Essa hierarquia é uma representação simplificada para facilitar a leitura. As permissões definitivas devem seguir as regras de autorização efetivamente adotadas pelo projeto.

## 3. Módulos e casos de uso

### 3.1. Autenticação e usuários

Reúne as funcionalidades de acesso e administração de contas:

- Realizar cadastro;
- Realizar login e logout;
- Recuperar senha;
- Aprovar cadastro de usuário;
- Gerenciar usuários e permissões.

A aprovação de cadastros e a administração de permissões são representadas como responsabilidades administrativas.

### 3.2. Cadastros

Agrupa o gerenciamento dos principais registros utilizados pelo ERP:

- Clientes;
- Fornecedores;
- Produtos;
- Categorias de produtos.

Esses cadastros fornecem informações utilizadas nas operações de venda, compra e controle de estoque.

### 3.3. Estoque

Representa as operações de acompanhamento e movimentação dos produtos:

- Consultar estoque;
- Registrar entradas e saídas;
- Consultar o histórico de movimentações;
- Consultar alertas de estoque baixo.

As movimentações de entrada e saída devem manter o histórico necessário para acompanhar as alterações nas quantidades dos produtos.

### 3.4. Vendas e PDV

Representa o processo de venda no ponto de venda (PDV), incluindo:

- Realizar venda;
- Selecionar produtos;
- Identificar o cliente, quando aplicável;
- Calcular subtotal, descontos e total;
- Registrar pagamento;
- Consultar vendas realizadas;
- Cancelar venda.

O caso de uso **Realizar venda no PDV** está relacionado às etapas necessárias para concluir uma venda. A identificação do cliente foi modelada como comportamento opcional, pois nem toda venda precisa necessariamente estar vinculada a um cliente cadastrado.

O cancelamento de vendas é apresentado como uma funcionalidade prevista no modelo; sua disponibilidade e suas regras devem ser confirmadas na implementação.

### 3.5. Compras

Reúne as operações de registro e consulta de compras:

- Registrar compra;
- Selecionar fornecedor;
- Adicionar produtos à compra;
- Calcular o total da compra;
- Consultar compras realizadas.

O registro de uma compra deve permitir identificar o fornecedor, os produtos envolvidos e o valor total da operação. Quando implementada a integração com estoque, a entrada dos produtos comprados deve refletir-se nas quantidades disponíveis.

### 3.6. Financeiro

Representa o controle financeiro da empresa:

- Gerenciar contas a pagar;
- Gerenciar contas a receber;
- Registrar pagamento de contas;
- Consultar pendências financeiras;
- Consultar histórico financeiro.

**Importante:** neste diagrama, o módulo financeiro se refere ao controle financeiro operacional da empresa, como contas a pagar e a receber, previsto no backlog. Ele não deve ser confundido com a gestão de cobranças da assinatura ou do plano de utilização do próprio ERP.

### 3.7. Dashboard e relatórios

Reúne funcionalidades de consulta e acompanhamento gerencial:

- Consultar dashboard;
- Consultar relatórios de vendas;
- Consultar relatórios de compras;
- Consultar relatórios de estoque;
- Consultar relatórios financeiros;
- Exportar relatórios em PDF.

O dashboard apresenta informações resumidas, enquanto os relatórios permitem consultar dados de áreas específicas. A exportação em PDF está incluída como funcionalidade planejada e deve ser confirmada na versão implementada.

### 3.8. Fiscal e configurações

Inclui funcionalidades relacionadas à emissão de documentos fiscais e às configurações da empresa:

- Emitir documentos fiscais;
- Configurar dados da empresa.

A emissão de documentos fiscais deve respeitar as permissões dos perfis e os requisitos técnicos e legais aplicáveis. A configuração dos dados da empresa foi atribuída ao administrador no modelo.

## 4. Relacionamentos UML utilizados

O diagrama utiliza os seguintes tipos de relacionamento:

### Associação

É representada por uma linha entre um ator e um caso de uso. Indica que aquele perfil pode interagir com a funcionalidade correspondente.

### `<<include>>`

Indica que um caso de uso inclui obrigatoriamente o comportamento de outro como parte de seu fluxo.

No diagrama, a realização de uma venda inclui a seleção de produtos, o cálculo dos valores e o registro do pagamento. O registro de uma compra inclui a seleção do fornecedor, a adição de produtos e o cálculo do total.

### `<<extend>>`

Indica um comportamento adicional ou opcional que pode ocorrer em determinadas condições durante outro caso de uso.

No diagrama, a identificação do cliente estende o caso de uso de realização de venda, pois pode ser opcional. A exportação em PDF foi representada como extensão dos casos de uso de consulta de relatórios.

### Generalização entre atores

É representada por uma linha com triângulo apontando para o ator mais genérico. Indica que o ator especializado herda as relações e permissões representadas para o ator mais genérico.

Neste modelo, o gerente herda as permissões do operador, e o administrador herda as do gerente.

## 5. Código-fonte do diagrama

O diagrama foi escrito em PlantUML, uma linguagem textual que permite gerar diagramas UML a partir de código. O código-fonte deve ser mantido junto à documentação para facilitar futuras alterações.

Para renderizar ou editar o diagrama, utilize o [PlantUML Online Server](https://www.plantuml.com/plantuml/uml/) e cole o código-fonte definido para o diagrama de casos de uso.

## 6. Observações e limitações

O diagrama é um **modelo de referência das funcionalidades do ERP-FATEC**, elaborado com base na documentação e no backlog consultados. Ele não deve ser interpretado automaticamente como uma descrição exata de tudo o que já está implementado.

Algumas funcionalidades representadas — como cancelamento de vendas, exportação de relatórios em PDF, alertas de estoque baixo e determinadas permissões por perfil — precisam ser verificadas na implementação atual do sistema. A presença delas no diagrama indica que foram consideradas no modelo, não que estejam necessariamente disponíveis na versão em produção.

As permissões dos atores também devem ser validadas com as regras reais de autorização do projeto. A hierarquia de operador, gerente e administrador simplifica a apresentação e pode precisar de ajustes conforme a implementação.

Por fim, o diagrama de casos de uso apresenta **o que** os usuários podem fazer no sistema, mas não detalha toda a sequência de telas, validações, regras de negócio ou o funcionamento interno de cada operação. Esses aspectos podem ser documentados separadamente por meio de descrições de casos de uso, diagramas de atividade ou diagramas de sequência.
