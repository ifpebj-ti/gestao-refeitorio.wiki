## 1. Objetivo

Este guia documenta a estratégia de DevSecOps do **Gestão Refeitório**, incluindo as ferramentas, controles, gates de segurança, processos de vulnerabilidade, geração de releases e implantação em produção.

A estratégia tem como objetivos:

- integrar segurança ao ciclo de desenvolvimento;
- detectar vulnerabilidades antes do merge;
- impedir a publicação de artefatos inseguros;
- garantir a integridade das imagens Docker;
- automatizar testes e análises de segurança;
- manter evidências das verificações;
- controlar a implantação em produção;
- possibilitar resposta rápida a vulnerabilidades e incidentes.

Este documento complementa o [Guia de Segurança e Privacidade](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Guia-de-Seguran%C3%A7a-e-Privacidade), responsável pelas regras de tratamento de dados, RBAC, retenção e privacidade.

---

## 2. Princípios adotados

A estratégia de DevSecOps segue os seguintes princípios:

1. **Shift Left:** segurança deve ser verificada desde o desenvolvimento e no Pull Request.
2. **Defesa em profundidade:** nenhuma ferramenta isolada é considerada suficiente.
3. **Privilégio mínimo:** workflows, usuários e serviços recebem apenas as permissões necessárias.
4. **Artefato único:** a imagem analisada deve ser a mesma promovida para produção.
5. **Reprodutibilidade:** dependências e imagens base devem ser fixadas por lockfile, versão ou digest.
6. **Rastreabilidade:** toda alteração deve estar associada a branch, commit, Pull Request e pipeline.
7. **Automação com bloqueio:** vulnerabilidades relevantes devem interromper a esteira.
8. **Exceções temporárias:** vulnerabilidades ignoradas devem possuir justificativa e data de expiração.
9. **Segregação de funções:** desenvolvimento, revisão e aprovação do deploy devem ser separados.
10. **Evidências:** relatórios de testes, cobertura, SBOM e análises devem permanecer disponíveis.

---

## 3. Ciclo de desenvolvimento seguro

