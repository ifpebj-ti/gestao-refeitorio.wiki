## 1. Introdução

A modelagem de ameaças é uma etapa fundamental no desenvolvimento seguro de sistemas, pois permite identificar, analisar e mitigar vulnerabilidades desde as fases iniciais do projeto.

Neste documento foi aplicada a metodologia STRIDE, desenvolvida pela Microsoft, que classifica ameaças em seis categorias:

- **S — Spoofing:** falsificação de identidade;
- **T — Tampering:** manipulação de dados;
- **R — Repudiation:** repúdio de ações;
- **I — Information Disclosure:** divulgação indevida de informações;
- **D — Denial of Service:** negação de serviço;
- **E — Elevation of Privilege:** elevação de privilégio.

A análise considera os componentes, fluxos de dados e mecanismos de segurança do sistema **Gestão de Refeitório**, incluindo o frontend web, a API backend, a autenticação com Google, o banco PostgreSQL e a infraestrutura de entrega da aplicação.

## 2. Diagrama de Modelagem de Ameaças

A seguir, apresenta-se o diagrama com os principais componentes e fluxos de dados do sistema.

```mermaid
flowchart LR
    U[Usuários<br/>Admin, Nutricionista e Cozinha]
    G[Google OAuth/OIDC]
    F[Frontend Web<br/>Next.js]
    B[Backend API<br/>Spring Boot]
    D[(Banco de Dados<br/>PostgreSQL)]
    GH[GitHub Actions]
    R[GitHub Container Registry]
    S[Servidor de Aplicação<br/>Docker Compose]

    U -->|Acessa pelo navegador| F
    F -->|Solicita autenticação| G
    G -->|Retorna ID Token| F
    F -->|ID Token / JWT Bearer| B
    B -->|Valida ID Token| G
    B -->|Leitura e escrita| D

    GH -->|Publica imagens verificadas| R
    R -->|Download das imagens| S
    GH -->|Deploy via SSH| S

    S --> F
    S --> B
    S --> D
```

O diagrama representa as seguintes fronteiras de confiança:

- comunicação entre o navegador do usuário e a aplicação;
- comunicação entre frontend e backend;
- comunicação entre backend e Google OAuth/OIDC;
- comunicação entre backend e banco de dados;
- comunicação entre GitHub Actions, registro de imagens e servidor;
- separação entre os ambientes de desenvolvimento e produção.

## 3. Identificação dos Componentes do Sistema

A modelagem de ameaças do sistema **Gestão de Refeitório** inicia-se com a identificação dos principais elementos de sua arquitetura.

- **Usuários:** representam os perfis que utilizam o sistema. Os perfis existentes são `ADMIN`, `NUTRICIONISTA` e `COZINHA`.

- **Frontend Web:** aplicação desenvolvida com Next.js, React e TypeScript. É responsável por apresentar as telas, iniciar o login com Google, armazenar informações da sessão e enviar requisições para a API.

- **Backend API:** aplicação Spring Boot responsável pelas regras de negócio, validação dos dados, autenticação, autorização por perfil, movimentações de estoque e acesso ao banco.

- **Google OAuth/OIDC:** serviço externo utilizado para validar a identidade institucional do usuário. O frontend recebe um ID Token e o envia ao backend, que verifica sua autenticidade e audiência.

- **Banco de Dados PostgreSQL:** armazenamento persistente de usuários, produtos, locais de armazenamento, movimentações, notas e fotos anexadas.

- **Flyway:** ferramenta responsável por criar e evoluir o schema do banco por meio de migrations versionadas.

- **GitHub Actions:** plataforma utilizada para executar testes, análises de segurança, build das imagens e deploy.

- **GitHub Container Registry:** registro no qual são publicadas as imagens verificadas do frontend e backend.

- **Servidor de Aplicação:** host que executa frontend, backend e PostgreSQL utilizando Docker Compose.

