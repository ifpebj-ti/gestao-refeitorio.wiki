# Documento de Visão — Sistema de Controle de Estoque da Cozinha do IFPE Campus Belo Jardim

## 1. Introdução

### 1.1 Contexto

A gestão do estoque da cozinha do IFPE Campus Belo Jardim envolve o acompanhamento de diversos tipos de alimentos, insumos e produtos utilizados diariamente na preparação das refeições. Atualmente, esse processo exige o controle das entradas e saídas de produtos, acompanhamento de quantidades disponíveis, registro dos valores dos itens, controle de notas de recebimento e organização de documentos relacionados ao setor.

Além dos produtos adquiridos externamente, a cozinha também recebe alimentos provenientes da produção interna do campus e da Agroindústria, como leite, ovos, queijos, iogurtes, carnes, hortaliças e outros produtos. Esses recebimentos possuem particularidades, como o registro das quantidades entregues e a necessidade de validação ou assinatura do nutricionista responsável em determinadas notas.

A ausência de um sistema centralizado pode dificultar o acompanhamento do estoque disponível, a rastreabilidade das movimentações, a consulta a documentos e notas, o levantamento dos custos dos produtos e a consolidação das informações ao final de cada período.

Diante desse cenário, propõe-se o desenvolvimento de uma plataforma web para centralizar e organizar a gestão do estoque da cozinha, permitindo maior controle sobre os produtos, movimentações, custos, produção interna e documentos relacionados ao setor.

### 1.2 Visão Geral do Projeto

O projeto visa desenvolver um **Sistema de Controle de Estoque da Cozinha do IFPE Campus Belo Jardim**, responsável pelo gerenciamento das entradas e saídas de alimentos e demais produtos utilizados pelo setor.

A plataforma permitirá cadastrar produtos, registrar movimentações de estoque, acompanhar quantidades disponíveis e armazenar informações referentes aos valores dos itens. Também deverá possibilitar o controle dos produtos recebidos da Agroindústria e de outras áreas de produção interna do campus, registrando sua origem, quantidade e documentação associada.

O sistema contará ainda com funcionalidades para gerenciamento de notas e documentos, permitindo armazenar os registros relacionados aos recebimentos e identificar aqueles que necessitam da validação ou assinatura do nutricionista responsável.

A partir das informações registradas, a plataforma poderá gerar relatórios periódicos, principalmente mensais, apresentando dados como entradas, saídas, saldo de estoque, produtos recebidos da produção interna e valores envolvidos nas movimentações.

---

## 2. Objetivos do Projeto

### 2.1 Objetivo Geral

Desenvolver uma plataforma web para centralizar e facilitar o controle do estoque da cozinha do IFPE Campus Belo Jardim, permitindo o acompanhamento das entradas e saídas de produtos, quantidades disponíveis, custos, recebimentos provenientes da produção interna, notas e documentos relacionados às atividades do setor.

### 2.2 Objetivos Específicos (SMART)

| Objetivo | Descrição |
|---|---|
| **Específico** | Desenvolver uma plataforma que permita cadastrar produtos, registrar entradas e saídas do estoque, controlar quantidades, valores, origem dos produtos, notas e documentos relacionados à cozinha. |
| **Mensurável** | Permitir que 100% das movimentações cadastradas no sistema sejam identificadas quanto ao produto, quantidade, tipo de movimentação, data e responsável, mantendo um histórico consultável. |
| **Atingível** | Desenvolver inicialmente um MVP contemplando cadastro de produtos, movimentações de estoque, produção interna, controle de notas/documentos e geração de relatórios básicos. |
| **Relevante** | Centralizar informações atualmente relacionadas a diferentes atividades da cozinha, facilitando o controle dos alimentos disponíveis, acompanhamento dos custos e rastreabilidade dos produtos recebidos. |
| **Temporal** | Entregar as funcionalidades essenciais do MVP dentro do período definido para desenvolvimento do projeto, realizando posteriormente testes e validações com os usuários responsáveis pela cozinha. |

---

## 3. Justificativa do Projeto

