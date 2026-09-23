## Introdução

Este documento descreve o processo completo para configurar, construir, executar e operar o sistema **Gestão de Refeitório** utilizando Docker e Docker Compose.

A aplicação é composta por três serviços principais:

- frontend desenvolvido com Next.js;
- backend desenvolvido com Spring Boot e Java 21;
- banco de dados PostgreSQL 16.

O projeto também possui configurações específicas para desenvolvimento local, desenvolvimento remoto e produção.

> Nesta versão, a integração com provedor externo de autenticação não faz parte do escopo. O sistema deve permanecer em ambiente controlado até que o mecanismo definitivo de login seja implementado e validado.

## 📦 Pré-requisitos

Antes de iniciar, verifique se as seguintes ferramentas estão instaladas:

- [Git](https://git-scm.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) ou Docker Engine
- [Docker Compose](https://docs.docker.com/compose/)

Verifique a instalação:

```bash
git --version
docker version
docker compose version
```

No Windows, o Docker Desktop deve estar com o status `Engine running`.

## 📁 Estrutura de Pastas Esperada

```text
gestao-refeitorio/
├── .github/
│   └── workflows/
│       ├── ci.yml
│       ├── deploy-dev.yml
│       ├── release.yml
│       └── security.yml
│
├── backend/
│   ├── src/
│   ├── Dockerfile
│   └── pom.xml
│
├── frontend/
│   ├── app/
│   ├── public/
│   ├── Dockerfile
│   ├── package.json
│   └── package-lock.json
│
├── scripts/
│   └── deploy-remote.sh
│
├── .env.example
├── docker-compose.yml
├── docker-compose.override.yml
├── docker-compose.dev.yml
└── docker-compose.prod.yml
```

## 🌐 Dockerfile do Frontend

O frontend utiliza build em múltiplas etapas. A primeira etapa instala as dependências e gera o build de produção. A segunda executa a aplicação com um usuário não privilegiado.

Arquivo `frontend/Dockerfile`:

```dockerfile
FROM node:26-alpine AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM node:26-alpine

WORKDIR /app

COPY --chown=node:node --from=build /app ./

USER node

EXPOSE 3000

CMD ["npm", "start"]
```

### Funcionamento

1. utiliza uma imagem Node baseada em Alpine;
2. copia primeiro os arquivos de dependência;
3. executa `npm ci` usando o lockfile;
4. copia o código-fonte;
5. gera o build de produção;
6. copia o resultado para a imagem final;
7. executa a aplicação com o usuário `node`;
8. publica internamente a porta 3000.

Construção manual:

```bash
docker build -t gestao-refeitorio-frontend:local frontend
```

Execução manual:

```bash
docker run --rm -p 3000:3000 \
  -e NEXT_PUBLIC_API_URL=http://localhost:8080/api \
  gestao-refeitorio-frontend:local
```

## ⚙️ Dockerfile do Backend

O backend também utiliza build em múltiplas etapas. A compilação é executada com Java 21 e Maven. A imagem final contém apenas o runtime necessário para executar a aplicação.

Arquivo `backend/Dockerfile`:

```dockerfile
FROM maven:3.9.11-eclipse-temurin-21-alpine AS build

WORKDIR /app

COPY pom.xml .

RUN mvn -B dependency:go-offline

COPY src ./src

RUN mvn -B package -DskipTests

FROM eclipse-temurin:21-jre-alpine

RUN addgroup -S app && adduser -S -G app app

WORKDIR /app

COPY --chown=app:app --from=build /app/target/*.jar app.jar

USER app

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Funcionamento

1. utiliza Maven e Java 21 para compilação;
2. baixa as dependências antes de copiar o código;
3. compila e empacota a aplicação;
4. utiliza uma imagem JRE reduzida para execução;
5. cria um usuário não privilegiado;
6. copia somente o arquivo JAR;
7. publica internamente a porta 8080.

Construção manual:

```bash
docker build -t gestao-refeitorio-backend:local backend
```

## 🔑 Variáveis de Ambiente

Antes de executar o Docker Compose, crie um arquivo `.env` na raiz do projeto.

Utilize o `.env.example` como modelo:

```bash
cp .env.example .env
```

No PowerShell:

```powershell
Copy-Item .env.example .env
```

Exemplo:

```dotenv
# Banco de dados
DB_NAME=estoque_cozinha
DB_USER=postgres
DB_PASSWORD=troque-esta-senha

# Backend
JWT_SECRET=gere-um-segredo-aleatorio-com-alta-entropia

# Frontend
NEXT_PUBLIC_API_URL=http://localhost:8080/api
```

## ✅ Variáveis de Ambiente Necessárias

| Variável | Descrição |
|---|---|
| `DB_NAME` | Nome do banco PostgreSQL |
| `DB_USER` | Usuário do PostgreSQL |
| `DB_PASSWORD` | Senha do PostgreSQL |
| `JWT_SECRET` | Segredo reservado para assinatura de tokens |
| `NEXT_PUBLIC_API_URL` | Endereço utilizado pelo frontend para acessar a API |
| `IMAGE_TAG` | Tag das imagens utilizadas em deploy remoto |

### Regras de Segurança

- não versionar o arquivo `.env`;
- não utilizar senhas de exemplo em produção;
- utilizar credenciais diferentes para cada ambiente;
- não armazenar segredos em variáveis `NEXT_PUBLIC_*`;
- restringir as permissões do arquivo `.env` no servidor;
- não publicar o conteúdo do `.env` em issues ou Pull Requests;
- realizar rotação periódica dos segredos.

No servidor Linux:

```bash
chmod 600 .env
```

## ⚙️ Configuração Base do Docker Compose

O arquivo `docker-compose.yml` define os três serviços principais:

```yaml
services:
  db:
    image: postgres:16-alpine
    env_file:
      - .env
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
      interval: 5s
      timeout: 5s
      retries: 5

  backend:
    build: ./backend
    env_file:
      - .env
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
      JWT_SECRET: ${JWT_SECRET}
    depends_on:
      db:
        condition: service_healthy

  frontend:
    build: ./frontend
    env_file:
      - .env
    environment:
      NEXT_PUBLIC_API_URL: ${NEXT_PUBLIC_API_URL}
    depends_on:
      - backend

volumes:
  db_data:
```

### Funcionamento dos Serviços

- `db`: executa o PostgreSQL e armazena os dados no volume `db_data`;
- `backend`: aguarda o banco ficar saudável antes de iniciar;
- `frontend`: inicia depois do backend;
- `db_data`: preserva o banco mesmo após os containers serem removidos.

## ⚙️ Configuração para Desenvolvimento Local

O arquivo `docker-compose.override.yml` é carregado automaticamente quando o comando `docker compose up` é executado sem informar arquivos com `-f`.

```yaml
services:
  db:
    ports:
      - "5432:5432"

  backend:
    ports:
      - "8080:8080"

  frontend:
    ports:
      - "3000:3000"
```

Esse arquivo publica as portas para acesso pela máquina local.

| Serviço | Porta |
|---|---|
| PostgreSQL | `5432` |
| Backend | `8080` |
| Frontend | `3000` |

## ⚙️ Configuração para Desenvolvimento Remoto

O arquivo `docker-compose.dev.yml` utiliza imagens publicadas no GitHub Container Registry.

```yaml
services:
  db:
    restart: unless-stopped

  backend:
    image: ghcr.io/ifpebj-ti/gestao-refeitorio-backend:${IMAGE_TAG:-dev}
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev

  frontend:
    image: ghcr.io/ifpebj-ti/gestao-refeitorio-frontend:${IMAGE_TAG:-dev}
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production
```

As imagens de desenvolvimento recebem as tags:

```text
dev
dev-<12 primeiros caracteres do commit>
```

O deploy automático utiliza a tag imutável `dev-<sha>`.

## ⚙️ Configuração para Produção

O arquivo `docker-compose.prod.yml` utiliza uma tag obrigatória para impedir deploy acidental sem uma versão definida.

```yaml
services:
  db:
    image: postgres:16-alpine
    env_file:
      - .env
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
      interval: 5s
      timeout: 5s
      retries: 5

  backend:
    image: ghcr.io/ifpebj-ti/gestao-refeitorio-backend:${IMAGE_TAG:?IMAGE_TAG deve ser definido}
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod

  frontend:
    image: ghcr.io/ifpebj-ti/gestao-refeitorio-frontend:${IMAGE_TAG:?IMAGE_TAG deve ser definido}
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      NODE_ENV: production

volumes:
  db_data:
```

Em produção:

- `IMAGE_TAG` deve ser informada;
- os containers reiniciam automaticamente;
- o backend utiliza o profile `prod`;
- o frontend utiliza `NODE_ENV=production`;
- o volume do PostgreSQL é persistente;
- devem ser utilizadas tags imutáveis.

> O ambiente não deve ser disponibilizado publicamente enquanto o mecanismo definitivo de autenticação não estiver implementado.

## 🚀 Executando o Projeto em Desenvolvimento

Com o `.env` configurado, execute:

```bash
docker compose --env-file .env up --build
```

Em segundo plano:

```bash
docker compose --env-file .env up -d --build
```

Verifique o estado:

```bash
docker compose ps
```

Acompanhe os logs:

```bash
docker compose logs -f
```

Para parar:

```bash
docker compose down
```

Para parar e remover o volume do banco local:

```bash
docker compose down -v
```

> O comando com `-v` apaga os dados do PostgreSQL. Utilize somente quando desejar reinicializar completamente o banco local.

## 🚀 Executando o Ambiente Remoto de Desenvolvimento

Defina a tag:

```bash
export IMAGE_TAG=dev-<sha-do-commit>
```

Execute:

```bash
docker compose \
  --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.dev.yml \
  up -d
```

Baixar as imagens antes da atualização:

```bash
docker compose \
  --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.dev.yml \
  pull backend frontend
```

Parar o ambiente:

```bash
docker compose \
  --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.dev.yml \
  down
```

## 🚀 Executando o Ambiente de Produção

Defina uma versão imutável:

```bash
export IMAGE_TAG=1.0.0
```

Baixe as imagens:

```bash
docker compose \
  --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  pull backend frontend
```

Inicie:

```bash
docker compose \
  --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  up -d --remove-orphans
```

Verifique:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  ps
```

Para parar:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  down
```

> Não utilize `down -v` em produção. Essa opção remove o volume do PostgreSQL.

## 🔐 Acesso ao GitHub Container Registry

Os ambientes remotos utilizam imagens armazenadas no GHCR.

Caso as imagens sejam privadas, realize o login:

```bash
echo "<TOKEN>" | docker login ghcr.io \
  -u "<USUARIO_GITHUB>" \
  --password-stdin
```

Substitua:

- `<TOKEN>` por uma credencial com permissão `read:packages`;
- `<USUARIO_GITHUB>` pelo usuário ou conta técnica autorizada.

Resultado esperado:

```text
Login Succeeded
```

Teste o download:

```bash
docker pull ghcr.io/ifpebj-ti/gestao-refeitorio-backend:<tag>
```

```bash
docker pull ghcr.io/ifpebj-ti/gestao-refeitorio-frontend:<tag>
```

No servidor de execução, utilize credencial somente de leitura.

## 🗄️ Banco de Dados e Migrations

O banco utiliza PostgreSQL 16.

As migrations ficam em:

```text
backend/src/main/resources/db/migration/
```

Na inicialização do backend:

1. o Flyway conecta ao PostgreSQL;
2. consulta `flyway_schema_history`;
3. identifica migrations pendentes;
4. executa as migrations em ordem;
5. o Hibernate valida o schema.

Consultar o histórico:

```sql
SELECT *
FROM flyway_schema_history
ORDER BY installed_rank;
```

Regras:

- nunca alterar uma migration aplicada;
- criar uma nova migration para cada mudança;
- não criar tabelas manualmente;
- manter o Hibernate com `ddl-auto=validate`;
- gerar backup antes de migrations destrutivas;
- utilizar migrations compatíveis com rollback.

## 🔍 Endereços dos Serviços

Após iniciar o ambiente local:

- 🌐 Frontend: `http://localhost:3000`
- 🧠 Backend: `http://localhost:8080`
- 📄 Swagger: `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI: `http://localhost:8080/v3/api-docs`
- ❤️ Health: `http://localhost:8080/actuator/health`
- 🗄️ PostgreSQL: `localhost:5432`

## ❤️ Health Check

Backend:

```bash
curl --fail http://127.0.0.1:8080/actuator/health
```

Resposta esperada:

```json
{
  "status": "UP"
}
```

Frontend:

```bash
curl --fail http://127.0.0.1:3000/
```

O script de deploy aguarda até 180 segundos para que os dois serviços fiquem disponíveis.

## 📋 Consulta de Logs

Todos os serviços:

```bash
docker compose logs -f
```

Backend:

```bash
docker compose logs -f backend
```

Frontend:

```bash
docker compose logs -f frontend
```

PostgreSQL:

```bash
docker compose logs -f db
```

Últimas 200 linhas em produção:

```bash
docker compose \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  logs --tail=200 backend frontend db
```

## 💾 Backup do PostgreSQL

Crie o diretório:

```bash
mkdir -p /opt/gestao-refeitorio/backups
```

Execute o backup:

```bash
cd /opt/gestao-refeitorio

docker compose \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  exec -T db \
  sh -c 'pg_dump -U "$POSTGRES_USER" "$POSTGRES_DB"' \
  | gzip > "backups/gestao-refeitorio-$(date +%Y%m%d-%H%M%S).sql.gz"
```

Os backups devem:

- ser criptografados;
- possuir retenção definida;
- ter acesso restrito;
- ser copiados para outro servidor ou storage;
- ser monitorados;
- ter a restauração testada periodicamente.

## ♻️ Restauração do PostgreSQL

A restauração deve ser testada primeiro em ambiente isolado.

```bash
gunzip -c backup.sql.gz | docker compose \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  exec -T db \
  sh -c 'psql -U "$POSTGRES_USER" "$POSTGRES_DB"'
```

Antes de restaurar:

- confirme o ambiente;
- interrompa gravações;
- faça backup do estado atual;
- valide o arquivo;
- confirme espaço em disco;
- registre o responsável pela operação.

Depois da restauração:

- execute o health check;
- valide as migrations;
- confira produtos e movimentações;
- acompanhe os logs.

## ↩️ Rollback

O script `scripts/deploy-remote.sh` registra a última tag implantada com sucesso.

Quando o health check falha:

1. o deploy é interrompido;
2. a tag anterior é recuperada;
3. os containers anteriores são iniciados;
4. o workflow termina com falha.

Rollback manual:

```bash
cd /opt/gestao-refeitorio

export IMAGE_TAG=<tag-anterior>

docker compose \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  pull backend frontend

docker compose \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  up -d --remove-orphans
```

Valide:

```bash
curl --fail http://127.0.0.1:8080/actuator/health
curl --fail http://127.0.0.1:3000/
```

> O rollback das imagens não desfaz migrations. As alterações de banco precisam permanecer compatíveis com a versão anterior.

## 🛠️ Comandos Úteis

Listar containers:

```bash
docker compose ps
```

Reiniciar o backend:

```bash
docker compose restart backend
```

Consultar recursos:

```bash
docker stats
```

Consultar espaço utilizado:

```bash
docker system df
```

Listar imagens:

```bash
docker image ls
```

Remover imagens sem uso:

```bash
docker image prune
```

Verificar a configuração final do Compose:

```bash
docker compose config
```

Verificar a configuração de produção:

```bash
IMAGE_TAG=1.0.0 docker compose \
  --env-file .env \
  -f docker-compose.yml \
  -f docker-compose.prod.yml \
  config
```

## ⚠️ Resolução de Problemas

### Docker não responde

```bash
docker version
docker ps
```

No Windows, confirme que o Docker Desktop está em execução.

### Porta em uso

PowerShell:

```powershell
Get-NetTCPConnection -State Listen |
  Where-Object LocalPort -In 3000,8080,5432
```

### Backend não conecta ao banco

```bash
docker compose ps
docker compose logs db
docker compose logs backend
```

Confirme:

- `DB_HOST=db`;
- `DB_PORT=5432`;
- nome do banco;
- usuário;
- senha;
- health check do PostgreSQL.

### Erro de tabela ausente

```bash
docker compose logs backend
```

Verifique:

```sql
SELECT *
FROM flyway_schema_history
ORDER BY installed_rank;
```

Não crie a tabela manualmente. Corrija a migration ou a configuração do Flyway.

### Frontend não acessa a API

Confirme:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:8080/api
```

Verifique também:

- backend em execução;
- porta 8080 publicada;
- configuração de CORS;
- endereço do ambiente;
- firewall ou proxy.

### Build do frontend falha

```bash
cd frontend
npm ci
npm audit --audit-level=critical
npm run build
```

### Build do backend falha

```bash
mvn -f backend/pom.xml clean verify
```

Confirme Java 21, Maven e Docker.

### Imagem não pode ser baixada

```bash
docker login ghcr.io
docker pull ghcr.io/ifpebj-ti/gestao-refeitorio-backend:<tag>
```

### Container reinicia continuamente

```bash
docker compose ps
docker compose logs --tail=300 backend frontend db
```

Verifique:

- variáveis de ambiente;
- conexão com o banco;
- migrations;
- memória;
- espaço em disco;
- compatibilidade da tag.

## ☑️ Checklist de Execução

Antes de subir o ambiente:

- [ ] Docker está em execução.
- [ ] O arquivo `.env` foi criado.
- [ ] As credenciais foram alteradas.
- [ ] As portas 3000, 8080 e 5432 estão disponíveis.
- [ ] A tag foi definida para ambientes remotos.
- [ ] O servidor possui acesso ao GHCR.
- [ ] Existe espaço em disco suficiente.
- [ ] O backup foi realizado quando necessário.

Depois de subir:

- [ ] O PostgreSQL está saudável.
- [ ] O backend está com status `UP`.
- [ ] O frontend está acessível.
- [ ] As migrations foram executadas.
- [ ] Os logs não possuem erros recorrentes.
- [ ] A tag correta está implantada.
- [ ] O monitoramento está normal.

## ☑️ Conclusão

Após a configuração e a inicialização dos serviços, a aplicação estará disponível nos seguintes endereços locais:

- 🌐 Frontend: `http://localhost:3000`
- 🧠 API: `http://localhost:8080/api`
- 📄 Swagger/OpenAPI: `http://localhost:8080/swagger-ui.html`
- ❤️ Health: `http://localhost:8080/actuator/health`
- 🗄️ PostgreSQL: `localhost:5432`

Os ambientes remotos utilizam imagens verificadas e publicadas no GitHub Container Registry. O deploy é realizado com tags imutáveis, health checks e rollback automático.

Enquanto o mecanismo definitivo de autenticação não estiver implementado, o sistema deve permanecer em ambiente local ou de desenvolvimento com acesso restrito.