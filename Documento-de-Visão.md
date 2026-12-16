# 1. Introdução
 
## 1.1 Contexto
 
A gestão do estoque da cozinha do IFPE Campus Belo Jardim envolve o acompanhamento de diversos tipos de alimentos, insumos e produtos utilizados diariamente na preparação das refeições. O processo abrange o controle das entradas e saídas de produtos, o acompanhamento das quantidades disponíveis em diferentes locais de armazenamento, o registro dos valores dos itens e o controle das datas de validade.
 
Além dos produtos adquiridos externamente, a cozinha também recebe alimentos provenientes da produção interna do campus — como leite, ovos, queijos, iogurtes, carnes e hortaliças — identificados por setor de origem, quantidade, data de recebimento e responsável.
 
O sistema também contempla o planejamento de cardápio por refeição, com o detalhamento de ingredientes por porção individual, permitindo à equipe de nutrição projetar o consumo de insumos a partir do número de pessoas atendidas.
 
A ausência de um sistema centralizado dificulta o acompanhamento do estoque disponível, o controle de validade dos produtos, a emissão de alertas de reposição, a rastreabilidade das movimentações entre diferentes locais de armazenamento e a consolidação das informações ao final de cada período.
 
## 1.2 Visão Geral do Projeto
 
O projeto consiste no desenvolvimento de um Sistema de Controle de Estoque da Cozinha do IFPE Campus Belo Jardim, responsável pelo gerenciamento das entradas e saídas de alimentos e demais produtos utilizados pelo setor.
 
A plataforma permite cadastrar produtos com categoria e unidade de medida, registrar movimentações de estoque distribuídas entre múltiplos locais de armazenamento, controlar datas de validade e emitir alertas de estoque baixo e de vencimento. O sistema também oferece planejamento de cardápio por refeição, com projeção de consumo de insumos, e geração de relatórios mensais exportáveis em PDF e/ou Excel, com gráficos de consumo por período personalizável.
 
O acesso à plataforma é realizado por meio de autenticação com conta Google, integrada a um controle de acesso baseado em perfis.
 
# 2. Objetivos do Projeto
 
## 2.1 Objetivo Geral
 
Desenvolver uma plataforma web para centralizar e facilitar o controle do estoque da cozinha do IFPE Campus Belo Jardim, permitindo o acompanhamento das entradas e saídas de produtos, das quantidades disponíveis por local de armazenamento, das datas de validade, dos custos, do planejamento de cardápio, dos recebimentos provenientes da produção interna e da geração de relatórios consolidados.
 
## 2.2 Objetivos Específicos (SMART)
 
| Objetivo | Descrição |
|---|---|
| Específico | Desenvolver uma plataforma que permita autenticação via Google, cadastro de produtos, controle de estoque por local de armazenamento, controle de validade, planejamento de cardápio e geração de relatórios exportáveis. |
| Mensurável | Garantir que 100% das movimentações registradas no sistema sejam identificadas quanto ao produto, local, quantidade, tipo de movimentação, data e responsável, mantendo um histórico consultável. |
| Atingível | Entregar o produto mínimo viável organizado em oito frentes de trabalho: autenticação, produtos, estoque, produção interna, validade e alertas, cardápio, relatórios, e infraestrutura/segurança. |
| Relevante | Centralizar informações atualmente dispersas, apoiando o planejamento de cardápio, o controle de validade e a rastreabilidade dos produtos recebidos. |
| Temporal | Entregar a fundação técnica e de segurança da plataforma na primeira etapa do projeto, com as demais funcionalidades entregues em ciclos subsequentes. |
 
# 3. Justificativa do Projeto
 
A implementação do sistema proporciona maior organização e rastreabilidade das informações relacionadas aos produtos utilizados pela cozinha. Entre os principais benefícios esperados estão:
 