```text
Issue
  |
  v
Branch de trabalho
  |
  v
Desenvolvimento + testes locais
  |
  v
Pull Request para main
  |
  +--> Lint e análise de tipos
  +--> Testes e cobertura
  +--> Semgrep
  +--> Dependency Review
  +--> CodeQL
  +--> Build das imagens
  +--> Trivy
  |
  v
Revisão obrigatória
  |
  v
Merge na main
  |
  +--> Publicação da imagem sha-<commit>
  +--> Assinatura com Cosign
  +--> Release Please
  |
  v
Release versionada
  |
  +--> Tags X.Y.Z, vX.Y.Z e latest
  +--> SBOM SPDX
  +--> Attestation
  |
  v
Aprovação do environment production
  |
  v
Verificação da assinatura na VM
  |
  v
Deploy + health check + rollback
  |
  v
OWASP ZAP

---

## 4. Proteção do repositório

A branch `main` é protegida por ruleset.

Os controles incluem:
- alterações somente por Pull Request;
- pelo menos uma aprovação;
- invalidação da aprovação quando novos commits são enviados;
- resolução obrigatória das conversas;
- branch atualizada antes do merge;
- bloqueio de force-push;
- bloqueio de exclusão da `main`;
- execução obrigatória dos checks;
- ownership definido em `.github/CODEOWNERS`.

### Checks obrigatórios
- `Frontend / lint and build`;
- `Backend / tests and build`;
- `Security / SAST and dependencies`;
- `Images / build, analyze and publish`;
- `CodeQL`.

---

## 5. Gatilhos da pipeline

O workflow consolidado está localizado em:

```text
.github/workflows/pipeline.yml
```

A pipeline é executada nos seguintes eventos:

| Evento | Finalidade |
|---|---|
| Pull Request para `main` | Validar código, testes, dependências, segurança e imagens antes do merge |
| Push na `main` | Publicar imagens, assinar artefatos e executar o Release Please |
| Execução manual | Realizar diagnósticos, validações operacionais e executar o DAST |

---

## 6. Etapas da pipeline

### 6.1. Frontend

O job do frontend executa:

1. checkout do código;
2. configuração do Node.js;
3. instalação com `npm ci`;
4. lint com ESLint;
5. verificação de tipos com TypeScript;
6. testes com Vitest;
7. cobertura com V8;
8. auditoria com `npm audit`;
9. build de produção do Next.js;
10. publicação do relatório de cobertura.

### Gates do frontend

A pipeline é bloqueada quando:

- o `npm ci` falha;
- há erro de lint;
- há erro de TypeScript;
- algum teste falha;
- a cobertura fica abaixo de 70%;
- o `npm audit` encontra vulnerabilidade crítica;
- o build de produção falha.

O relatório de cobertura é publicado como:

```text
frontend-coverage-report
```

### 6.2. Backend

O backend utiliza Maven e Java.

O comando principal é:

```text
mvn clean verify
```

A execução inclui:

- compilação;
- testes unitários;
- testes de integração;
- Testcontainers;
- validação das migrations Flyway;
- testes de autenticação e autorização;
- geração do relatório JaCoCo;
- verificação da cobertura;
- empacotamento da aplicação.

### Gates do backend

A pipeline é bloqueada quando:

- a compilação falha;
- algum teste falha;
- uma migration não é validada;
- o JaCoCo registra menos de 70% de cobertura de linhas;
- o empacotamento falha.

Os artifacts publicados são:

```text
backend-test-reports
backend-coverage-report
```

---

## 7. Semgrep

O Semgrep é utilizado como ferramenta de SAST — *Static Application Security Testing*.

Ele analisa o código-fonte em busca de:

- padrões de código inseguros;
- falhas de validação;
- uso incorreto de APIs;
- possíveis injeções;
- exposição de informações;
- configurações perigosas;
- problemas de autenticação e autorização;
- práticas inseguras específicas das linguagens.

### Configuração

A pipeline utiliza o conjunto de regras:

```text
p/default
```

Diretórios gerados são excluídos da análise:

```text
frontend/node_modules
backend/target
```

O modo `--error` faz com que achados relevantes provoquem falha no job.

### Critério de bloqueio

O job é bloqueado quando o Semgrep retorna erro ou identifica um achado configurado como bloqueante.

Um alerta não deve ser ignorado apenas para deixar a pipeline verde. A equipe deve:

1. analisar o código apontado;
2. confirmar se existe vulnerabilidade;
3. corrigir a implementação;
4. adicionar teste quando aplicável;
5. documentar o falso positivo, caso confirmado.

---

## 8. Trivy

O Trivy realiza a análise centralizada do repositório e das imagens Docker.

### 8.1. Scan do repositório

O scan verifica:

- secrets;
- credenciais adicionadas por engano;
- configurações inseguras;
- Dockerfiles;
- arquivos Compose;
- manifests de infraestrutura.

O diretório `.git` é excluído para evitar a análise de metadados e do histórico local.

### 8.2. Scan das imagens

As imagens analisadas são:

```text
gestao-refeitorio-frontend:ci
gestao-refeitorio-backend:ci
```

O scan procura vulnerabilidades em:

- pacotes do sistema operacional;
- bibliotecas;
- dependências;
- componentes empacotados;
- imagens base.

### Critério de bloqueio

A pipeline é bloqueada para vulnerabilidades:

```text
HIGH
CRITICAL
```

O parâmetro `--ignore-unfixed` evita bloquear a pipeline por vulnerabilidades para as quais ainda não existe correção disponibilizada pelo fornecedor.

Mesmo quando não bloqueia a pipeline, uma vulnerabilidade sem correção deve continuar sendo monitorada.

### Exceções

As exceções são controladas pelo arquivo:

```text
.trivyignore.yaml
```

Uma exceção somente pode ser criada quando possuir:

- CVE ou identificador do achado;
- justificativa técnica;
- análise do risco residual;
- responsável;
- data de expiração;
- referência para uma issue de acompanhamento.

Exemplo:

```yaml
vulnerabilities:
  - id: CVE-AAAA-NNNNN
    statement: "Sem atualização disponível; exposição mitigada pelo proxy reverso."
    expired_at: 2027-01-31
