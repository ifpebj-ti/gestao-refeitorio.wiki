# Manual de Uso do Sistema de Gestão de Refeitório

Este documento é o guia oficial de operação do **Sistema de Gestão de Refeitório do IFPE Campus Belo Jardim**. Ele apresenta a descrição detalhada das telas, funcionalidades, regras de negócio e fluxos de trabalho de cada perfil de acesso.

---

## Sumário

1. [Visão Geral e Controle de Acesso (RBAC)](#1-visão-geral-e-controle-de-acesso-rbac)
2. [Autenticação e Acesso ao Sistema](#2-autenticação-e-acesso-ao-sistema)
3. [Área do Perfil Cozinha](#3-área-do-perfil-cozinha)
   - 3.1. [Registro de Consumo Diário](#31-registro-de-consumo-diário)
   - 3.2. [Central de Alertas Operacionais](#32-central-de-alertas-operacionais)
4. [Área do Perfil Nutricionista](#4-área-do-perfil-nutricionista)
   - 4.1. [Conferência de Consumo Diário](#41-conferência-de-consumo-diário)
   - 4.2. [Entradas e Estoque Geral](#42-entradas-e-estoque-geral)
     - 4.2.1. [Seção de Inventário e Estoque Atual](#421-seção-de-inventário-e-estoque-atual)
     - 4.2.2. [Cadastro de Novo Insumo](#422-cadastro-de-novo-insumo)
     - 4.2.3. [Seção de Registrar Entrada de Mercadorias](#423-seção-de-registrar-entrada-de-mercadorias)
     - 4.2.4. [Seção de Histórico de Auditoria e Movimentações](#424-seção-de-histórico-de-auditoria-e-movimentações)
   - 4.3. [Planejamento de Cardápio Semanal](#43-planejamento-de-cardápio-semanal)
   - 4.4. [TV da Cozinha e Painel Operacional](#44-tv-da-cozinha-e-painel-operacional)
   - 4.5. [Relatórios e Indicadores Gerenciais](#45-relatórios-e-indicadores-gerenciais)
   - 4.6. [Central de Alertas Completa](#46-central-de-alertas-completa)
5. [Área do Perfil Administrador (Gestão de Usuários)](#5-área-do-perfil-administrador-gestão-de-usuários)
6. [Boas Práticas e Resolução de Problemas](#6-boas-práticas-e-resolução-de-problemas)
7. [Limitações Conhecidas](#7-limitações-conhecidas)

---

## 1. Visão Geral e Controle de Acesso (RBAC)

O sistema opera com controle de acesso baseado em funções (Role-Based Access Control - RBAC). As permissões são validadas automaticamente na autenticação e a interface adapta o menu lateral de navegação conforme o perfil autorizado:

| Perfil | Finalidade Principal | Telas e Recursos Acessíveis |
| :--- | :--- | :--- |
| **Cozinha** | Lançamento operacional do preparo das refeições e acompanhamento de alertas de suprimento. | - Registro de Consumo Diário (`/consumo`)<br>- Central de Alertas (`/alertas`) |
| **Nutricionista** | Gestão completa de estoque, entradas, auditoria, planejamento de cardápio, monitoramento da TV, relatórios e alertas. | - Conferência de Consumo Diário (`/consumo`)<br>- Entradas & Estoque (`/estoque`): Inventário, Novo Insumo, Registro de Entrada e Auditoria<br>- Cardápio Semanal (`/cardapio`)<br>- TV da Cozinha (`/cardapio-tv`) e Mural Público (`/tv`)<br>- Relatórios & Indicadores (`/relatorios`)<br>- Central de Alertas (`/alertas`) |
| **Administrador** | Controle de contas institucionais, concessão de perfis e ativação/desativação de operadores. | - Gestão de Usuários (`/usuarios`) |

---

## 2. Autenticação e Acesso ao Sistema

A tela inicial de acesso reúne a validação de segurança e o login unificado via Google Workspace.

<img src="https://github.com/user-attachments/assets/bcd2914d-6d68-43ad-85d5-b31e3474a557" alt="Tela de Login" width="800" />

### 2.1. Como Acessar
1. Acesse o endereço web do sistema no navegador.
2. Na página inicial, clique no botão oficial **Fazer login com o Google**.
3. Selecione a sua conta Google institucional cadastrada no sistema.
4. Após a validação das credenciais:
   - Usuários com perfil **Cozinha** ou **Nutricionista** são direcionados automaticamente para a tela de **Consumo Diário** (`/consumo`).
   - Usuários com perfil **Administrador** são direcionados para a tela de **Gestão de Usuários** (`/usuarios`).

### 2.2. Regras de Segurança
- Caso o e-mail Google selecionado não esteja previamente cadastrado no banco de dados ou esteja inativo, o sistema bloqueará o acesso exibindo o aviso: *"E-mail não autorizado ou inativo no sistema"*.
- Para trocar de conta ou sair da estação com segurança, utilize o botão **Encerrar Sessão** localizado no rodapé do menu lateral.

---

## 3. Área do Perfil Cozinha

O operador da cozinha conta com uma interface otimizada para tablets, computadores ou telas táteis da área de produção de refeições.

### 3.1. Registro de Consumo Diário

Esta tela permite que os cozinheiros e auxiliares registrem com rapidez e precisão a saída real de mercadorias utilizadas no preparo de cada refeição (Café da Manhã, Almoço e Jantar), com atualização imediata do estoque central.

<img src="https://github.com/user-attachments/assets/2c647720-c5d5-46b7-b549-8ec81490c145" alt="Tela de Consumo diário" width="800" />

#### Componentes da Tela:

1. **Identificador de Data:** No perfil Cozinha, a data é fixada no dia letivo corrente (ex.: `07/10/2026 (Quarta)`), garantindo que os lançamentos ocorram na data correta do serviço escolar.
2. **Seletor de Refeição:** Botões de seleção rápida no topo para **Café**, **Almoço** e **Jantar**. O sistema posiciona automaticamente no turno condizente com o horário de acesso.
3. **Barra de Busca e Filtro de Estoque:**
   - Campo *"Buscar insumo na lista (ex: Açúcar, Alho, Frango, Sal)..."* para localização instantânea do alimento.
   - Caixa de seleção *"Ocultar sem estoque"* para remover da tela os itens com saldo zerado, encurtando a visualização.
4. **Tabela de Lançamento de Insumos:**
   - **Especificação do Insumo:** Nome oficial do alimento acompanhado do indicador de status:
     - Ponto verde com texto *"Disponível: X [Unidade]"* para produtos com saldo em estoque.
     - Ponto vermelho com texto *"Sem estoque (0 [Unidade])"* para produtos esgotados.
   - **Unidade (UND):** Menu suspenso (dropdown) que permite escolher a unidade de medida utilizada na pesagem (ex.: converter de `Kg` para `g`, ou de `Lt` para `ml`), realizando a conversão automática na baixa.
   - **Quantidade Utilizada:** Controle numérico composto por botão de diminuir (`-`), campo central para digitação direta do valor numérico e botão de aumentar (`+`).
   - **Botão Limpar Linha:** Botão com ícone `X` para zerar rapidamente o lançamento de um insumo específico preenchido por engano.

<img src="https://github.com/user-attachments/assets/d6469e2a-f1a4-4895-aec4-9c1e2fb48bd6" alt="Tabela de Lançamento de Insumos" width="800" />

5. **Campo de Observações:** Espaço no rodapé para apontar eventuais sobras, reposições extraordinárias ou ocorrências do turno de preparo.
6. **Barra Flutuante de Confirmação (Rodapé):**
   - Barra fixa no rodapé que acompanha a rolagem da página.
   - Apresenta o contador dinâmico de itens preenchidos e a refeição ativa (ex.: `3 insumos • Jantar`).
   - Botão **Limpar** para zerar todos os campos da tela de uma só vez.
   - Botão verde **Registrar Consumo** para envio da baixa.

  <img src="https://github.com/user-attachments/assets/8db21fbf-2755-48d5-aad2-49cde98a5c7e" alt="Barra Flutuante de Confirmação" width="800" />

---

#### Passo a Passo para Baixa de Insumos:

1. **Confirmar a Refeição:** Verifique no cabeçalho se a refeição correta está selecionada (**Café**, **Almoço** ou **Jantar**).
2. **Localizar o Insumo:** Digite o nome do alimento na barra de busca ou marque a caixa *"Ocultar sem estoque"*.
3. **Definir a Unidade de Medida:** Na coluna *Unidade (UND)*, selecione no menu suspenso a unidade correspondente caso tenha pesado em fração diferente (ex.: selecionar `g` para gramas).
4. **Informar a Quantidade:** Utilize os botões `+` e `-` ou digite a quantidade diretamente no campo numérico central. Caso o valor ultrapasse o saldo disponível, o sistema emitirá um aviso em amarelo (*"Excede saldo"*).
5. **Repetir para os Demais Ingredientes:** Preencha os valores de todos os insumos utilizados no turno. A barra inferior atualizará o contador de itens automaticamente.
6. **Inserir Observações (se necessário):** Registre sobras ou notas no campo de texto ao final da lista.
7. **Confirmar o Registro:** Na barra flutuante inferior, clique no botão **Registrar Consumo**. O sistema validará as quantidades, efetuará a baixa no estoque central e gravará os dados para conferência da nutrição.

---

### 3.2. Central de Alertas Operacionais

A equipe da cozinha tem acesso a esta tela para verificar o estado dos mantimentos e antecipar necessidades de reposição junto à despensa ou à nutrição.

<img src="https://github.com/user-attachments/assets/16cbba6e-a153-4862-8489-543efab9e17f" alt="Tela de central de alertas" width="800" />

#### Funcionalidades da Tela:
1. **Cartões de Resumo:**
   - **Estoque Zerado:** Ingredientes esgotados no estoque.
   - **Estoque Baixo:** Alimentos abaixo da margem mínima de segurança.
   - **Validade Crítica / Atenção:** Produtos perecíveis com vencimento nos próximos dias ou vencidos.
2. **Filtros e Pesquisa:** Possibilidade de filtrar por tipo de alerta e por categoria (Grãos, Proteínas, Hortifrúti, etc.).
3. **Cartões Detalhados de Alerta:** Indicam o nome do produto, localização física (Despensa ou Câmara de Congelados), saldo atual, quantidade mínima recomendada e dias restantes de validade.

---

## 4. Área do Perfil Nutricionista

O nutricionista tem acesso ao conjunto completo de funcionalidades de gestão técnica, administrativa e operacional do refeitório.

### 4.1. Conferência de Consumo Diário

Ao acessar a tela `/consumo`, o perfil Nutricionista visualiza a ferramenta em modo de **Auditoria e Acompanhamento de Consumo**.

<img src="https://github.com/user-attachments/assets/aeaad654-77ec-4af3-9485-16c22596f0c9" alt="Tela de Conferenciaa de consumo diário" width="800" />

#### Diferenciais em Relação ao Perfil Cozinha:
- **Navegação Livre por Datas:** Campo de calendário interativo no canto superior direito para auditar qualquer data escolar anterior ou futura.
- **Painel de Evidência Consumida:**
  - Quando a cozinha já tiver lançado o preparo daquela refeição, o sistema apresenta a tabela com: Nome do Insumo, Categoria, Unidade Utilizada, Quantidade Efetivamente Consumida, Saldo Remanescente pós-preparo, Horário exato do lançamento e Observações da equipe.
  - Caso a cozinha ainda não tenha realizado o lançamento, a tela apresenta o aviso informativo: *"Nenhum consumo registrado pela Cozinha para esta refeição nesta data"*.

---

### 4.2. Entradas e Estoque Geral

A tela de estoque (`/estoque`) centraliza a governança física e fiscal de todos os insumos do campus, organizada em três abas principais e um modal de cadastro:

<img src="https://github.com/user-attachments/assets/658de81f-7abb-4715-8bc4-4f4d9d8219ac" alt="Tela de Consumo diário" width="800" />

#### 4.2.1. Seção de Inventário e Estoque Atual (Aba 1)
- **Filtro por Categorias:** Botões rápidos para segmentar a visualização: *Todos*, *Grãos & Cereais*, *Proteínas & Frios*, *Hortifrúti*, *Laticínios* e *Especificações & Condimentos*.
- **Busca Textual:** Filtro instantâneo por nome ou código do alimento.
- **Tabela de Inventário:**
  - **Insumo e Categoria:** Descrição e classificação do item.
  - **Saldo Atual:** Quantidade física atualizada em tempo real.
  - **Estoque Mínimo:** Nível mínimo de segurança configurado para o item.
  - **Valor de Referência:** Preço unitário cadastrado para fins orçamentários.
  - **Ações:** 
    - **Editar:** Abre o modal de ajuste de unidade de medida, quantidade mínima, controle de validade e preço de referência.
    - **Excluir:** Abre o modal de exclusão (permitida estritamente para itens sem movimentação histórica e com saldo zerado).

<img src="https://github.com/user-attachments/assets/ec0b76a5-78a7-447d-9e98-8bc1751fc167" alt="Tela de Consumo diário" width="800" />

---

#### 4.2.2. Cadastro de Novo Insumo (Botão "+ Novo Insumo")
Ao clicar no botão verde **Novo Insumo** localizado no canto superior direito da página de estoque, abre-se o modal de cadastro.

<img src="https://github.com/user-attachments/assets/4697ce7b-5b02-4a12-96a5-dd3bc93ac389" alt="Tela de Consumo diário" width="800" />


##### Campos do Formulário:
1. **Nome do Insumo:** Descrição oficial do alimento (obrigatório).
2. **Categoria:** Seleção da família alimentar correspondente.
3. **Unidade de Medida:** Seleção da sigla padrão (`Kg`, `g`, `Lt`, `ml`, `Und`, `Pct`, `Cx`, `Maço`, `Lata`) ou opção para cadastrar unidade personalizada.
4. **Valor de Referência (R$):** Valor unitário de compra. Pode ser marcado com a opção *"Sem preço de referência"* caso não haja custo fixo associado.
5. **Lançamento de Entrada Inicial (Opcional):** Permite já criar o insumo abastecendo o saldo inicial em uma única etapa, informando:
   - Quantidade recebida.
   - Fornecedor ou origem (Fornecedor Externo, Agroindústria IFPE, Agropecuária IFPE, Produção Interna).
   - Data de validade do primeiro lote. (opcional)

---

#### 4.2.3. Seção de Registrar Entrada de Mercadorias (Aba 2)
Esta aba é destinada ao registro formal de novas cargas e remessas entregues no refeitório.

<img src="https://github.com/user-attachments/assets/145b9e8d-687e-427a-9e94-a5025a2ed158" alt="Tela de Consumo diário" width="800" />

##### Passo a Passo para Registrar uma Entrada:
1. Clique na aba **Registrar Entrada**.
2. No campo **Insumo / Mercadoria**, digite o nome do produto. O sistema exibe um menu de autocompletar com os itens do catálogo. Clique sobre o produto desejado.
3. Informe a **Quantidade Recebida**. A unidade de medida do produto é identificada automaticamente.
4. Selecione a **Origem / Fornecedor** (Fornecedor Externo com razão social, ou setores internos do campus como Agroindústria ou Fazenda Escola).
5. Preencha a **Data de Validade** e o **Número do Lote** (quando aplicável).
6. **Anexo de Comprovante / Foto:**
   - Clique em **Tirar Foto** (para acionar a câmera do dispositivo móvel) ou **Anexar Arquivo** para carregar fotos da mercadoria, do lote ou da nota fiscal de entrega.
7. Clique no botão **Confirmar Entrada de Mercadoria**. O saldo é incrementado e o registro passa a constar na auditoria.

---

#### 4.2.4. Seção de Histórico de Auditoria e Movimentações (Aba 3)
A aba **Histórico de Auditoria** consolida o extrato temporal de todas as entradas de estoque e baixas de consumo executadas no sistema.

<img src="https://github.com/user-attachments/assets/18452640-3554-450e-bfe3-847ac32ae89e" alt="tela de auditoria e historico" width="800" />

##### Recursos de Auditoria:
- **Classificação Visual:** Entradas sinalizadas com setas verdes e saídas com setas de consumo.
- **Rastreabilidade:** Exibe a data exata do registro, nome do insumo, quantidade movimentada, origem/destino e o nome do operador responsável.
- **Visualização de Evidência:** Ao clicar no ícone de visualização em uma linha de entrada, abre-se o modal detalhado contendo os dados do fornecedor, lote, validade e a fotografia original da mercadoria anexada no ato do recebimento.

<img src="https://github.com/user-attachments/assets/7d17c18d-43ec-49e5-8b7a-50f824dee9ca" alt="Tela de entrada" width="800" />

---

### 4.3. Planejamento de Cardápio Semanal

Acessada pelo menu **Cardápio Semanal** (`/cardapio`), esta tela permite ao nutricionista redigir, ajustar e publicar a grade de alimentação dos dias letivos com sincronização automática para a cozinha e para os murais.

<img src="https://github.com/user-attachments/assets/b86065a5-0b0f-4bf1-93f2-0ae4f2723204" alt="Tela de " width="800" />

#### Ações Principais do Cabeçalho

- **Salvar Alterações:** Grava os dados na API central e sincroniza imediatamente com a TV da Cozinha e com a tela de Consumo Diário.
- **Limpar Grade:** Remove os lançamentos atuais para permitir a elaboração de uma nova grade alimentar.

#### Navegação e Seleção de Período

- **Data de Referência:** Campo de calendário para navegar entre diferentes semanas letivas.
- **Botão Hoje:** Retorna o foco do planejamento imediatamente para a data e semana corrente.
- **Abas Semanais (Segunda a Sexta):** Botões horizontais com a data de cada dia útil (ex.: 05/10, 06/10, 07/10) e indicador destacado no dia vigente (**HOJE**).

#### Estrutura das Refeições Diárias

Cada dia da semana possui blocos independentes para **Café da Manhã**, **Almoço** e **Jantar**, contendo:

- **Horário:** Campo editável para o período de atendimento do turno (ex.: `07:00 às 08:30` ou `11:30 às 13:30`).
- **Pessoas:** Quantidade estimada de comensais esperados para o turno.

#### Cardápio e Preparos (Campo Aberto Livre)

A área de edição principal funciona como um bloco de notas em texto livre, permitindo colar ou digitar o cardápio sem necessidade de preencher formulários rígidos ou adicionar linhas manualmente.

##### Padrão Recomendado de Escrita:
Para que o sistema identifique os ingredientes e exiba os quantitativos de forma correta na TV e no balanço de consumo, insira a quantidade entre parênteses ao final do item:

```text
- Batata doce (20 kg)
- Isca de frango cozida (7,5 kg)
- Mungunzá (1 kg)
- Pão francês (40 und) - ofertar margarina
- Biscoito Cream Cracker
- Café/ACHOCOLATADO
```
##### Sincronização em Tempo Real:
Assim que o nutricionista clica em Salvar Alterações:

- O mural público da TV (/tv) atualiza os pratos e porções automaticamente sem recarregar a tela.
- Através da TV elas vão visualizar os aliemntos usados e quanitdades e dar baixa no sistema, registrando o consumo.

---

### 4.4. TV da Cozinha e Painel Operacional

O sistema dispõe de duas ferramentas integradas para a comunicação visual na cozinha: o painel de controle (`/cardapio-tv`) e o mural público de tela cheia (`/tv`).

<img src="https://github.com/user-attachments/assets/4cf99d02-a653-4645-b0ad-502012240dd4" alt="Tela de crdapio da tv" width="800" />

#### 4.4.1. Painel de Controle da TV (`/cardapio-tv`)
- Exibe o status da transmissão e a identificação automática da refeição vigente de acordo com a hora do dia.
- Permite copiar o link público com um clique (*Copiar Link*).
- Apresenta um botão direto para *Abrir Modo Mural (Tela Cheia)*.

#### 4.4.2. Mural Operacional de Exibição Pública (`/tv`)
Projetado para rodar em Smart TVs, monitores industriais ou tablets fixados na área de manipulação da cozinha.

<img src="https://github.com/user-attachments/assets/d1f537f4-6ce3-44e2-9506-3f3e3073188d" alt="Tela da TV" width="800" />

##### Características Técnicas do Modo Mural:
- **Rota Pública Imune a Logout:** Não requer login permanente do operador. Se o nutricionista encerrar a sessão em outro computador, a tela da TV continua ativa sem ser redirecionada para a tela de login.
- **Atualização Automática em Tempo Real:** Consulta periodicamente a API central e atualiza os pratos e porções automaticamente sem necessidade de recarregar a página manualmente.
- **Transição Automática de Turnos:**
  - Até 10:00: exibe o Café da Manhã. (ajustável pelo nutricionista)
  - Das 10:00 às 14:30: exibe o Almoço.
  - Após 14:30: exibe o Jantar.
- **Design de Alta Legibilidade:** Tipografia ampliada, identificação de comensais, badges de quantidade por item e layout que se ajusta à resolução sem gerar barras de rolagem.

---

### 4.5. Relatórios e Indicadores Gerenciais

A tela de relatórios (`/relatorios`) fornece suporte à tomada de decisões com gráficos dinâmicos, métricas financeiras e exportação documental.

<img src="https://github.com/user-attachments/assets/aa527971-f9ef-4634-93c3-1ae9d518d66e" alt="Tela de relatorios" width="800" />

<img src="https://github.com/user-attachments/assets/6380fbbd-484a-41d5-a54c-ad2fbef638e4" alt="Tela de relatorios " width="800" />

#### Recursos e Métricas:
1. **Filtro de Período Temporal:**
   - **Mensal:** Seletor de mês/ano com botões de navegação rápida.
   - **Anual:** Consolidação dos 12 meses do ano selecionado.
   - **Personalizado:** Intervalo livre selecionando data inicial e data final.
2. **Painel de Indicadores Principais (KPIs):**
   - **Valor Total de Entradas (R$):** Montante investido em compras de alimentos no período.
   - **Consumo Total (Kg / Litros):** Volume agregado de insumos expedidos para consumo.
   - **Diversidade de Itens:** Quantidade de alimentos diferentes utilizados.
   - **Projeção de Custos:** Estimativa de despesa para o fechamento do período.
3. **Distribuição por Categoria de Alimento:** Gráfico visual em anel (donut) e barras indicando a porcentagem do orçamento alocada em Proteínas, Grãos, Hortifrúti, Laticínios e Condimentos.
4. **Curva de Consumo Diário:** Histórico dia a dia de movimentação de alimentos para análise de picos de utilização.
5. **Ranking de Insumos de Maior Impacto:** Relação dos principais alimentos por custo financeiro.
6. **Exportação de Relatórios:**
   - Botão **Exportar PDF:** Gera documento diagramado para prestação de contas e arquivo institucional.
   - Botão **Exportar Excel:** Gera planilha estruturada para cruzamento contábil e auditoria financeira.

---

### 4.6. Central de Alertas Completa

A tela `/alertas` atua como o painel preventivo contra perdas de alimentos e desabastecimento.

<img src="https://github.com/user-attachments/assets/42c4a6c6-34b4-4525-88b8-1a02769d6c8f" alt="Tela de alertas" width="800" />

#### Categorias de Notificação:
- **Estoque Zerado:** Alimentos com quantidade igual a zero, exigindo reposição imediata.
- **Estoque Baixo:** Saldo atual inferior à quantidade mínima estipulada pela regra técnica da categoria.
- **Validade Crítica:** Alimentos perecíveis com vencimento previsto para os próximos 3 dias.
- **Validade em Atenção:** Alimentos com vencimento previsto entre 4 e 7 dias.
- **Produto Vencido:** Itens cuja data de validade já expirou, exigindo descarte formal e baixa por perda.

O menu lateral exibe um selo vermelho com a contagem total de alertas pendentes, mantendo a equipe permanentemente informada.

---

## 5. Área do Perfil Administrador (Gestão de Usuários)

Acessada pela rota `/usuarios`, esta tela é exclusiva para administradores de tecnologia e coordenação do campus.

<img src="https://github.com/user-attachments/assets/874f55f8-6f48-4b56-b0f9-f20ed041922a" alt="Tela de admin" width="800" />

### Funcionalidades do Administrador:
1. **Cadastro de Usuário:** Formulário para vincular o e-mail Google institucional do servidor, definindo nome completo e perfil atribuído (*COZINHA*, *NUTRICIONISTA* ou *ADMIN*).

<img src="https://github.com/user-attachments/assets/cd68b29b-e9e4-4c02-bd6d-6aeacdf200f6" alt="Tela de alertas" width="800" />

2. **Edição de Perfil:** Alteração de cargos e responsabilidades de operadores existentes.

<img src="https://github.com/user-attachments/assets/9725f9aa-64bd-4307-aed9-dc2662b0c6a5" alt="Tela de alertas" width="800" />

3. **Desativação de Acesso:** Desativação de contas de servidores transferidos ou desligados sem perda do histórico de movimentações anteriores realizadas por eles.

<img src="https://github.com/user-attachments/assets/a747f062-7b19-459c-be51-7e15bedf395f" alt="Tela de alertas" width="800" />

---

## 6. Boas Práticas e Resolução de Problemas

### 6.1. Como Evitar Discrepâncias de Estoque
- **Consistência de Lançamentos:** Realize o registro de consumo no mesmo turno em que a refeição for servida, preferencialmente antes do encerramento do expediente da cozinha.
- **Padronização de Unidades:** Sempre verifique a unidade de medida do produto no momento da entrada para evitar confusão entre gramas e quilogramas ou mililitros e litros.
- **Evidências Fotográficas:** No recebimento de cargas de fornecedores externos, priorize fotografar a etiqueta do lote com a data de validade legível.

### 6.2. Perguntas Frequentes

1. **A TV da Cozinha parou de exibir o cardápio após o logout da nutricionista em outro computador. O que fazer?**
   - A rota `/tv` é pública e independente. Certifique-se de que a Smart TV está apontando diretamente para o endereço `http://.../tv`. O mural foi projetado para nunca ser redirecionado para a tela de login.

2. **O sistema não permitiu excluir um insumo no inventário. Por quê?**
   - Para garantir a conformidade e a integridade da auditoria, insumos que já possuem histórico de entrada ou de consumo registrado no banco de dados não podem ser excluídos. Nesses casos, mantenha o insumo com saldo zerado ou atualize sua descrição.

3. **Um cozinheiro não consegue acessar o sistema com o Google. O que verificar?**
   - Verifique com o Administrador na tela de Gestão de Usuários se o e-mail exato do usuário foi cadastrado com o perfil `COZINHA` e se o status da conta consta como `Ativo`.

4. **Como funciona o registro em fins de semana?**
   - Por se tratar de um refeitório escolar com atendimento regular em dias úteis, ao selecionar datas em finais de semana, o sistema ajusta o foco operacional para o dia letivo subsequente (Segunda-feira) ou para a Sexta-feira imediatamente anterior.

## 7. Limitações Conhecidas

- **Dependência de conexão com a internet:** o sistema exige conexão ativa com o servidor para consultar estoque, registrar entradas/saídas, salvar cardápios e sincronizar as telas de TV. Não há modo offline completo.
- **Login com Google vs. Login Local:** o login institucional com Google depende de credenciais OAuth válidas e de o e-mail já estar previamente cadastrado e ativo por um administrador. Contas locais dependem do recebimento da senha gerada automaticamente por e-mail.
- **Restrições por perfil (RBAC):**
  - **Cozinha:** não pode cadastrar/editar insumos, registrar entradas, gerenciar notas, emitir relatórios ou editar o cardápio semanal; também não pode lançar consumo fora do dia útil corrente (em fins de semana, o sistema posiciona na segunda-feira letiva).
  - **Nutricionista:** não acessa a tela de gestão de usuários nem configurações administrativas.
  - **Admin:** focado em gestão de usuários e auditoria; não opera telas de estoque, consumo, notas ou relatórios.
- **Contas anonimizadas:** por conformidade com a LGPD, contas anonimizadas não podem ser reativadas (o botão de reativação é ocultado e a API rejeita com `409 Conflict`).
- **Exclusão de insumos:** insumos que já possuem saldo positivo ou histórico de movimentações não podem ser excluídos, preservando a integridade da auditoria.
- **Limites de consulta e anexos:** consultas de relatórios respeitam janela máxima de período (até 366 dias) e anexos de notas/fotos seguem limites de formato e tamanho definidos pelo sistema.
- **Telas de TV (`/tv` e `/tv/refeitorio`):** dependem do suporte do navegador ao modo tela cheia (`F11` / Fullscreen API) e atualizam automaticamente conforme o horário do dia (Café até 10:00, Almoço até 14:30, Jantar após 14:30). Em fins de semana, exibem o cardápio de referência de segunda-feira.
- **Sugestões de fornecedores:** o autocomplete de fornecedores na tela de Estoque combina remetentes cadastrados no backend, histórico de movimentações e cache local do navegador (`localStorage`).

---
*Documentação técnica homologada para o repositório oficial do IFPE Campus Belo Jardim.*