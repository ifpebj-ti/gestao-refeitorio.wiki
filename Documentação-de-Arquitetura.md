# 1. Visão Geral
 
A aplicação é composta por três componentes principais: frontend, backend e banco de dados, orquestrados por meio de contêineres Docker.
 
```mermaid
graph TB
    User["Usuário (navegador/tablet)"] -->|HTTPS| FE["Frontend<br/>Next.js + TypeScript + Tailwind"]
    FE -->|REST/JSON, Bearer Token| BE["Backend<br/>Spring Boot 3 / Java 21"]
    BE -->|JDBC| DB[("PostgreSQL 16")]
    BE -->|Flyway| DB
    User -->|Login| Google["Google OAuth2 / OIDC"]
    Google -->|id_token| FE
    FE -->|id_token| BE
    BE -.->|Verificação de assinatura do token| Google
```
 
# 2. Autenticação
 
A autenticação do sistema é realizada por meio de conta Google (OAuth2/OIDC). O backend permanece responsável por emitir e validar seu próprio token de sessão para as chamadas subsequentes de API — o Google resolve exclusivamente a etapa de verificação de identidade.
 
```mermaid
sequenceDiagram
    participant U as Usuário
    participant FE as Frontend (Next.js)
    participant G as Google OAuth2
    participant BE as Backend (Spring Boot)
    participant DB as PostgreSQL
 
    U->>FE: Autentica-se com sua conta Google
    FE->>G: Redireciona para consentimento OAuth2
    G-->>FE: Retorna id_token (JWT do Google)
    FE->>BE: POST /api/auth/google { id_token }
    BE->>G: Valida assinatura e expiração do id_token
    BE->>DB: Consulta usuário pelo e-mail do token
    alt E-mail não cadastrado
        BE-->>FE: 403 - usuário não autorizado
    else E-mail cadastrado
        BE->>BE: Gera token de sessão da aplicação (JWT próprio)
        BE-->>FE: 200 { token, perfil }
        FE->>FE: Armazena o token e ajusta as rotas visíveis conforme o perfil
    end
```
 
O controle de acesso é aplicado por meio de perfis (`Administrador`, `Nutricionista`, `Cozinha`), validados no backend em cada endpoint sensível, independentemente do que é exibido na interface.
 
# 3. Estrutura em Camadas do Backend
 
O backend segue uma organização em camadas, com responsabilidades bem definidas:
 
```
backend/src/main/java/br/ifpe/estoquecozinha/
├── model/          # Entidades de domínio e enumerações
├── repository/     # Interfaces de acesso a dados
├── service/        # Regras de negócio (interfaces e implementações)
├── controller/     # Endpoints REST
├── dto/            # Objetos de transferência de dados
├── security/       # Autenticação, autorização e emissão de tokens
├── job/            # Processos agendados (ex.: verificação de validade)
└── exception/      # Tratamento de exceções
```
 
Controllers não implementam regra de negócio: recebem e validam requisições, delegam à camada de serviço e retornam respostas por meio de DTOs. A camada de serviço concentra as regras de negócio e é acessada por meio de interfaces, favorecendo baixo acoplamento e testabilidade. Entidades de domínio nunca são expostas diretamente pelos endpoints da API.
 
# 4. Modelo de Dados
 
```mermaid
erDiagram
    USUARIO {
        uuid id PK
        string email
        string nome
        enum perfil "ADMINISTRADOR, NUTRICIONISTA, COZINHA"
        boolean ativo
    }
    PRODUTO {
        uuid id PK
        string nome
        string categoria
        string unidade_medida
        decimal valor_referencia
        int quantidade_minima
    }
    LOCAL_ARMAZENAMENTO {
        uuid id PK
        string nome "ex.: Despensa, Congelados"
    }
    MOVIMENTACAO {
        uuid id PK
        uuid produto_id FK
        uuid local_id FK
        uuid usuario_id FK
        enum tipo "ENTRADA, SAIDA"
        enum tipo_saida "CONSUMO, PERDA, DESCARTE, OUTRO"
        int quantidade
        date data
        date data_validade
        string foto_url
        string origem
    }
    PRODUCAO_INTERNA {
        uuid id PK
        uuid movimentacao_id FK
        string setor_origem
        uuid responsavel_id FK
    }
    CARDAPIO {
        uuid id PK
        string refeicao
        date data
        int pessoas_estimadas
    }
    ITEM_CARDAPIO {
        uuid id PK
        uuid cardapio_id FK
        uuid produto_id FK
        decimal quantidade_por_pessoa
    }
 
    USUARIO ||--o{ MOVIMENTACAO : registra
    PRODUTO ||--o{ MOVIMENTACAO : possui
    LOCAL_ARMAZENAMENTO ||--o{ MOVIMENTACAO : localiza
    MOVIMENTACAO ||--o| PRODUCAO_INTERNA : "origem interna"
    CARDAPIO ||--o{ ITEM_CARDAPIO : contém
    PRODUTO ||--o{ ITEM_CARDAPIO : usado_em
```
 
**Considerações de modelagem:**
 
- O campo `tipo_saida` é obrigatório apenas para movimentações do tipo `SAIDA`, permanecendo nulo em `ENTRADA`.
- O saldo de um produto é calculado a partir do histórico de movimentações por produto e local de armazenamento, e não armazenado como um valor persistido isoladamente — garantindo consistência entre o saldo apresentado e o histórico real.
- A projeção de consumo do cardápio é obtida em tempo de leitura, multiplicando a quantidade por pessoa pelo número de pessoas estimado, sem necessidade de uma tabela dedicada.
- O modelo não contempla, nesta fase, uma entidade de Nota vinculada à produção interna, por essa funcionalidade estar fora do escopo atual do projeto.

# 5. Implantação
 
A aplicação é orquestrada por meio de três serviços — frontend, backend e banco de dados — com migrações de schema gerenciadas via Flyway na inicialização do backend. Ambientes de desenvolvimento e produção utilizam configurações de orquestração distintas, com variáveis sensíveis geridas exclusivamente por meio de variáveis de ambiente.
 
# 6. Decisões Técnicas
 
| Decisão | Justificativa |
|---|---|
| Autenticação via Google, com sessão própria via token da aplicação | Atende ao requisito de autenticação corporativa, mantendo controle total do backend sobre a emissão e validação de tokens de sessão. |
| PostgreSQL com migrações versionadas (Flyway) | Garante rastreabilidade e consistência das alterações de schema ao longo da evolução do modelo de dados. |
| Saldo calculado a partir do histórico de movimentações | Evita inconsistência entre um valor de saldo armazenado isoladamente e o histórico real de movimentações, sustentando a regra de saldo não negativo. |
| Projeção de consumo calculada em tempo de leitura | Simplicidade adequada ao nível atual de complexidade da regra; passível de revisão caso a regra de projeção evolua. |
 
# 7. Considerações para Evolução Futura
 
- Definição da lista completa de locais de armazenamento pode requerer atributos adicionais na entidade `Local de Armazenamento`.
- Caso a gestão de notas com validação do nutricionista volte ao escopo do projeto, o modelo de dados precisará incorporar uma entidade correspondente, relacionada à produção interna.
- A Modelagem de Ameaças e o Guia de Boas Práticas de Desenvolvimento Seguro complementam este documento com o detalhamento de riscos de segurança e das práticas adotadas para mitigá-las.