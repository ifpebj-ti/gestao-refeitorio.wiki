# Mapeamento de Ameaças da Cadeia de Suprimentos

> Documento atualizado de modelagem de ameaças do **Sistema de Gestão de Refeitório — IFPE Campus Belo Jardim**.
> Cobre a cadeia completa: do commit do desenvolvedor até a aplicação em execução na OCI.

---

## 1. Identificação

| Item | Descrição |
| :--- | :--- |
| **Sistema** | Sistema de Gestão de Refeitório — IFPE Campus Belo Jardim |
| **Frontend** | Next.js 16 · React 19 · TypeScript (imagem `node:26-alpine`) |
| **Backend** | Spring Boot 4 · Java 21 · Spring Security + JWT · login Google OAuth2 (imagem `eclipse-temurin:21-jre-alpine`) |
| **Banco de dados** | PostgreSQL 16 (imagem `postgres:16-alpine`) com migrações Flyway |
| **Repositório e CI/CD** | GitHub · GitHub Actions · GitHub Container Registry (GHCR) · Release Please |
| **Hospedagem** | VM Compute na Oracle Cloud (OCI) · Docker Compose · Nginx com TLS Let's Encrypt |
| **Épico relacionado** | #20 — E8: Infraestrutura, DevSecOps e Documentação |
| **Metodologia** | STRIDE · OWASP Top 10 CI/CD Security Risks · SLSA 1.0 · NIST SSDF (SP 800-218) |
| **Data da análise** | 16/10/2026 |

---

## 2. Escopo e metodologia

**Escopo.** A análise cobre as quatro fases da cadeia de suprimentos de software e o ambiente de execução:

1. **Origem (Source):** estações dos desenvolvedores e repositório no GitHub.
2. **Dependências:** pacotes npm e Maven, imagens base do Docker Hub e GitHub Actions de terceiros.
3. **Build (CI):** runners do GitHub Actions e gates de qualidade e segurança.
4. **Distribuição e implantação:** imagens no GHCR e deploy na VM da OCI.
5. **Runtime:** Nginx, containers da aplicação, banco de dados e backup.

**Fontes de evidência.**