A implementação de um sistema para o gerenciamento do estoque da cozinha permitirá maior organização e rastreabilidade das informações relacionadas aos produtos utilizados no setor.

Entre os principais benefícios esperados estão:

- **Centralização das informações:** reunir em um único ambiente informações sobre produtos, movimentações, valores, notas e documentos.
- **Controle das entradas e saídas:** registrar cada movimentação realizada no estoque, permitindo identificar quando determinado produto entrou ou foi utilizado.
- **Acompanhamento do saldo de estoque:** disponibilizar a quantidade atual de cada produto com base nas movimentações registradas.
- **Maior controle financeiro:** registrar o valor dos produtos recebidos ou adquiridos, possibilitando acompanhar os custos associados ao estoque.
- **Controle da produção interna:** registrar alimentos provenientes das diferentes áreas produtivas do campus, como leite, ovos, queijo, iogurte, carnes, hortaliças e outros produtos.
- **Rastreabilidade dos recebimentos:** identificar a origem dos produtos, a data de recebimento, a quantidade recebida e demais informações importantes.
- **Controle de notas:** organizar as notas relacionadas aos produtos recebidos, inclusive aquelas provenientes da Agroindústria e que necessitam de validação ou assinatura do nutricionista.
- **Organização documental:** armazenar documentos relacionados às atividades da cozinha e facilitar sua localização posteriormente.
- **Geração de relatórios:** consolidar as informações do estoque em relatórios periódicos que auxiliem o acompanhamento das movimentações e dos custos.
- **Apoio à tomada de decisão:** disponibilizar informações mais organizadas sobre consumo, estoque e recebimentos, auxiliando no planejamento das necessidades futuras da cozinha.

---

## 4. Stakeholders

### 4.1 Identificação de Stakeholders

| Stakeholder | Descrição | Interesses |
|---|---|---|
| **Nutricionista** | Profissional responsável pelo acompanhamento das atividades da cozinha e pela validação de determinados recebimentos e documentos. | Acompanhar estoque, recebimentos, quantidades, documentos e notas, além de possuir informações consolidadas para controle do setor. |
| **Equipe da cozinha** | Profissionais que utilizam diariamente os produtos armazenados e participam das movimentações do estoque. | Registrar e consultar entradas, saídas e disponibilidade dos produtos de maneira simples e rápida. |
| **Responsável pelo estoque** | Usuário responsável diretamente pela organização e acompanhamento dos produtos armazenados. | Conhecer o saldo atual dos produtos, acompanhar movimentações e evitar falta ou inconsistências no estoque. |
| **Agroindústria** | Setor do campus responsável por fornecer determinados alimentos e produtos para a cozinha. | Registrar e comprovar as entregas realizadas, juntamente com as respectivas quantidades e documentos. |
| **Setores de produção interna** | Áreas responsáveis pela produção de alimentos como leite, ovos, carnes, hortaliças e derivados. | Garantir que os produtos destinados à cozinha tenham suas quantidades e origens corretamente registradas. |
| **Gestão do campus** | Responsáveis administrativos que podem necessitar de informações consolidadas sobre estoque, consumo e valores. | Obter relatórios e informações que apoiem o planejamento e acompanhamento dos recursos utilizados na cozinha. |
| **Desenvolvedores** | Equipe responsável pela análise, desenvolvimento, testes e manutenção da plataforma. | Desenvolver uma solução funcional, segura e adequada às necessidades dos usuários. |

---

## 5. Escopo do Projeto

### 5.1 Escopo — Inclusões

O escopo inicial do sistema contempla:

- **Cadastro de produtos:** registro dos alimentos e demais itens existentes no estoque, incluindo nome, categoria, unidade de medida e demais informações necessárias.
- **Registro de entradas:** registro dos produtos que entram no estoque, contendo informações como produto, quantidade, data, origem e valor.
- **Registro de saídas:** controle dos produtos retirados do estoque para utilização na cozinha.
- **Saldo de estoque:** cálculo da quantidade disponível de cada produto considerando suas entradas e saídas.
- **Histórico de movimentações:** consulta às movimentações realizadas, possibilitando identificar quando, quanto e qual produto entrou ou saiu do estoque.
- **Controle de valores:** registro do valor unitário e/ou total dos produtos, permitindo o acompanhamento dos custos envolvidos nas entradas do estoque.
- **Controle de produção interna:** registro dos alimentos recebidos das áreas produtivas do campus, como:
  - leite;
  - ovos;
  - queijo;
  - iogurte;
  - carnes;
  - hortaliças;
  - outros produtos produzidos internamente.