- **Fluxo Request:** requisições enviadas pelo frontend para o backend, contendo JWT, parâmetros, dados de estoque e arquivos.

- **Fluxo Response:** respostas retornadas pelo backend, contendo dados do usuário, produtos, movimentações e mensagens de erro.

## 4. Análise de Ameaças — STRIDE

### 4.1. S — Spoofing (Falsificação de Identidade)

Ocorre quando um agente malicioso tenta se passar por outro usuário, serviço ou componente para obter acesso não autorizado.

| Ameaça | Componente impactado | Mitigação |
|---|---|---|
| Utilização de um ID Token falso ou emitido para outra aplicação | Google OAuth/OIDC e Backend API | Validar assinatura, audiência, emissor e expiração do ID Token |
| Acesso de usuário não cadastrado | Backend API | Emitir JWT somente para usuários previamente cadastrados e ativos |
| Criação de JWT falso | Backend API | Utilizar segredo forte, exclusivo por ambiente e armazenado fora do código-fonte |
| Uso do segredo JWT de exemplo em produção | Backend API | Impedir a inicialização da aplicação quando `JWT_SECRET` não estiver configurado |
| Roubo do JWT armazenado no navegador | Frontend Web | Migrar o token para cookie `HttpOnly`, `Secure` e `SameSite`; aplicar Content Security Policy |
| Reutilização de JWT roubado | Backend API | Reduzir a validade do token, implementar revogação e consultar o estado ativo do usuário |
| Usuário desativado continuar acessando o sistema | Backend API | Consultar o usuário no banco durante a autenticação da requisição e aceitar somente usuários ativos |
| Falsificação da identidade do servidor | Frontend Web e Backend API | Utilizar HTTPS com certificado válido e impedir acesso por conexões inseguras |

***

### 4.2. T — Tampering (Manipulação de Dados)

Envolve a alteração não autorizada de informações durante o transporte, processamento ou armazenamento.

| Ameaça | Componente impactado | Mitigação |
|---|---|---|
| Manipulação do JavaScript ou do estado do frontend | Frontend Web | Manter todas as decisões de autorização no backend e aplicar Content Security Policy |
| Alteração do perfil pelo navegador | Frontend Web | Ignorar o perfil informado pelo cliente e utilizar o perfil salvo no banco |
| Manipulação do PIN disponível no frontend | Frontend Web | Remover PINs e mecanismos de elevação de perfil implementados no cliente |
| Modificação de parâmetros de produtos e movimentações | Request | Validar DTOs, tipos, limites, IDs e regras de negócio no backend |
| Registro de saída superior ao saldo disponível | Backend API e Banco de Dados | Validar o saldo dentro de uma transação e impedir saldo negativo |
| Alteração de requisições durante o transporte | Fluxo Request | Utilizar HTTPS com TLS em todos os ambientes compartilhados |
| Manipulação da resposta do backend | Fluxo Response | Utilizar HTTPS e não tomar decisões críticas exclusivamente no frontend |
| Injeção ou modificação direta no banco | Banco PostgreSQL | Utilizar JPA, consultas parametrizadas, usuário de banco com menor privilégio e acesso por rede restrita |
| Alteração manual do schema | Banco PostgreSQL | Controlar o schema exclusivamente por migrations Flyway revisadas |
| Upload de arquivo com `Content-Type` falsificado | Backend API | Validar assinatura binária, tentar decodificar a imagem e aceitar somente JPEG ou PNG válidos |
| Substituição indevida de foto de movimentação | Backend API | Verificar autenticação, perfil e associação entre usuário e movimentação |
| Alteração de imagem de container | GitHub Container Registry | Usar tags imutáveis, restringir permissão de publicação, gerar SBOM e assinar imagens |
| Modificação maliciosa dos workflows | GitHub Actions | Proteger branches, exigir revisão e limitar permissões dos workflows |

***

### 4.3. R — Repudiation (Repúdio)