```

Exceções permanentes são proibidas.

Atualmente, o arquivo está sem vulnerabilidades ignoradas:

```yaml
vulnerabilities: []
```

---

## 9. Dependabot

O Dependabot verifica atualizações e vulnerabilidades em:

- dependências npm;
- dependências Maven;
- imagens Docker do frontend;
- imagens Docker do backend;
- GitHub Actions.

A execução ocorre semanalmente.

### Configurações adotadas

- intervalo semanal;
- cooldown para reduzir atualizações repetitivas;
- limite de Pull Requests simultâneos;
- agrupamento de atualizações relacionadas;
- separação por ecossistema;
- atualização de actions e imagens fixadas.

Pacotes que precisam permanecer sincronizados são agrupados. Por exemplo:

```text
vitest
@vitest/coverage-v8
jsdom
```

Isso evita Pull Requests separados com versões principais incompatíveis.

### Processo de atualização

1. O Dependabot identifica uma nova versão.
2. Um Pull Request é criado.
3. A pipeline executa todos os gates.
4. A equipe revisa breaking changes e changelog.
5. A atualização é mesclada somente quando os checks estiverem verdes.
6. Atualizações incompatíveis são agrupadas ou ajustadas manualmente.

PRs do Dependabot não devem receber merge automático sem os mesmos checks e revisões aplicados às demais alterações.

---

## 10. Dependency Review

O Dependency Review é executado nos Pull Requests.

Ele compara as dependências antes e depois da alteração e identifica:

- novas bibliotecas vulneráveis;
- dependências removidas;
- mudanças de licença;
- riscos na cadeia de suprimentos;
- OpenSSF Scorecard baixo.

### Critério de bloqueio

Novas dependências com severidade `HIGH` ou `CRITICAL` bloqueiam o Pull Request.

O resultado pode ser publicado como comentário no PR quando houver falha.

---

## 11. CodeQL

O CodeQL realiza análise semântica do código.

As linguagens analisadas são:

- GitHub Actions;
- Java/Kotlin;
- JavaScript/TypeScript.

O projeto utiliza o **Default Setup** do GitHub.

Não deve ser criado um segundo workflow CodeQL avançado enquanto o Default Setup estiver ativo. Duas configurações concorrentes podem provocar falhas de inicialização, duplicidade de análises ou resultados inconsistentes.

### Critério de bloqueio

O check `CodeQL` é obrigatório para a branch `main`.

O merge é bloqueado quando:

- a análise não inicia;
- ocorre `startup_failure`;
- a análise termina com erro;
- existe resultado bloqueante conforme a política do repositório.

Os resultados ficam disponíveis em:

```text
Security → Code scanning
```

### Tratamento de falhas

Quando ocorrer uma falha:

1. abrir o check do CodeQL;
2. identificar a linguagem afetada;
3. verificar conflito entre Default Setup e workflow avançado;
4. confirmar as permissões necessárias;
5. revisar o modo de build;
6. executar novamente;
7. registrar a evidência da execução verde.

---

## 12. Build das imagens

A pipeline constrói as imagens reais do frontend e do backend.

As imagens de validação são utilizadas pelo Trivy antes da publicação.

Somente eventos confiáveis da branch `main` podem publicar imagens no GHCR.

As imagens recebem inicialmente uma tag imutável:

```text
sha-<commit>
```

Essa tag relaciona a imagem ao commit que originou o build.

### Controles aplicados

- Dockerfiles versionados;
- imagens base fixadas por digest;
- build reproduzível;
- cache separado por aplicação;
- publicação somente após os gates;
- permissões mínimas para o `GITHUB_TOKEN`;
- GitHub Actions fixadas por SHA;
- imagem analisada antes da promoção.

---

## 13. Cosign

O Cosign é utilizado para assinar as imagens Docker publicadas no GHCR.

A assinatura é feita no modo **keyless**, utilizando a identidade OIDC do GitHub Actions.

Isso evita a manutenção de uma chave privada permanente no repositório.

### Imagens assinadas

São assinadas:

- imagens identificadas por `sha-<commit>`;
- imagens versionadas como `X.Y.Z`;
- imagens promovidas para releases.

A assinatura é associada ao digest da imagem, e não apenas à tag.

Exemplo conceitual:

```text
ghcr.io/ifpebj-ti/gestao-refeitorio-frontend@sha256:<digest>
```

### Verificação no deploy

Antes do `docker compose pull`, a VM executa a verificação com Cosign.

A verificação confere:

- identidade do workflow;
- emissor OIDC;
- assinatura associada ao digest;
- integridade da imagem.

Se a assinatura não for válida:

- o deploy é interrompido;
- nenhum container é substituído;
- a versão que já está em produção permanece ativa;
- o job termina com erro.

---

## 14. SBOM e attestations

Cada release gera um SBOM — *Software Bill of Materials* — para o frontend e o backend.

O formato adotado é:

```text
SPDX JSON
```

O SBOM contém informações sobre:

- pacotes;
- bibliotecas;
- versões;
- sistema operacional;
- dependências transitivas;
- componentes incluídos na imagem.

Os SBOMs são:

- publicados como artifacts do workflow;
- anexados à GitHub Release;
- associados à imagem por attestation do Cosign.

Exemplos:

```text
sbom-frontend-X.Y.Z.spdx.json
sbom-backend-X.Y.Z.spdx.json
```

O SBOM permite identificar rapidamente quais releases utilizam um componente afetado por uma nova CVE.

---

## 15. OWASP ZAP

O OWASP ZAP complementa o SAST com DAST — *Dynamic Application Security Testing*.

Enquanto Semgrep e CodeQL analisam o código, o ZAP verifica a aplicação em execução.

### Estratégia adotada

O projeto utiliza o ZAP Baseline Scan contra a URL HTTPS do ambiente de produção.

O scan pode ocorrer:

- depois de um deploy bem-sucedido;
- manualmente pelo GitHub Actions, com a opção `run_dast`.

O job utiliza o environment protegido:

```text
production
```

A URL é obtida da variável:

```text
PRODUCTION_URL
```

### Verificações

As regras incluem:

- ausência de Content Security Policy;
- ausência de HSTS;
- ausência de `X-Frame-Options`;
- ausência de `X-Content-Type-Options`;
- cookies sem `HttpOnly`;
- cookies sem `Secure`;
- cookies sem `SameSite`;
- conteúdo misto em página HTTPS.

As regras estão no arquivo:

```text
.zap/rules.tsv
```

### Critério de bloqueio

Regras marcadas como `FAIL` bloqueiam o job.

Alertas não bloqueantes permanecem disponíveis no relatório para análise posterior.

A action e a imagem do ZAP são fixadas por SHA e digest para evitar mudanças inesperadas na ferramenta.

### Evidências

Cada execução gera o artifact:

```text
zap-baseline-report
```

O artifact contém relatórios nos formatos:

- HTML;
- Markdown;
- JSON.

Quando um alerta bloqueante for encontrado, a correção deve ser realizada na aplicação, no backend ou no proxy reverso. Exceções somente devem ser criadas mediante justificativa e revisão de segurança.

---

## 16. Critérios de bloqueio da pipeline

| Controle | Critério de bloqueio |
|---|---|
| Instalação npm | Lockfile inconsistente ou dependência não resolvida |
| ESLint | Erro de lint |
| TypeScript | Erro de tipo |
| Vitest | Teste com falha |
| Cobertura frontend | Menos de 70% nos indicadores configurados |
| Maven | Compilação, teste ou empacotamento com falha |
| JaCoCo | Menos de 70% de linhas cobertas |
| npm audit | Vulnerabilidade crítica |
| Semgrep | Achado configurado como erro |
| Dependency Review | Nova dependência `HIGH` ou `CRITICAL` |
| CodeQL | Falha de análise ou check obrigatório não concluído |
| Build Docker | Falha na construção da imagem |
| Trivy | Vulnerabilidade corrigível `HIGH` ou `CRITICAL` |
| Cosign | Falha na assinatura ou verificação |
| SBOM | Falha na geração ou publicação |
| Deploy | Falha de assinatura, pull, migration ou health check |
| OWASP ZAP | Regra marcada como `FAIL` |

Um gate não deve ser removido ou enfraquecido apenas para permitir o merge.

---

## 17. Gestão de vulnerabilidades

### 17.1. Identificação

Vulnerabilidades podem ser identificadas por:

- Semgrep;
- Trivy;
- Dependabot;
- Dependency Review;
- CodeQL;
- npm audit;
- OWASP ZAP;
- testes automatizados;
- revisão manual;
- reporte externo;
- logs e observabilidade.

### 17.2. Registro

Todo achado relevante deve possuir uma issue contendo:

- ferramenta que encontrou o problema;
- componente afetado;
- CVE, CWE ou regra;
- severidade;
- versão afetada;
- evidência;
- risco;
- correção recomendada;
- responsável;
- prazo;
- validação necessária.

### 17.3. Priorização

| Severidade | Tratamento esperado |
|---|---|
| Crítica | Contenção imediata e correção prioritária |
| Alta | Correção antes da próxima release ou justificativa formal |
| Média | Planejamento para a próxima sprint |
| Baixa | Registro no backlog e tratamento conforme o risco |

A severidade indicada pela ferramenta deve ser combinada com:

- exposição na internet;
- existência de autenticação;
- dados envolvidos;
- possibilidade de exploração;
- impacto na disponibilidade;
- existência de correção;
- controles compensatórios.

### 17.4. Correção

O processo de correção deve seguir:

1. criar ou relacionar uma issue;
2. criar uma branch de correção;
3. atualizar código, dependência ou imagem;
4. adicionar teste de regressão;
5. executar a pipeline;
6. revisar o Pull Request;
7. realizar o merge na `main`;
8. publicar uma release quando aplicável;
9. validar o ambiente implantado;
10. encerrar a issue com evidência.

### 17.5. Exceção temporária

Quando não houver correção disponível, a exceção deve registrar:

- justificativa;
- risco residual;
- controle compensatório;
- responsável;
- prazo de expiração;
- issue de acompanhamento.

Ao vencer o prazo, a pipeline deve voltar a bloquear o achado.

---

## 18. Versionamento e releases

O projeto utiliza Release Please e Semantic Versioning.

### Conventional Commits

| Prefixo | Resultado |
|---|---|
| `fix:` | PATCH |
| `feat:` | MINOR |
| `feat!:` | MAJOR |
| `BREAKING CHANGE:` | MAJOR |
| `chore:`, `docs:`, `test:` e `ci:` | Registro no histórico sem elevar a versão isoladamente |

### Fluxo de release

1. commits são mesclados na `main`;
2. o Release Please atualiza o PR de release;
3. o changelog é atualizado;
4. o PR de release é revisado;
5. após o merge, é criada a tag `vX.Y.Z`;
6. a GitHub Release é criada;
7. as imagens são promovidas;
8. as imagens são assinadas;
9. os SBOMs são gerados;
10. o deploy aguarda aprovação humana.

Tags e releases não devem ser criadas manualmente, salvo em recuperação excepcional documentada.

---

## 19. Deploy seguro

O deploy de produção ocorre somente quando uma release é criada e publicada com sucesso.

O job utiliza:

- GitHub Environment `production`;
- required reviewers;
- prevenção de autoaprovação;
- secrets restritos ao environment;
- branch de deploy limitada à `main`;
- chave SSH;
- `known_hosts` previamente validado;
- imagens assinadas;
- health checks;
- rollback controlado.

### Secrets utilizados

```text
PRODUCTION_HOST
PRODUCTION_USER
PRODUCTION_SSH_KEY
PRODUCTION_SSH_KNOWN_HOSTS
```

### Variável utilizada

```text
PRODUCTION_URL
```

O checkout do job de deploy utiliza:

```yaml
persist-credentials: false
```

Isso impede que o token transitório do GitHub permaneça gravado na configuração Git do runner.

---

## 20. Rollback

O script de deploy diferencia falhas anteriores e posteriores à troca dos containers.

### Falha antes do `docker compose up`

Exemplos:

- assinatura inválida;
- imagem sem assinatura;
- falha no pull.

Comportamento:

- o deploy termina com erro;
- nenhum container é recriado;
- a produção permanece na versão atual;
- o rollback não é executado.

### Falha depois do `docker compose up`

O script verifica a versão do Flyway.

Se o banco não foi migrado:

- a imagem anterior é restaurada.

Se o banco foi migrado:

- o rollback é cancelado;
- a versão nova permanece;
- o job apresenta diagnóstico;
- a equipe deve realizar recuperação compatível com o schema.
