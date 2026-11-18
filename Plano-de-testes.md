## 1. Objetivo

Este Plano de Testes formaliza a estratégia utilizada pelo **Gestão Refeitório** para verificar a qualidade, a segurança e o funcionamento da aplicação durante o desenvolvimento e na pipeline de CI/CD.

Os objetivos são:

- definir os níveis e tipos de testes utilizados;
- documentar as ferramentas adotadas;
- estabelecer responsabilidades;
- definir critérios mínimos de qualidade;
- explicar como os testes são executados localmente e na CI;
- manter evidências dos resultados;
- impedir o merge de alterações que introduzam regressões;
- orientar a evolução futura da estratégia de testes.

---

## 2. Escopo

Este plano abrange:

- frontend Next.js e TypeScript;
- backend Java e Spring Boot;
- banco PostgreSQL;
- migrations Flyway;
- autenticação;
- autorização por perfil;
- APIs REST;
- regras de negócio;
- documentos e fotos;
- containers;
- pipeline de CI/CD;
- deploy e health checks;
- testes de segurança;
- testes manuais de aceitação.

---

## 3. Objetos de teste

Os principais componentes avaliados são:

| Componente | Responsabilidades verificadas |
|---|---|
| Frontend | Renderização, interação, autenticação, sessão, componentes, páginas e chamadas à API |
| Backend | Regras de negócio, validações, segurança, serviços, controllers, repositories e jobs |
| Banco de dados | Migrations, constraints, relacionamentos e compatibilidade com PostgreSQL |
| Autenticação | Login local, autenticação institucional, JWT e bloqueio de tentativas |
| Autorização | Permissões dos perfis `ADMIN`, `NUTRICIONISTA` e `COZINHA` |
| Arquivos | Validação, armazenamento e recuperação de documentos e fotos |
| Containers | Build, inicialização e análise das imagens |
| Pipeline | Gates de qualidade, segurança, publicação e deploy |
| Produção | Health checks, HTTPS, proxy reverso, rollback e DAST |

---

## 4. Estratégia geral

A estratégia utiliza diferentes níveis de teste:

```text
Testes manuais e de aceitação
          |
Testes de sistema e segurança
          |
Testes de integração
          |
Testes unitários
```

A maior quantidade de testes deve permanecer nos níveis unitário e de integração, por serem mais rápidos e fornecerem diagnóstico preciso.

Testes manuais, de sistema e de segurança complementam a cobertura dos fluxos críticos.

---

## 5. Níveis de teste

### 5.1. Testes unitários

Validam classes, funções ou componentes isoladamente.

Características:

- execução rápida;
- ausência de infraestrutura externa;
- dependências substituídas por mocks quando necessário;
- foco em uma regra de negócio ou comportamento;
- diagnóstico direto quando ocorre falha.

Exemplos:

- cálculo de saldo;
- validação de nota;
- geração de número sequencial;
- tratamento de tentativas de login;
- validação de assinatura binária;
- utilitários do frontend;
- transformação de dados;
- comportamento isolado de componentes React.

### 5.2. Testes de integração

Validam a comunicação entre componentes reais.

No backend, os testes podem envolver:

- aplicação Spring Boot;
- controllers;
- services;
- repositories;
- PostgreSQL real em container;
- migrations Flyway;
- autenticação;
- autorização;
- serialização;
- transações.

O projeto não utiliza H2 para substituir o PostgreSQL nos testes de integração. Isso evita diferenças entre o banco utilizado nos testes e o banco de produção.

### 5.3. Testes de API

Os testes de API validam:

- status HTTP;
- corpo das respostas;
- validação de entrada;
- autenticação;
- autorização;
- erros de negócio;
- paginação e filtros;
- persistência;
- integridade transacional.

Exemplos de respostas verificadas:

| Situação | Resultado esperado |
|---|---|
| Requisição válida | `200`, `201` ou `204`, conforme o endpoint |
| Corpo inválido | `400 Bad Request` |
| Credencial ausente ou inválida | `401 Unauthorized` |
| Perfil sem permissão | `403 Forbidden` |
| Recurso inexistente | `404 Not Found` |
| Conflito de regra de negócio | Código e mensagem definidos pela API |

### 5.4. Testes de segurança

Validam controles como:

- autenticação;
- autorização;
- RBAC;
- CSRF;
- CORS;
- JWT;
- validação de secrets;
- proteção contra força bruta;
- validação de arquivos;
- respostas 401 e 403;
- ausência de dados sensíveis nas respostas;
- headers de segurança;
- vulnerabilidades em código e dependências.