Refere-se à possibilidade de um usuário negar uma ação realizada quando não existem registros suficientes para comprovar sua autoria.

| Ameaça | Componente impactado | Mitigação |
|---|---|---|
| Usuário negar que registrou entrada ou saída | Backend API | Registrar usuário responsável, data, tipo, quantidade, produto e local |
| Administrador negar que cadastrou ou desativou um usuário | Backend API | Criar trilha de auditoria para operações administrativas |
| Usuário negar alteração na unidade de medida | Backend API | Registrar valor anterior, novo valor, responsável e timestamp |
| Falta de rastreabilidade entre requisições e logs | Backend API | Adicionar identificador único de correlação às requisições |
| Logs serem alterados ou apagados | Servidor de Aplicação | Centralizar logs, restringir acesso e definir política de retenção |
| Desenvolvedor negar mudança na esteira | GitHub Actions | Proteger branches, exigir Pull Request e preservar histórico de commits e execuções |
| Operador negar um deploy | GitHub Actions e Servidor | Utilizar GitHub Environments, aprovações e registros automáticos de deployment |
| Falta de identificação da versão implantada | Servidor de Aplicação | Registrar tag imutável da imagem e commit correspondente |

***

### 4.4. I — Information Disclosure (Divulgação de Informações)

Envolve a exposição de informações sensíveis para pessoas ou sistemas não autorizados.

| Ameaça | Componente impactado | Mitigação |
|---|---|---|
| Exposição do JWT por vulnerabilidade XSS | Frontend Web | Utilizar cookie `HttpOnly`, aplicar CSP e evitar renderização de HTML não confiável |
| Exposição de dados pessoais no navegador | Frontend Web | Armazenar somente os dados necessários e remover informações ao encerrar a sessão |
| Vazamento de JWT, ID Token ou segredo em logs | Backend API | Nunca registrar tokens, segredos ou headers de autenticação |
| Vazamento de e-mails e dados pessoais em excesso | Backend API | Aplicar minimização, mascaramento e política de retenção de logs |
| Exposição de detalhes internos em mensagens de erro | Fluxo Response | Retornar mensagens genéricas e não expor stack trace, SQL ou caminhos internos |
| Exposição da documentação completa da API | Swagger/OpenAPI | Restringir Swagger em produção por autenticação, rede ou profile |
| Vazamento por banco exposto publicamente | Banco PostgreSQL | Manter o banco em rede privada e não publicar a porta 5432 em produção |
| Acesso indevido às fotos armazenadas | Banco PostgreSQL e Backend API | Exigir autenticação, controlar autorização e criptografar backups |
| Interceptação de dados em trânsito | Request e Response | Utilizar HTTPS em todo o percurso |
| Exposição de segredos no repositório | GitHub | Utilizar GitHub Secrets, `.env` fora do versionamento e scan de segredos |
| Exposição de chaves SSH | GitHub Actions | Armazenar em Environment Secrets, restringir acesso e realizar rotação |
| Exposição de segredos em variáveis `NEXT_PUBLIC_*` | Frontend Web | Nunca armazenar segredos em variáveis públicas incluídas no bundle |

***

### 4.5. D — Denial of Service (Negação de Serviço)

São ações que tornam o sistema lento ou indisponível para usuários legítimos.