- **Identificação da origem dos produtos:** diferenciação entre produtos adquiridos externamente, recebidos da Agroindústria ou provenientes de outros setores produtivos do campus.
- **Controle de notas de recebimento:** cadastro das notas associadas aos produtos recebidos, incluindo data, produtos, quantidades e responsável.
- **Controle de validação das notas:** identificação das notas que necessitam de assinatura ou validação do nutricionista e acompanhamento de seu status.
- **Armazenamento de documentos:** possibilidade de anexar e consultar documentos relacionados ao estoque, recebimentos e atividades da cozinha.
- **Consulta e filtros:** pesquisa de produtos e movimentações por critérios como período, produto, categoria, origem ou tipo de movimentação.
- **Relatório mensal:** geração de relatório consolidado contendo informações como:
  - produtos recebidos;
  - produtos utilizados;
  - quantidades movimentadas;
  - saldo final;
  - valores registrados;
  - produtos provenientes da produção interna.
- **Controle de usuários:** gerenciamento dos usuários autorizados a acessar e utilizar as funcionalidades da plataforma.

### 5.2 Escopo — Exclusões

Neste primeiro momento, não fazem parte do escopo inicial:

- **Controle de fornecedores completo:** o sistema poderá registrar a origem de uma entrada, mas não contemplará inicialmente um módulo completo de gestão de fornecedores.
- **Processo de compras e licitações:** o sistema não realizará processos licitatórios, cotações ou pedidos de compras.
- **Gestão financeira institucional:** os valores registrados terão finalidade de acompanhamento do estoque e não substituirão sistemas oficiais de gestão financeira ou contábil do IFPE.
- **Controle fiscal:** o sistema não será responsável pela emissão de notas fiscais ou pelo cumprimento de obrigações tributárias.
- **Automação da produção agrícola ou agroindustrial:** o sistema registrará os produtos recebidos desses setores, mas não gerenciará todo o processo produtivo das respectivas áreas.
- **Integração com sistemas institucionais:** integrações com sistemas administrativos já utilizados pelo IFPE não fazem parte do MVP e poderão ser avaliadas posteriormente.
- **Previsão automática de consumo ou demanda:** análises preditivas para sugerir automaticamente compras ou quantidades futuras não serão contempladas inicialmente.

---

## 6. Principais Funcionalidades

### 6.1 Gestão de Produtos

Permitirá cadastrar e manter as informações dos produtos utilizados pela cozinha, como nome, categoria, unidade de medida e valor de referência.

### 6.2 Gestão de Estoque

Responsável por registrar entradas e saídas, calcular o saldo disponível e manter o histórico das movimentações realizadas.

### 6.3 Produção Interna

Permitirá registrar alimentos provenientes das áreas produtivas do próprio campus, identificando:

- produto;
- setor de origem;
- quantidade recebida;
- unidade de medida;
- data de recebimento;
- responsável;
- observações;
- documento ou nota relacionada.

### 6.4 Gestão de Notas

Permitirá registrar as notas referentes aos produtos recebidos, principalmente aqueles provenientes da Agroindústria.

As notas poderão conter:

- número ou identificação;
- data;
- origem;
- produtos;
- quantidade de cada produto;
- documento anexado;
- nutricionista responsável;
- status da validação.

Os possíveis status poderão ser definidos posteriormente com o cliente, por exemplo:

- Pendente;
- Validada/Assinada;
- Cancelada.

### 6.5 Gestão de Documentos

Permitirá armazenar e organizar arquivos associados às atividades da cozinha, podendo relacioná-los a uma nota, movimentação ou recebimento.

### 6.6 Relatórios