- **Centralização das informações**, reunindo dados sobre produtos, movimentações, valores e planejamento de cardápio em um único ambiente.
- **Controle de entradas e saídas**, com suporte a diferentes tipos de saída (consumo, perda, descarte e outros), permitindo maior precisão sobre o destino dos produtos.
- **Acompanhamento do saldo de estoque** por produto e por local de armazenamento.
- **Controle de validade**, com alertas automáticos de estoque baixo e de vencimento, priorizando itens perecíveis.
- **Planejamento de cardápio**, com projeção de consumo de insumos a partir do número de pessoas atendidas.
- **Rastreabilidade da produção interna**, identificando origem, quantidade e responsável por cada recebimento.
- **Geração de relatórios consolidados**, exportáveis em PDF e/ou Excel, com gráficos de consumo por período.
- **Apoio à tomada de decisão**, disponibilizando informações organizadas sobre consumo, estoque e planejamento futuro.
# 4. Stakeholders
 
| Stakeholder | Descrição | Interesses |
|---|---|---|
| Administrador | Perfil técnico responsável pela gestão de usuários e permissões de acesso ao sistema. | Controlar quem acessa o sistema e com qual nível de permissão. |
| Nutricionista | Responsável pelo planejamento de cardápio, projeções de consumo e acompanhamento do estoque. | Antecipar necessidades de compra e produção com base em dados consolidados. |
| Equipe da cozinha | Utiliza diariamente os produtos armazenados e realiza o registro das movimentações, com foco em uso ágil em dispositivos móveis. | Registrar entradas e saídas de forma simples e rápida. |
| Produção Interna | Setor do campus responsável por fornecer determinados alimentos à cozinha. | Ter suas entregas registradas com origem, quantidade e responsável. |
| Gestão do Campus | Utiliza informações consolidadas sobre estoque, consumo e valores para fins de planejamento. | Obter relatórios exportáveis que apoiem decisões administrativas. |
 
# 5. Escopo do Projeto
 
## 5.1 Inclusões
 
**Autenticação e Controle de Acesso**
- Autenticação exclusivamente via conta Google (OAuth2/OIDC).
- Controle de acesso baseado em perfis: `Administrador` (equipe técnica), `Nutricionista` e `Cozinha`.
**Gestão de Produtos**
- Cadastro de produtos com nome, categoria, unidade de medida e valor de referência.
- Edição de informações do produto sem perda do histórico de movimentações.
**Gestão de Estoque**
- Registro de entradas, com produto, quantidade, data, origem, valor e, opcionalmente, foto do item recebido.
- Controle por múltiplos locais de armazenamento (por exemplo, despensa e itens congelados ou refrigerados).
- Registro de saídas categorizadas por tipo (consumo, perda, descarte ou outro).
- Cálculo de saldo por produto e por local de armazenamento, com bloqueio de saldo negativo.
- Histórico completo de movimentações para fins de rastreabilidade.
- Definição de quantidade mínima de estoque por produto.
**Produção Interna**
- Registro de recebimentos com identificação do setor de origem, quantidade, data e responsável.
**Controle de Validade e Alertas**
- Registro de data de validade por entrada.
- Alerta de estoque abaixo da quantidade mínima definida.
- Alerta de vencimento, com prioridade para itens perecíveis.
**Cardápio e Projeções**
- Cadastro de cardápio por refeição, com ingredientes e quantidade definida por pessoa.
- Projeção de consumo de insumos a partir do número de pessoas estimado para cada refeição.
**Relatórios**
- Relatório mensal consolidado, contemplando entradas, saídas, saldo final, valores e produção interna.
- Exportação de relatórios em PDF e/ou Excel.
- Gráfico de consumo com seleção de período personalizável.
**Infraestrutura e Segurança**
- Aplicação containerizada, orquestrada via Docker Compose.
- Pipeline de integração contínua, contemplando lint, build, testes, geração e publicação de imagem.
- Monitoramento de vulnerabilidades em dependências, sem tolerância a vulnerabilidades críticas ou altas.
- Documentação técnica e de segurança do projeto.

## 5.2 Exclusões
 