As ferramentas de segurança da pipeline estão descritas no [Guia DevSecOps](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Guia-DevSecOps).

### 5.5. Testes de sistema

Validam a aplicação integrada em um ambiente próximo ao real.

Incluem:

- frontend consumindo o backend;
- backend conectado ao PostgreSQL;
- containers em execução;
- proxy reverso;
- domínio;
- HTTPS;
- health checks;
- fluxos completos dos perfis.

### 5.6. Testes de aceitação

Validam se as funcionalidades atendem às User Stories e aos critérios definidos.

São executados com base em cenários como:

- autenticação;
- gestão de usuários;
- cadastro de produtos;
- entrada e saída de estoque;
- anexação de foto;
- criação e validação de nota;
- anexação de documento;
- cardápio;
- relatórios;
- alertas;
- produção interna.

Os roteiros estão documentados no [Guia de Testes de Usuário](https://github.com/ifpebj-ti/gestao-refeitorio/blob/main/docs/Guia-de-Testes-de-Usuario.md).

### 5.7. Testes de regressão

Toda correção deve incluir teste capaz de reproduzir o problema quando tecnicamente aplicável.

O objetivo é impedir que a mesma falha seja introduzida novamente.

Exemplos:

- falha de autenticação;
- acesso indevido por perfil;
- migration incompatível;
- cálculo incorreto de estoque;
- concorrência na emissão de nota;
- rollback inseguro;
- atualização incompatível de dependências.

### 5.8. Testes de smoke

Depois do deploy, são realizadas verificações rápidas para confirmar que os serviços principais estão disponíveis.

Atualmente, o deploy verifica:

- health check do backend;
- disponibilidade da página inicial do frontend;
- inicialização dos containers;
- estado dos serviços no Docker Compose.

### 5.9. Testes de desempenho

Testes automatizados de carga com k6 são uma evolução planejada.

O teste deverá avaliar:

- login;
- consulta de produtos;
- consulta de estoque;
- registro de movimentações;
- consultas de notas;
- relatórios;
- comportamento com usuários simultâneos;
- uso de CPU e memória;
- tempo de resposta;
- taxa de erros.

Até a inclusão do k6 na pipeline, desempenho deve ser acompanhado por métricas e observabilidade.

### 5.10. Testes E2E

A automação E2E em navegador é uma evolução planejada.

Fluxos prioritários:

1. login;
2. criação e edição de usuário;
3. cadastro de produto;
4. entrada de estoque;
5. saída de estoque;
6. criação e validação de nota;
7. planejamento de cardápio;
8. geração de relatório.

A ferramenta deverá ser definida antes da implementação, considerando Playwright ou equivalente.

---

## 6. Testes do backend

### 6.1. Ferramentas

| Ferramenta | Finalidade |
|---|---|
| JUnit 5 | Estrutura e execução dos testes |
| Mockito | Criação de mocks e isolamento de dependências |
| Spring Boot Test | Inicialização do contexto Spring |
| MockMvc | Testes dos endpoints HTTP |
| Testcontainers | Infraestrutura descartável para integração |
| PostgreSQL Testcontainer | Banco real para os testes |
| Flyway | Aplicação e validação das migrations |
| JaCoCo | Medição e gate de cobertura |
| Maven | Compilação, execução e empacotamento |

### 6.2. Testes unitários

Os testes unitários cobrem principalmente:

- services;
- jobs;
- DTOs;
- entidades;
- exceções;
- segurança;
- validação de arquivos;
- geração de relatórios;
- regras de autenticação;
- regras de notas;
- regras de movimentação.

Exemplos:

```text
UsuarioServiceImplTest
ProdutoServiceImplTest
MovimentacaoServiceImplTest
NotaServiceImplTest
LoginLocalServiceImplTest
JwtServiceTest
AssinaturaImagemTest
AssinaturaDocumentoTest
AlertaEstoqueBaixoJobTest
AlertaValidadeJobTest
```

### 6.3. Testes de integração

Os testes de integração utilizam a aplicação Spring e um PostgreSQL real em container.

Eles cobrem:

- endpoints;
- migrations;
- constraints;
- autenticação;
- autorização;
- RBAC;
- CSRF;
- CORS;
- login;
- persistência;
- concorrência;
- documentos;
- fotos;
- relatórios.

Exemplos:

```text
AuthControllerIntegrationTest
LoginLocalIntegrationTest
RbacIntegrationTest
CsrfIntegrationTest
CorsIntegrationTest
ProdutoControllerIntegrationTest
MovimentacaoControllerIntegrationTest
NotaControllerIntegrationTest
NotaDocumentoIntegrationTest
NotaConcorrenciaIntegrationTest
UsuarioControllerIntegrationTest
RelatorioControllerIntegrationTest
```

### 6.4. Testes de concorrência

Os testes de concorrência verificam operações que podem receber requisições simultâneas.

Exemplos:

- emissão simultânea de notas locais;
- garantia de número sequencial único;
- atualização concorrente de notas;
- integridade das transações.

### 6.5. Testes de migrations

As migrations são aplicadas no PostgreSQL utilizado pelos testes de integração.

Os testes devem detectar:

- SQL inválido;
- ordem incorreta;
- constraint incompatível;
- migration que falha em banco já existente;
- inconsistência entre entidades e schema;
- perda indevida de dados.

### 6.6. Quantidade atual

Na revisão realizada em 17/11/2026, o backend possuía:

- 49 arquivos de teste;
- testes unitários e de integração;
- aproximadamente 479 testes executados;
- cobertura total registrada acima de 90%.

Esses números devem ser atualizados periodicamente.

---

## 7. Cobertura do backend

O JaCoCo é executado durante a fase `verify`.

Comando:

```bash
cd backend
mvn clean verify
```

O relatório HTML é gerado em:

```text
backend/target/site/jacoco/index.html
```

Também são gerados:

```text
backend/target/site/jacoco/jacoco.xml
backend/target/site/jacoco/jacoco.csv
```

### Gate mínimo

O backend deve manter:

```text
Cobertura mínima de linhas: 70%
```

Se a cobertura ficar abaixo de 70%, o `mvn verify` falha.

### Exclusões

O método principal da aplicação pode ficar fora da medição quando apenas inicializa o contexto Spring e não contém regra de negócio.

Código gerado automaticamente pelo Lombok também pode ser desconsiderado pelo JaCoCo.

Regras de negócio, controllers, DTOs, entidades, repositories e tratamento de exceções continuam sendo medidos.

---

## 8. Testes do frontend

### 8.1. Ferramentas

| Ferramenta | Finalidade |
|---|---|
| Vitest | Execução dos testes |
| React Testing Library | Testes de componentes e páginas |
| Testing Library User Event | Simulação de interação do usuário |
| jest-dom | Matchers para elementos do DOM |
| jsdom | Ambiente de navegador simulado |
| V8 Coverage | Medição da cobertura |
| TypeScript | Verificação estática de tipos |
| ESLint | Qualidade e padronização do código |

### 8.2. Escopo atual

Os testes do frontend cobrem:

- autenticação;
- login;
- contexto de autenticação;
- persistência da sessão;
- componentes;
- navegação;
- utilitários;
- chamadas e tratamento da API;
- contagem de alertas;
- movimentações;
- relatórios;
- unidades;
- usuários;
- página de gestão de usuários;
- página inicial.

Arquivos atuais:

```text
auth-and-login.test.tsx
components.test.tsx
lib-and-utils.test.ts
usuarios-page.test.tsx
```

### 8.3. Tipos de teste do frontend

#### Testes de componentes

Verificam:

- renderização;
- propriedades;
- estados;
- textos;
- botões;
- eventos;
- acessibilidade básica;
- comportamento condicional.

#### Testes de páginas

Verificam:

- carregamento;
- interação;
- formulários;
- filtros;
- mensagens de erro;
- permissões;
- integração com serviços mockados.

#### Testes de contexto

Verificam:

- autenticação;
- sessão;
- perfil;
- login;
- logout;
- carregamento do usuário autenticado.

#### Testes de utilitários

Verificam:

- transformação de dados;
- chamadas à API;
- validação;
- formatação;
- cálculo;
- tratamento de respostas.

### 8.4. Execução

Instalar as dependências:

```bash
cd frontend
npm ci
```

Executar uma vez:

```bash
npm test
```

Executar em modo de observação:

```bash
npm run test:watch
```

Executar com cobertura:

```bash
npm run test:coverage
```

### 8.5. Quantidade atual

Na revisão de 17/11/2026, o frontend possuía:

- 4 arquivos de teste;
- 35 testes automatizados;
- todos os testes aprovados;
- cobertura de linhas superior a 80%.

Esses valores representam uma fotografia do momento e devem ser atualizados conforme a suíte evoluir.

---

## 9. Cobertura do frontend

A cobertura utiliza o provider V8.

Os formatos gerados são:

```text
text
lcov
html
```

O relatório fica em:

```text
frontend/coverage/
```

### Gates mínimos

| Indicador | Mínimo |
|---|---:|
| Linhas | 70% |
| Statements | 70% |
| Funções | 70% |

A cobertura de branches é apresentada no relatório e deve ser acompanhada, embora ainda não esteja configurada como gate obrigatório.

Se qualquer indicador obrigatório ficar abaixo de 70%, o comando de cobertura falha.

---

## 10. Dados de teste

Os testes automatizados devem utilizar somente dados fictícios.

Regras:

- não usar dados pessoais reais;
- não utilizar CPF real;
- não utilizar e-mail institucional real sem autorização;
- não utilizar documentos ou notas reais;
- não utilizar fotos de pessoas;
- não utilizar secrets de produção;
- não copiar banco de produção;
- utilizar identificadores previsíveis somente no ambiente de teste;
- limpar os dados depois da execução;
- criar cenários independentes.

Quando um teste precisar de CPF ou CNPJ, deve utilizar valor fictício reservado para testes.

---

## 11. Ambiente de teste

### Backend local

Requisitos:

- Java 21 ou superior compatível;
- Maven;
- Docker ativo;
- acesso às imagens do Testcontainers.

Comando:

```bash
cd backend
mvn clean verify
```

O Testcontainers cria e remove o PostgreSQL utilizado durante a execução.

### Frontend local

Requisitos:

- Node.js compatível com o projeto;
- npm;
- dependências instaladas pelo lockfile.

Comandos:

```bash
cd frontend
npm ci
npm run test:coverage
npm run build
```

### Pipeline

A pipeline utiliza runners do GitHub Actions.

Cada execução parte de um ambiente limpo, garantindo que o resultado não dependa de arquivos locais não versionados.

---

## 12. Execução na CI/CD

### 12.1. Pull Requests

Todo Pull Request para a `main` executa:

#### Frontend

- instalação com `npm ci`;
- ESLint;
- TypeScript;
- Vitest;
- cobertura;
- auditoria de dependências;
- build.

#### Backend

- compilação;
- testes unitários;
- testes de integração;
- PostgreSQL com Testcontainers;
- migrations;
- JaCoCo;
- empacotamento.

#### Segurança e infraestrutura

- Semgrep;
- Dependency Review;
- CodeQL;
- build das imagens;
- Trivy;
- testes de configuração da pipeline;
- testes do script de deploy.

### 12.2. Artifacts

A pipeline publica:

| Artifact | Conteúdo |
|---|---|
| `frontend-coverage-report` | Relatório de cobertura do frontend |
| `backend-test-reports` | Resultados dos testes Maven/Surefire |
| `backend-coverage-report` | Relatório JaCoCo |
| `sbom-<versão>` | SBOMs da release |
| `zap-baseline-report` | Relatórios do OWASP ZAP |

Os relatórios de testes e cobertura ficam disponíveis por 14 dias, conforme a configuração da pipeline.

### 12.3. Comandos executados

Frontend:

```bash
npm ci --no-audit --no-fund
npx eslint
npx tsc --noEmit
npm run test:coverage
npm audit --audit-level=critical
npm run build
```

Backend:

```bash
mvn -B --no-transfer-progress clean verify
```

---

## 13. Critérios de entrada

Uma funcionalidade pode iniciar a fase de validação quando:

- os critérios de aceite estiverem definidos;
- o código estiver compilando;
- as dependências estiverem declaradas;
- migrations necessárias estiverem criadas;
- os dados de teste estiverem disponíveis;
- a branch estiver atualizada;
- não houver secrets no código;
- os testes relacionados estiverem implementados ou planejados.

---

## 14. Critérios de aprovação

Uma alteração é considerada aprovada quando:

- todos os testes automatizados passam;
- nenhum teste obrigatório está desabilitado;
- a cobertura permanece acima dos gates;
- lint passa;
- TypeScript passa;
- frontend e backend compilam;
- build de produção passa;
- migrations são aplicadas;
- os fluxos críticos afetados foram validados;
- não existem vulnerabilidades bloqueantes;
- os critérios de aceite foram atendidos;
- os artifacts foram gerados;
- o Pull Request foi revisado;
- todos os checks obrigatórios estão verdes.

---

## 15. Critérios de reprovação

Uma alteração deve ser reprovada quando:

- algum teste obrigatório falha;
- um teste foi removido sem justificativa;
- a cobertura fica abaixo de 70%;
- ocorre erro de lint ou tipo;
- o build falha;
- uma migration não pode ser aplicada;
- existe regressão funcional;
- há falha de autenticação ou autorização;
- há vulnerabilidade bloqueante;
- o resultado esperado não corresponde ao critério de aceite;
- a alteração depende de dado ou secret não documentado;
- não há evidência suficiente da validação.

---

## 16. Critérios mínimos de qualidade

| Critério | Meta mínima |
|---|---:|
| Cobertura de linhas do backend | 70% |
| Cobertura de linhas do frontend | 70% |
| Cobertura de statements do frontend | 70% |
| Cobertura de funções do frontend | 70% |
| Testes obrigatórios com sucesso | 100% |
| Erros de lint | 0 |
| Erros de TypeScript | 0 |
| Falhas de build | 0 |
| Bugs críticos conhecidos | 0 |
| Vulnerabilidades críticas corrigíveis | 0 |
| Checks obrigatórios pendentes | 0 |

A meta de cobertura não substitui a análise da qualidade dos testes. Um teste deve validar comportamento relevante, e não apenas executar linhas.

---

## 17. Responsabilidades

| Papel | Responsabilidade |
|---|---|
| Desenvolvimento Backend | Criar testes unitários e de integração para regras, APIs, persistência e segurança |
| Desenvolvimento Frontend | Criar testes para componentes, páginas, contextos, utilitários e fluxos |
| Infraestrutura e DevSecOps | Manter a execução dos testes na CI, artifacts, gates e ambientes |
| Responsável pela User Story | Garantir que os critérios de aceite estejam claros |
| Revisor do Pull Request | Verificar cobertura, relevância dos testes e risco de regressão |
| Equipe de testes de usuário | Executar cenários manuais e registrar evidências |
| Toda a equipe | Não remover, ignorar ou desabilitar testes apenas para permitir o merge |

---

## 18. Gestão de defeitos

Quando um teste identificar uma falha:

1. registrar ou relacionar uma issue;
2. descrever o comportamento observado;
3. informar o comportamento esperado;
4. incluir passos para reprodução;
5. anexar logs ou evidências sem dados sensíveis;
6. definir severidade;
7. indicar ambiente e versão;
8. atribuir responsável;
9. implementar a correção;
10. adicionar teste de regressão;
11. executar novamente;
12. encerrar a issue somente após validação.

### Severidade

| Severidade | Descrição |
|---|---|
| Crítica | Interrompe operação, expõe dados, permite acesso indevido ou compromete produção |
| Alta | Impede fluxo essencial ou produz resultado incorreto relevante |
| Média | Afeta funcionalidade sem interromper os fluxos principais |
| Baixa | Problema visual, melhoria ou comportamento de baixo impacto |

---

## 19. Testes de regressão

Toda correção deve avaliar a necessidade de um teste de regressão.

O teste deve:

- falhar antes da correção;
- passar depois da correção;
- possuir nome claro;
- reproduzir o cenário;
- evitar dependência de ordem;
- utilizar dados isolados;
- ser executado na pipeline.

Exemplos de regressões que devem possuir testes:

- permissão incorreta;
- saldo negativo;
- duplicidade;
- falha de migration;
- documento inválido;
- cálculo incorreto;
- sessão expirada;
- dependências incompatíveis;
- rollback inseguro;
- emissão concorrente de notas.

---

## 20. Rastreabilidade

A rastreabilidade deve seguir:

```text
User Story
   |
Critério de aceite
   |
Caso de teste
   |
Commit
   |
Pull Request
   |
Pipeline
   |
Artifact ou log
   |
Demonstração
```

O Pull Request deve informar:

- issue ou User Story relacionada;
- testes adicionados;
- testes executados;
- critérios validados;
- resultado da pipeline;
- evidências manuais, quando aplicável.

---

## 21. Testes manuais

Os testes manuais são utilizados para:

- usabilidade;
- comportamento visual;
- responsividade;
- acessibilidade;
- integração entre telas;
- validação por usuários;
- demonstrações de sprint;
- fluxos ainda não automatizados.

Cada execução manual deve registrar:

| Campo | Descrição |
|---|---|
| Caso de teste | Identificador ou nome |
| Responsável | Pessoa que executou |
| Data | Data da execução |
| Ambiente | Local, homologação ou produção |
| Versão | Commit ou release |
| Resultado | Passou ou falhou |
| Evidência | Print, vídeo ou relatório |
| Observação | Problema ou comportamento identificado |

Dados sensíveis não devem aparecer em prints ou vídeos.

---

## 22. Testes de segurança complementares

Além dos testes do código, a pipeline executa:

| Ferramenta | Tipo |
|---|---|
| Semgrep | SAST |
| CodeQL | Análise semântica |
| Dependency Review | Análise de novas dependências |
| Dependabot | Atualização e alertas |
| Trivy | Vulnerabilidades, secrets e misconfigurações |
| OWASP ZAP | DAST |
| Cosign | Verificação da integridade das imagens |

Esses controles complementam os testes funcionais, mas não os substituem.