| Ameaça | Componente impactado | Mitigação |
|---|---|---|
| Grande volume de requisições à API | Backend API | Aplicar rate limiting, limites no proxy reverso e monitoramento |
| Requisições repetidas ao endpoint de login | Google OAuth/OIDC e Backend API | Limitar requisições por IP e usuário, além de registrar comportamento suspeito |
| Upload repetido de arquivos | Backend API e Banco PostgreSQL | Manter limite de 5 MB, aplicar quota e rate limiting |
| Arquivo excessivamente grande | Backend API | Rejeitar uploads acima do limite antes de processar ou persistir |
| Consultas pesadas ou sem índice | Banco PostgreSQL | Criar índices, paginar resultados e monitorar consultas lentas |
| Esgotamento de conexões do banco | Backend API e PostgreSQL | Configurar pool, timeout e limites de conexão |
| Preenchimento do disco por fotos, logs ou imagens | Servidor de Aplicação | Monitorar disco, aplicar retenção e armazenar arquivos em serviço apropriado |
| Falha do PostgreSQL | Banco PostgreSQL | Configurar health check, backup, monitoramento e procedimento de restauração |
| Imagem vulnerável derrubar o serviço | Containers | Verificar imagens com Trivy antes da publicação |
| Deploy simultâneo ou concorrente | GitHub Actions | Utilizar grupos de concorrência e cancelar execuções antigas quando seguro |
| Ataque distribuído contra os serviços expostos | Servidor de Aplicação | Utilizar firewall, proxy reverso, TLS, rate limiting e proteção de borda |

***

### 4.6. E — Elevation of Privilege (Elevação de Privilégio)

Ocorre quando um usuário obtém permissões superiores às que deveria possuir.

| Ameaça | Componente impactado | Mitigação |
|---|---|---|
| Alteração do DOM para acessar funções administrativas | Frontend Web | Realizar autorização no backend e nunca confiar no estado da interface |
| Uso do PIN mestre para simular perfil privilegiado | Frontend Web | Remover o PIN estático e qualquer alteração local de perfil |
| Usuário `COZINHA` cadastrar produtos | Backend API | Exigir `NUTRICIONISTA` por meio de `@PreAuthorize` |
| Usuário não administrador gerenciar usuários | Backend API | Exigir perfil `ADMIN` em todos os endpoints de usuários |
| Endpoint novo ser publicado sem regra de autorização | Backend API | Tornar a revisão de RBAC obrigatória e criar testes positivos e negativos |
| Cliente enviar perfil privilegiado no payload | Backend API | Utilizar o perfil persistido no banco e ignorar alegações do cliente |
| Usuário inativo manter acesso | Backend API | Consultar o estado atual do usuário em cada autenticação |
| Container comprometido obter privilégio de root | Containers | Executar frontend e backend com usuários não privilegiados |
| Workflow comprometido publicar imagem maliciosa | GitHub Actions | Aplicar menor privilégio, proteger branches e exigir revisão |
| Chave SSH do deploy permitir acesso irrestrito | Servidor de Aplicação | Usar usuário exclusivo, chave exclusiva e permissões mínimas |
| Alteração não autorizada de secrets ou environments | GitHub | Restringir administradores, exigir revisores e auditar mudanças |

***

## 5. Conclusão

A modelagem de ameaças realizada com base na metodologia STRIDE permitiu identificar os principais riscos relacionados à autenticação, autorização, manipulação de dados, armazenamento, disponibilidade e entrega contínua do sistema **Gestão de Refeitório**.

A arquitetura já possui controles importantes, como autenticação com Google, JWT assinado, validação de usuários ativos, autorização por perfil no backend, validação de DTOs, migrations Flyway, testes de integração, scans de segurança, imagens verificadas e rollback automático de aplicação.

Entretanto, foram identificados pontos que precisam ser priorizados:

- remover o PIN mestre do frontend;
- retirar o JWT do `localStorage`;
- eliminar o segredo JWT padrão;
- parametrizar CORS e URLs por ambiente;
- utilizar HTTPS e proxy reverso;
- reforçar a validação dos arquivos enviados;
- implementar rate limiting;
- criar trilha de auditoria persistente;
- automatizar backup e testar restauração;
- adotar migrations compatíveis com rollback;
- assinar imagens e gerar SBOM.

A modelagem deverá ser atualizada sempre que houver mudanças relevantes na arquitetura, nos fluxos de autenticação, nos perfis de acesso, no modelo de dados, nos tipos de arquivos aceitos ou na infraestrutura de implantação.