Não fazem parte do escopo desta fase do projeto:
 
- Gestão de notas com validação e assinatura digital do nutricionista.
- Controle de fornecedores completo, incluindo processos de compras e licitações.
- Gestão financeira institucional oficial e controle fiscal.
- Controle de orçamento mensal com definição de limites.
- Automação do processo produtivo das áreas de produção interna e da agroindústria.
- Integração com sistemas administrativos institucionais do IFPE.
- Previsão automática de consumo ou demanda futura.
- Notificações por e-mail ou push para os alertas de estoque e validade (recurso desejável para evolução futura).

# 6. Principais Funcionalidades
 
## 6.1 Autenticação e Controle de Acesso
Login realizado exclusivamente via conta Google. O acesso às funcionalidades do sistema é determinado pelo perfil associado ao usuário previamente cadastrado.
 
## 6.2 Gestão de Produtos
Cadastro e manutenção dos produtos utilizados pela cozinha, com categoria, unidade de medida e valor de referência.
 
## 6.3 Gestão de Estoque
Registro de entradas e saídas tipadas, distribuídas entre diferentes locais de armazenamento, com cálculo de saldo, histórico completo e bloqueio de saldo negativo.
 
## 6.4 Produção Interna
Registro de recebimentos provenientes das áreas produtivas do campus, com identificação de origem.
 
## 6.5 Controle de Validade e Alertas
Controle de datas de validade por entrada, com emissão de alertas de estoque baixo e de vencimento, priorizando itens perecíveis.
 
## 6.6 Cardápio e Projeções
Planejamento de cardápio por refeição, com cálculo de projeção de consumo de insumos com base no número de pessoas atendidas.
 
## 6.7 Relatórios
Geração de relatórios mensais consolidados, exportáveis em PDF e/ou Excel, e visualização de gráficos de consumo por período.
 
## 6.8 Infraestrutura e Segurança
Containerização da aplicação, pipeline de integração contínua e monitoramento contínuo de vulnerabilidades em dependências.
 
# 7. Regras de Negócio
 
- O saldo de um produto, por local de armazenamento, nunca pode ficar negativo.
- Um produto não pode ser cadastrado sem unidade de medida.
- Toda saída de estoque deve indicar um tipo (consumo, perda, descarte ou outro).
- O setor de origem de um recebimento da produção interna é cadastrado dinamicamente, sem uma lista fixa predefinida.
- A quantidade mínima de estoque de cada produto é definida manualmente por um responsável.
- No planejamento de cardápio, a quantidade de cada ingrediente é definida por pessoa; a projeção de consumo resulta da multiplicação dessa quantidade pelo número de pessoas estimado.
- O acesso ao sistema exige que o usuário já esteja previamente cadastrado com um perfil associado ao seu e-mail Google.
- O perfil de Administrador é de uso técnico, destinado à equipe de desenvolvimento e infraestrutura, e não às atividades operacionais da cozinha.
# 8. Premissas e Riscos
 
Os seguintes pontos permanecem em aberto e serão detalhados ao longo do desenvolvimento, sem impedir o início da implementação das funcionalidades centrais:
 
- Lista definitiva dos locais de armazenamento além dos já identificados.
- Matriz detalhada de permissões por perfil, tela e ação.
- Política de retenção de fotos anexadas aos registros de entrada.
- Modelo de layout institucional para o relatório mensal, quando disponibilizado.
- Prazo de retenção de documentos e movimentações no sistema.
- Escopo e cronograma de implementação do controle de orçamento e do módulo de cardápio, priorizados para etapas posteriores do projeto.

# 9. Critérios de Sucesso

O sucesso do Sistema de Controle de Estoque da Cozinha do IFPE Campus Belo Jardim será avaliado com base em critérios objetivos relacionados aos objetivos, funcionalidades e regras de negócio definidos para o projeto.