- Código do repositório: [`pipeline.yml`](https://github.com/ifpebj-ti/gestao-refeitorio/blob/main/.github/workflows/pipeline.yml), [`backend/Dockerfile`](https://github.com/ifpebj-ti/gestao-refeitorio/blob/main/backend/Dockerfile), [`frontend/Dockerfile`](https://github.com/ifpebj-ti/gestao-refeitorio/blob/main/frontend/Dockerfile), [`docker-compose.prod.yml`](https://github.com/ifpebj-ti/gestao-refeitorio/blob/main/docker-compose.prod.yml), [`SecurityConfig.java`](https://github.com/ifpebj-ti/gestao-refeitorio/blob/main/backend/src/main/java/br/ifpe/gestaorefeitorio/security/SecurityConfig.java), [`application.yml`](https://github.com/ifpebj-ti/gestao-refeitorio/blob/main/backend/src/main/resources/application.yml), [`deploy-remote.sh`](https://github.com/ifpebj-ti/gestao-refeitorio/blob/main/scripts/deploy-remote.sh) e [`.trivyignore.yaml`](https://github.com/ifpebj-ti/gestao-refeitorio/blob/main/.trivyignore.yaml).
- Evidências da configuração do GitHub: branch protection, environment `production` e 2FA.
- Evidências da configuração da OCI: Security List da VCN, Nginx, permissões do `.env` e política de backup.

**Método.** Para cada fase, identificamos os ativos e as fronteiras de confiança. Em seguida, classificamos as ameaças pelo STRIDE e as relacionamos ao OWASP Top 10 CI/CD e aos vetores do SLSA.

---

## 3. Mapa da cadeia de suprimentos

As arestas marcadas com **TB** atravessam uma fronteira de confiança (ver seção 6).

```mermaid
flowchart LR
    subgraph ORIGEM["1. Origem"]
        DEV["Desenvolvedor<br/>estação local + 2FA"]
        SCM["Repositório GitHub<br/>main protegida<br/>PR + 1 aprovação"]
    end

    subgraph DEPS["2. Dependências"]
        NPM["Registro npm"]
        MVN["Maven Central"]
        DH["Docker Hub<br/>node / temurin / postgres"]
        ACT["Actions de terceiros<br/>fixadas por SHA"]
    end

    subgraph BUILD["3. Build - GitHub Actions"]
        RUN["Runner efêmero<br/>contents: read"]
        GATES["Gates<br/>lint · tsc · npm audit<br/>mvn verify · Semgrep<br/>Dependency Review · Trivy · CodeQL"]
        SEC["Secrets de deploy<br/>environment production<br/>aprovação manual"]
    end

    subgraph DIST["4. Distribuição"]
        GHCR["GHCR<br/>imagens sha-commit<br/>promoção sem rebuild"]
    end

    subgraph OCI["5. Implantação e runtime - VM OCI"]
        SSH["SSH :22<br/>restrito ao IP da administradora"]
        NGINX["Nginx<br/>TLS · HSTS · headers · rate limit"]
        FRONT["Frontend Next.js<br/>usuário node · limite de recursos"]
        BACK["Backend Spring<br/>usuário app · limite de recursos<br/>Swagger desligado em prod"]
        DB["PostgreSQL<br/>volume db_data<br/>sem porta no host"]
        ENV[".env chmod 600"]
        BKP["Backup OCI<br/>política Silver"]
    end

    USERS["Usuários na Internet<br/>Nutricionista · Cozinha · Admin"]

    DEV -- "TB1: push / PR" --> SCM
    SCM -- "gatilho PR / push" --> RUN
    NPM -- "TB2" --> RUN
    MVN -- "TB2" --> RUN
    DH -- "TB2" --> RUN
    ACT -- "TB2" --> RUN
    RUN --> GATES
    GATES -- "TB3: push da imagem" --> GHCR
    GATES -.-> SEC
    SEC -- "TB4: deploy via SSH" --> SSH
    GHCR -- "TB4: compose pull" --> BACK
    GHCR -- "TB4: compose pull" --> FRONT
    USERS -- "TB5: HTTPS 443" --> NGINX
    NGINX --> FRONT
    NGINX --> BACK
    ENV -.-> BACK
    BACK -- "TB6" --> DB
    DB -.-> BKP
```

---

## 4. Ativos

| Ativo | Onde fica | Por que importa |
| :--- | :--- | :--- |
| Código-fonte e configuração | Repositório GitHub | Define o comportamento da aplicação e da esteira de CI/CD. |
| Workflow de CI/CD | `.github/workflows/pipeline.yml` | Controla build, gates de segurança, publicação e deploy. |
| Dependências | npm, Maven Central, Docker Hub, GitHub Marketplace | Código de terceiros executado no build e empacotado nas imagens. |
| Imagens de container | GHCR (`ghcr.io/ifpebj-ti/gestao-refeitorio-*`) | São exatamente o que roda em produção. |
| Segredos do CI/CD | Environment `production` no GitHub | `PRODUCTION_SSH_KEY`, `PRODUCTION_HOST`, `PRODUCTION_USER`, `PRODUCTION_SSH_KNOWN_HOSTS` dão acesso à VM. |
| Segredos de runtime | `.env` em `/opt/gestao-refeitorio` | `JWT_SECRET`, credenciais do banco, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `APP_URL_FRONTEND`. |
| Dados de negócio | Volume `db_data` (PostgreSQL) | Estoque, movimentações, fotos de recebimento, cardápios, usuários e perfis. |
| Infraestrutura | VM na OCI, VCN, Nginx | Disponibilidade do sistema para a cozinha do campus. |

---

## 5. Atores

| Ator | Tipo | Papel na cadeia |
| :--- | :--- | :--- |
| Desenvolvedores / mantenedores | Humano | Escrevem código, revisam PRs e aprovam deploys. |
| Administradora da VM | Humano | Opera a VM na OCI, o Nginx e o `.env`. |
| Nutricionista, Cozinha, Admin | Humano | Usuários finais da aplicação, com perfis distintos (RBAC). |
| Atacante externo | Humano | Tenta explorar a cadeia ou a aplicação pela internet. |
| GitHub Actions Runner | Sistema | Executa build, testes, scanners, publicação e deploy. |
| Dependabot, CodeQL, Release Please | Sistema | Atualizam dependências, analisam o código e geram releases. |
| Google Identity (OAuth2) | Sistema externo | Autentica os usuários antes da emissão do JWT. |

---

## 6. Fronteiras de confiança

| ID | Fronteira | O que atravessa | Controles na fronteira |
| :---: | :--- | :--- | :--- |
| **TB1** | Estação do desenvolvedor → Repositório GitHub | Commits e pull requests | 2FA, branch `main` protegida, PR obrigatório com 1 aprovação, checks obrigatórios |
| **TB2** | Registros públicos e Actions de terceiros → Runner | Pacotes npm e Maven, imagens base, Actions | `package-lock` + `npm ci`, Dependency Review, `npm audit`, Trivy, Actions fixadas por SHA, Dependabot |
| **TB3** | Runner → GHCR | Imagens do frontend e do backend | Publicação só após todos os gates, tag `sha-<commit>`, promoção sem rebuild |
| **TB4** | GitHub (CI/CD) → VM na OCI | Deploy via SSH, arquivos Compose, pull das imagens | Environment `production` com aprovação manual e *prevent self-review*, SSH restrito por IP, `known_hosts` fixado |
| **TB5** | Internet → Nginx | Requisições dos usuários e de terceiros | TLS, HSTS, security headers, rate limit, autenticação JWT no backend |
| **TB6** | Backend → Banco de dados | Consultas SQL | Rede interna do Docker, PostgreSQL sem porta publicada no host, credenciais no `.env` |

---

## 7. Controles de segurança existentes por fase

| Fase | Controle | Evidência |
| :--- | :--- | :--- |
| Origem | Branch `main` protegida, PR obrigatório, 1 aprovação, checks bloqueantes | Configuração do repositório no GitHub |
| Origem | 2FA na conta da mantenedora | Configuração da conta no GitHub |
| Dependências | Instalação reproduzível com `package-lock.json` e `npm ci` | `pipeline.yml` (job `frontend`) |
| Dependências | `npm audit --audit-level=critical` | `pipeline.yml` (job `frontend`) |
| Dependências | Dependency Review em PRs com `fail-on-severity: high` | `pipeline.yml` (job `security`) |
| Dependências | Dependabot para npm, Maven, Docker e GitHub Actions | `.github/dependabot.yml` |
| Dependências | Actions fixadas por hash SHA | `pipeline.yml` |
| Build | Token com permissão mínima (`contents: read`) | `pipeline.yml` |
| Build | Testes de unidade, integração (Testcontainers) e RBAC com `mvn clean verify` | `pipeline.yml` (job `backend`) |
| Build | SAST com Semgrep (`p/default`) | `pipeline.yml` (job `security`) |
| Build | CodeQL (Default Setup) | Configuração do repositório |
| Build | Trivy: segredos e misconfig no repositório; CVEs HIGH/CRITICAL nas imagens | `pipeline.yml` (job `images`) |
| Build | Imagens multi-stage executando sem root (`app` e `node`) | Dockerfiles |
| Distribuição | Push no GHCR só depois de todos os gates; tag `sha-<commit>` | `pipeline.yml` (job `images`) |
| Distribuição | Promoção de release sem rebuild (`imagetools create`) | `pipeline.yml` (job `publish-release`) |
| Implantação | Environment `production` com aprovação manual e *prevent self-review* | Configuração do environment no GitHub |
| Implantação | Deploy com health check e rollback automático | `scripts/deploy-remote.sh` |
| Implantação | Porta 22 liberada apenas para o IP da administradora (/32) | Security List da VCN na OCI |
| Implantação | `.env` com permissão `600`, dono `ubuntu` | VM na OCI |
| Runtime | TLS Let's Encrypt, HSTS, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, CSP, `Referrer-Policy` | Nginx na VM |
| Runtime | Rate limit no Nginx (zonas separadas para API e frontend, HTTP 429 comprovado) | Nginx na VM |
| Runtime | Autenticação obrigatória em todos os endpoints, exceto login e health check | `SecurityConfig.java` (issue #222) |
| Runtime | Swagger e OpenAPI desligados em produção | `application-prod.yml` (issue #222) |
| Runtime | Limites de CPU e memória por container | `docker-compose.prod.yml` (issue #223) |
| Runtime | RBAC com `@PreAuthorize` e verificação de usuário ativo a cada requisição | Controllers e `JwtAuthFilter.java` |
| Runtime | Backup automático do boot volume (política Silver) | Console da OCI |

---

## 8. Matriz de ameaças

**Severidade:** Crítico · Alto · Médio · Baixo
**Status:** ✅ Mitigado · ⚠️ Mitigado parcialmente · 🔎 A verificar

| ID | Fase | Ameaça | Classificação | Ativo / Fronteira | Impacto provável | Severidade | Controles implementados | Status |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :--- | :---: |
| **A01** | Origem | Commit malicioso ou merge na `main` sem revisão | Tampering · CICD-SEC-01 · SLSA A | Código-fonte, branch `main` · **TB1** | Backdoor ou alteração de regra de estoque chega à produção pelo fluxo oficial de deploy. | Alto | Branch protection: PR obrigatório, 1 aprovação, checks obrigatórios, push direto bloqueado. | ✅ |
| **A02** | Origem | Sequestro de conta de desenvolvedor (phishing ou token pessoal vazado) | Spoofing · CICD-SEC-02 · SLSA B | Contas GitHub, repositório · **TB1** | Código malicioso entra com identidade legítima; a conta sequestrada pode aprovar PRs de outros membros. | Alto | 2FA confirmado na conta da mantenedora; revisão por par obrigatória. | ⚠️ |
| **A03** | Dependências | Pacote malicioso, sequestrado ou com typosquatting no npm ou no Maven Central | Tampering · CICD-SEC-03 · SLSA E | Runner de build, imagens finais · **TB2** | Script de instalação executa no runner e o código malicioso é empacotado na imagem que vai para a OCI (efeito cascata). | Crítico | `package-lock` + `npm ci`, `npm audit`, Dependency Review (high), Semgrep, Trivy nas imagens, Dependabot. | ✅ |
| **A04** | Dependências | Imagem base ou ferramenta de terceiros comprometida (Docker Hub, Actions, imagem do Semgrep, ESLint via `npx`) | Tampering · CICD-SEC-08 · SLSA E | Imagens Docker, runner · **TB2** | Código adulterado roda no build ou dentro do container de produção. | Alto | Actions fixadas por SHA; versões de ferramentas fixadas; Trivy nas imagens; Dependabot para Docker. Imagens base ainda referenciadas por tag. | ⚠️ |
| **A05** | Dependências | Vulnerabilidade conhecida aceita no artefato (exceções no `.trivyignore.yaml`, CVEs sem correção ignoradas, `npm audit` só bloqueia críticas) | Tampering · CICD-SEC-03 | Imagem do frontend · **TB2 / TB3** | CVE conhecida chega à produção se a exceção não for revisada no prazo. | Médio | Exceções documentadas com justificativa e data de expiração (30/10/2026); `--show-suppressed` no log; varredura semanal agendada. | ⚠️ |
| **A06** | Build | Poisoned Pipeline Execution: PR altera o workflow ou scripts de build para exfiltrar segredos | Tampering / Info Disclosure · CICD-SEC-04 / CICD-SEC-06 · SLSA B | Segredos `PRODUCTION_SSH_KEY`, `HOST`, `USER` · **TB2 → TB4** | Com a chave SSH roubada, o atacante assume o controle da VM de produção. | Crítico | Token de PR com `contents: read`; segredos só no environment `production` (somente `main`, aprovação manual, *prevent self-review*); PRs exigem revisão antes do merge. | ✅ |
| **A07** | Distribuição | Adulteração ou substituição de imagem no GHCR | Tampering · CICD-SEC-09 · SLSA G | Imagens no GHCR · **TB3 / TB4** | A VM executa uma imagem que nunca passou pelos gates de segurança. | Alto | Publicação só após os gates; tag `sha-<commit>`; promoção sem rebuild; deploy usa versão explícita, nunca `latest`. Sem assinatura criptográfica. | ⚠️ |
| **A08** | Implantação | Deploy não autorizado ou acidental em produção | Spoofing / Elevation of Privilege · CICD-SEC-05 | VM na OCI, disponibilidade · **TB4** | Versão não homologada em produção, causando instabilidade ou perda de dados. | Alto | Deploy só após release; environment `production` com aprovação manual; health check com rollback automático. | ✅ |
| **A09** | Implantação | Acesso indevido ao SSH da VM (força bruta ou chave vazada) | Spoofing / Elevation of Privilege · CICD-SEC-07 | Sistema operacional da VM · **TB4** | Controle total da máquina de produção, dos containers e dos dados. | Crítico | Porta 22 liberada apenas para o IP da administradora (/32) na Security List; autenticação por chave; `known_hosts` fixado no deploy. | ✅ |
| **A10** | Implantação | Leitura do `.env` por outro usuário ou processo da VM | Information Disclosure · CICD-SEC-06 | `.env` (JWT, banco, Google secret) · **TB4 / TB6** | Forja de JWT com qualquer perfil e acesso total ao banco de dados. | Crítico | `.env` com permissão `600`, dono `ubuntu`; segredos fora da imagem (injetados em runtime pelo Compose); Trivy procura segredos no repositório. | ✅ |
| **A11** | Implantação | Aplicação sobe com o segredo JWT padrão do `application.yml` se a variável `JWT_SECRET` faltar | Spoofing / Elevation of Privilege · CWE-1188 | Autenticação do backend · **TB5** | Qualquer pessoa que leia o repositório consegue forjar um token válido de ADMIN. | Crítico | `JWT_SECRET` definido no `.env` de produção. O valor padrão continua existindo no código como fallback. | ⚠️ |
| **A12** | Runtime | Contorno do Nginx por acesso direto às portas 8080 e 3000 da VM | Tampering / Information Disclosure / DoS · CICD-SEC-07 | Backend e frontend · **TB5** | Requisições sem TLS, sem rate limit e sem security headers; token JWT trafega em texto puro. | Alto | O Compose publica as portas em todas as interfaces. A proteção depende da Security List da OCI não liberar 8080/3000. | 🔎 |
| **A13** | Runtime | Exposição de dados de estoque e da documentação da API a usuários anônimos (`GET /api/produtos`, Swagger) | Information Disclosure · CWE-200 | API do backend, catálogo de insumos · **TB5** | Inventário da cozinha e rotas internas da API mapeáveis sem login. | Médio | `GET /api/produtos/**` exige autenticação (401 para anônimos); Swagger e OpenAPI desligados em produção; testes de integração cobrindo o 401. **Corrigido na issue #222.** | ✅ |
| **A14** | Runtime | Negação de serviço por flood HTTP ou esgotamento de CPU/memória da VM | Denial of Service | Nginx, containers, VM · **TB5** | O refeitório fica sem sistema para registrar consumo e recebimento de insumos. | Alto | Rate limit no Nginx (HTTP 429 comprovado); limites de CPU e memória por container (backend, frontend e banco); `restart: unless-stopped`. **Corrigido na issue #223.** | ✅ |
| **A15** | Runtime | XSS, clickjacking ou MIME sniffing para roubar a sessão do usuário | Tampering / Information Disclosure · OWASP A03 | Navegador do usuário, token JWT · **TB5** | Roubo do token de nutricionista ou administrador. | Alto | CSP, `X-Frame-Options: DENY`, `nosniff`, HSTS e `Referrer-Policy` no Nginx; React escapa conteúdo por padrão. O token fica no `localStorage`, acessível por script se houver XSS. | ✅ |
| **A16** | Runtime | Elevação de privilégio entre perfis (Cozinha acessando funções de Nutricionista ou Admin) | Elevation of Privilege · OWASP A01 | Endpoints de usuários, relatórios, produtos · **TB5** | Acesso a dados gerenciais e cadastro indevido de usuários. | Alto | `@PreAuthorize` por endpoint; perfil lido do banco a cada requisição; usuário desativado perde acesso na hora; testes de RBAC no CI. | ✅ |
| **A17** | Runtime | Upload de arquivo malicioso com `Content-Type` forjado nas fotos de movimentação | Tampering / DoS · OWASP A04 | Banco de dados, navegador de quem visualiza · **TB5 / TB6** | Armazenamento de conteúdo não-imagem; consumo de espaço no banco. | Baixo | Só aceita `image/jpeg` e `image/png`; limite de 5 MB; arquivo salvo no banco, nunca no disco; `nosniff` impede o navegador de reinterpretar o tipo. O tipo vem do cabeçalho enviado pelo cliente. | ⚠️ |
| **A18** | Runtime | Perda ou corrupção dos dados do PostgreSQL | Denial of Service | Volume `db_data` · **TB6** | Perda do histórico de estoque, cardápios e auditoria. | Crítico | Backup automático do boot volume com a política Silver da OCI (retenção semanal, mensal e anual). | ✅ |
| **A19** | Runtime | Ausência de trilha de auditoria protegida (repúdio de ações) | Repudiation · CICD-SEC-10 | Logs da aplicação e do Nginx · **TB4 / TB5** | Após uma invasão, os logs locais podem ser apagados e a perícia fica sem dados. | Médio | Cada movimentação registra o usuário responsável; logs de login e de movimentação no backend. Os logs ficam só na VM. | ⚠️ |

---

## 9. Correções aplicadas nesta análise

| Issue | Ameaça | Problema | Correção | Arquivos alterados |
| :---: | :---: | :--- | :--- | :--- |
| **#222** | A13 | `GET /api/produtos/**`, Swagger e OpenAPI estavam liberados com `permitAll()`. Qualquer pessoa na internet via o estoque e o mapa da API. | Endpoints de produtos passaram a exigir autenticação (401 para anônimos). Swagger e OpenAPI ficam desligados no profile `prod`. Testes de integração novos cobrem o 401. | `SecurityConfig.java`, `application.yml`, `application-prod.yml`, `ProdutoControllerIntegrationTest.java` |
| **#223** | A14 | Containers sem limite de recursos. Um pico de uso podia esgotar a memória da VM e derrubar todos os serviços. | Limites e reservas de CPU e memória para backend (1 CPU / 512 MB), frontend (0,5 CPU / 256 MB) e banco (1 CPU / 512 MB). | `docker-compose.prod.yml` |

---

## 10. Recomendações

| ID | Recomendação | Ameaças | Prioridade | Área |
| :---: | :--- | :---: | :---: | :--- |
| **R01** | Publicar as portas do backend e do frontend só em `127.0.0.1` no `docker-compose.prod.yml` (`"127.0.0.1:8080:8080"` e `"127.0.0.1:3000:3000"`) e confirmar que a Security List da OCI libera apenas 80, 443 e 22 restrita. | A12 | Alta | Infraestrutura |
| **R02** | Remover o valor padrão de `JWT_SECRET` do profile de produção, para a aplicação falhar na inicialização se a variável não existir. | A11 | Alta | Backend / Segurança |
| **R03** | Revisar as exceções do `.trivyignore.yaml` antes de 30/10/2026: atualizar a imagem base do frontend e remover as exceções que já tiverem correção. | A05 | Alta | DevSecOps |
| **R04** | Exigir 2FA de todos os membros na organização `ifpebj-ti` do GitHub. | A02 | Alta | DevSecOps |
| **R05** | Fixar as imagens base por digest (`@sha256:`) nos Dockerfiles, no Compose (`postgres`) e na imagem do Semgrep do pipeline. O Dependabot continua propondo as atualizações. | A04 | Média | DevSecOps |
| **R06** | Assinar as imagens com cosign no pipeline e verificar a assinatura antes do `compose pull`. Gerar SBOM e atestado de proveniência (SLSA nível 2+). | A03, A07 | Média | DevSecOps |
| **R07** | Criar backup lógico do PostgreSQL (`pg_dump` agendado) com cópia fora da VM (OCI Object Storage) e testar a restauração periodicamente. O backup do boot volume não garante consistência do banco. | A18 | Média | Infraestrutura / Banco de Dados |
| **R08** | Enviar os logs do backend e do Nginx para um destino externo à VM (por exemplo, OCI Logging) com retenção definida. | A19 | Média | Infraestrutura |
| **R09** | Validar a assinatura binária (*magic bytes*) das imagens enviadas, em vez de confiar só no `Content-Type` do cliente. | A17 | Baixa | Backend |
| **R10** | Avaliar migrar o token do `localStorage` para cookie `HttpOnly` + `SameSite`, reduzindo o impacto de um eventual XSS. | A15 | Baixa | Frontend / Backend |
| **R11** | Usar `persist-credentials: false` também no checkout do job `deploy-production`. | A06 | Baixa | DevSecOps |

---

## 11. Efeito cascata

Um ataque à cadeia de suprimentos raramente atinge a produção de forma direta. Ele entra num ponto anterior e usa a própria automação para chegar ao servidor, como nos casos SolarWinds e Codecov.

**Como seria sem controles:**

```text
Pacote malicioso num PR (A03)
  → executa no runner durante o npm ci / mvn
  → é empacotado na imagem
  → imagem "oficial" publicada no GHCR (A07)
  → VM baixa e executa a imagem como confiável
  → malware lê o .env e exfiltra o banco (A10)
```

**Onde a nossa esteira interrompe a cadeia:**

| Etapa | Controle | Efeito |
| :--- | :--- | :--- |
| Pull request | Dependency Review | Bloqueia dependências com vulnerabilidade alta ou crítica. |
| Build | Semgrep e CodeQL | Detectam padrões de código inseguro ou malicioso. |
| Build | Trivy | Bloqueia imagens com CVEs HIGH/CRITICAL e segredos no repositório. |
| Merge | Revisão obrigatória por outro membro | Impede que uma única pessoa (ou conta sequestrada) leve código à `main`. |
| Deploy | Environment `production` com aprovação manual | Impede deploy automático sem validação humana. |
| Runtime | SSH restrito, `.env` 600, Nginx, limites de recursos | Reduz o alcance de um atacante que chegue à VM ou à aplicação. |

---

## 12. Histórico de revisões

| Data | Descrição |
| :--- | :--- |
| 16/10/2026 | Versão inicial: mapa da cadeia, 19 ameaças, controles existentes, correções das issues #222 e #223 e recomendações. |