Permitirá gerar relatórios das movimentações realizadas em determinado período, principalmente mensalmente.

Entre os dados que poderão ser apresentados estão:

- estoque inicial;
- entradas do período;
- saídas do período;
- saldo final;
- valor das entradas;
- produtos mais utilizados;
- produtos recebidos por produção interna;
- quantidade recebida por setor de origem;
- notas emitidas;
- notas pendentes de validação.

---

## 7. Regras de Negócio Iniciais

Com base na primeira conversa com o cliente, algumas regras iniciais podem ser consideradas:

1. Toda entrada de produto deverá informar pelo menos o produto, a quantidade e a data da movimentação.
2. Toda saída deverá estar associada a um produto previamente cadastrado no sistema.
3. Uma saída não deverá permitir que o saldo do produto se torne negativo, salvo caso o cliente determine posteriormente uma exceção.
4. Cada movimentação deverá permanecer registrada no histórico para permitir rastreabilidade.
5. Produtos provenientes da produção interna deverão ter sua origem identificada.
6. Um recebimento poderá conter diferentes produtos e respectivas quantidades.
7. Notas provenientes da Agroindústria poderão exigir validação ou assinatura do nutricionista responsável.
8. Uma nota poderá estar vinculada a um ou mais produtos recebidos.
9. Documentos poderão ser relacionados a notas ou movimentações específicas.
10. O estoque atual deverá ser calculado considerando as entradas e saídas registradas no sistema.
11. Os valores registrados nos produtos deverão ser utilizados para fins de acompanhamento e geração de relatórios, não representando necessariamente dados contábeis oficiais do IFPE.

---

## 8. Premissas e Pontos a Validar com o Cliente

Como este documento foi elaborado a partir de uma primeira conversa de levantamento, alguns pontos ainda precisam ser detalhados nas próximas reuniões:

- Quem poderá cadastrar produtos?
- Quem poderá registrar entradas e saídas?
- Existe apenas um estoque ou diferentes locais de armazenamento?
- Uma saída precisa informar para qual finalidade ou refeição o produto foi utilizado?
- É necessário controlar validade dos alimentos?
- É necessário controlar lote dos produtos?
- É necessário registrar perdas, produtos vencidos ou descartados?
- O sistema deverá avisar quando um produto estiver com estoque baixo?
- Existe uma quantidade mínima definida para cada produto?
- Como é calculado atualmente o valor dos produtos?
- É necessário controlar orçamento mensal ou apenas registrar os valores dos produtos recebidos?
- O orçamento possui um limite definido por mês ou por ano?
- A produção interna possui algum documento específico que acompanha a entrega?
- Quais setores do campus fornecem produtos para a cozinha?
- A assinatura do nutricionista precisará ocorrer digitalmente dentro do sistema ou o sistema apenas armazenará uma nota já assinada?
- Quais documentos precisam ser armazenados?
- Existe algum padrão obrigatório para o relatório mensal?
- O relatório precisa ser exportado em PDF, Excel ou ambos?
- Por quanto tempo os documentos e movimentações deverão permanecer armazenados?
- Existem diferentes níveis de acesso para nutricionista, estoque, cozinha e administração?

---

## 9. Conclusão

O desenvolvimento do **Sistema de Controle de Estoque da Cozinha do IFPE Campus Belo Jardim** busca centralizar e digitalizar atividades relacionadas ao gerenciamento dos alimentos e produtos utilizados pela cozinha.

A plataforma permitirá controlar as entradas e saídas do estoque, acompanhar as quantidades disponíveis, registrar os valores dos produtos, gerenciar alimentos provenientes da produção interna, organizar notas de recebimento e armazenar documentos relacionados ao setor.

Além de proporcionar maior organização e rastreabilidade, a geração de relatórios poderá facilitar o acompanhamento mensal das movimentações e dos recursos utilizados pela cozinha.

Como o projeto ainda se encontra em fase inicial de levantamento, as próximas interações com o cliente serão fundamentais para validar os fluxos existentes, detalhar as regras de negócio e priorizar as funcionalidades que deverão fazer parte do MVP.