| Critério | Indicador de Sucesso | Relação com o Objetivo |
|---|---|---|
| Rastreabilidade das movimentações | 100% das movimentações registradas devem possuir identificação do produto, quantidade, tipo de movimentação, data e responsável, mantendo histórico consultável. | Garantir rastreabilidade das entradas e saídas de estoque. |
| Integridade do estoque | O sistema deve impedir movimentações que resultem em saldo negativo de produto. | Manter o controle consistente das quantidades disponíveis. |
| Controle por local de armazenamento | As movimentações e os saldos devem permitir identificar o local de armazenamento relacionado ao estoque. | Permitir acompanhamento das quantidades disponíveis nos diferentes locais. |
| Controle de validade | Entradas com data de validade informada devem permanecer disponíveis para acompanhamento e geração dos alertas previstos pelo sistema. | Apoiar o controle de produtos perecíveis e reduzir o risco de vencimentos não identificados. |
| Alertas de estoque | Produtos com saldo inferior à quantidade mínima cadastrada devem ser identificados pelo sistema como estoque baixo. | Apoiar o planejamento de reposição de produtos. |
| Produção interna | Os recebimentos provenientes da produção interna devem registrar setor de origem, quantidade, data e responsável. | Garantir rastreabilidade dos alimentos produzidos internamente pelo campus. |
| Planejamento de cardápio | O sistema deve permitir cadastrar ingredientes e quantidade por pessoa e calcular a projeção de consumo com base no número estimado de pessoas atendidas. | Apoiar o planejamento das refeições e a estimativa de consumo de insumos. |
| Relatórios | O sistema deve disponibilizar relatórios consolidados contemplando as informações previstas no escopo e permitir sua exportação nos formatos definidos pelo projeto. | Centralizar informações e apoiar a tomada de decisão pela gestão. |
| Controle de acesso | O acesso às funcionalidades deve respeitar os perfis previamente definidos para Administrador, Nutricionista e Cozinha. | Garantir que cada usuário tenha acesso compatível com suas responsabilidades. |
| Segurança da aplicação | O processo de desenvolvimento e entrega não deve aceitar vulnerabilidades críticas ou altas identificadas pelos controles de segurança adotados pelo projeto. | Manter a aplicação em conformidade com os requisitos de infraestrutura e segurança. |
| Disponibilidade das funcionalidades previstas | As funcionalidades incluídas no escopo do produto mínimo viável devem estar implementadas e disponíveis para uso ao final dos ciclos planejados. | Atender ao objetivo de entrega do produto mínimo viável nas frentes definidas pelo projeto. |

O atendimento a esses critérios deverá ser verificado por meio de testes funcionais, testes automatizados, validações de segurança, demonstrações das funcionalidades e evidências registradas no processo de desenvolvimento do projeto.

# 10. Conclusão
 
O Sistema de Controle de Estoque da Cozinha do IFPE Campus Belo Jardim centraliza e digitaliza o gerenciamento dos alimentos e produtos utilizados pela cozinha, contemplando controle de estoque por local de armazenamento, planejamento de cardápio, controle de validade e geração de relatórios. A autenticação via conta Google e o controle de acesso por perfis garantem que o uso do sistema seja seguro e adequado às responsabilidades de cada usuário.
 
O desenvolvimento seguirá uma ordem de prioridade que privilegia inicialmente a autenticação, o cadastro de produtos e o controle de estoque, avançando em seguida para o controle de produção interna, validade e alertas, e por fim para o planejamento de cardápio, relatórios e controle financeiro.

# 11. Protótipo de Interface (Figma)

O esboço inicial das telas do sistema (baixa fidelidade), contemplando os perfis da plataforma, está disponível publicamente no Figma:

- [Protótipo no Figma — Gestão Refeitório (Esboço de Baixa Fidelidade)](https://www.figma.com/design/4ndEJajgHfDGwRlFqvI7so/Gest%C3%A3o-Refeit%C3%B3rio---Esbo%C3%A7o-Baixa-Fidelidade?node-id=0-1&t=lGlpIrKxmdAmCb68-1)
