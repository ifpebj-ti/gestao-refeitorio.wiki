## 1. Introdução

Este guia tem como objetivo estabelecer boas práticas de desenvolvimento seguro para o sistema **Gestão de Refeitório do IFPE Campus Belo Jardim**.

Considerando que a aplicação manipula dados pessoais de usuários, informações de estoque, movimentações, notas e arquivos, este guia busca garantir a confidencialidade, integridade, disponibilidade, autenticidade e rastreabilidade das informações durante todo o ciclo de vida do sistema.

As orientações se aplicam ao frontend, backend, banco de dados, containers, infraestrutura, integrações externas e esteiras de CI/CD.

## 2. Princípios Fundamentais de Segurança da Informação

- **Confidencialidade:** garantir que somente usuários autorizados tenham acesso às informações.

- **Integridade:** impedir alterações indevidas nos dados de usuários, produtos, movimentações e configurações.

- **Disponibilidade:** manter o sistema acessível durante a operação do refeitório e possuir procedimentos de recuperação.

- **Autenticidade:** validar corretamente a identidade dos usuários, serviços e imagens implantadas.

- **Auditabilidade:** registrar ações importantes para permitir rastreamento e investigação.

- **Menor privilégio:** conceder a cada usuário, serviço ou workflow somente as permissões necessárias.

- **Defesa em profundidade:** utilizar diferentes camadas de proteção, evitando depender de um único controle.

- **Segurança por padrão:** impedir que a ausência de configuração resulte em uma aplicação insegura.

- **Minimização de dados:** coletar, armazenar e expor somente os dados necessários para a operação.

## 3. Boas Práticas por Etapa de Desenvolvimento

As práticas descritas neste documento têm como referência o **Microsoft Security Development Lifecycle — SDL**, o **OWASP Secure Coding Practices**, o **OWASP Top 10** e os princípios de proteção de dados da LGPD.

### 3.1. Planejamento e Requisitos

- Incluir requisitos de segurança e privacidade desde o planejamento de cada funcionalidade.

- Identificar os dados pessoais e operacionais que serão coletados, armazenados e processados.

- Definir claramente os perfis e permissões do sistema por meio de RBAC.

- Classificar novos dados de acordo com sua sensibilidade.

- Identificar ameaças e possíveis abusos antes da implementação.

- Considerar os riscos apresentados no documento de Modelagem de Ameaças.

- Definir critérios de aceite relacionados a autenticação, autorização, validação e auditoria.

- Avaliar os impactos de segurança de integrações externas.

- Definir requisitos de disponibilidade, backup, recuperação e retenção de dados.

- Criar histórias de segurança para riscos que não possam ser resolvidos imediatamente.

- Não considerar uma funcionalidade concluída enquanto seus requisitos mínimos de segurança não forem atendidos.

### 3.2. Arquitetura e Design

- Manter responsabilidades separadas entre frontend, backend e banco de dados.

- Realizar autenticação e autorização no backend.

- Não utilizar o frontend como única barreira de segurança.

- Utilizar autenticação Google OAuth/OIDC para validação da identidade institucional.

- Emitir o JWT da aplicação somente depois que o ID Token do Google for validado.

- Permitir login somente para usuários previamente cadastrados e ativos.

- Utilizar controle de acesso baseado nos perfis `ADMIN`, `NUTRICIONISTA` e `COZINHA`.

- Projetar endpoints seguindo o princípio do menor privilégio.

- Manter o banco de dados em rede restrita e sem exposição pública.

- Utilizar HTTPS para proteger dados em trânsito.

- Utilizar proxy reverso para terminar TLS e controlar o acesso aos serviços.

- Prever rate limiting, timeout, paginação e limites de tamanho.

- Projetar mudanças de banco utilizando migrations compatíveis com rollback.

- Evitar dependência direta entre rollback da aplicação e reversão destrutiva do banco.

- Documentar novas integrações, fluxos de dados e fronteiras de confiança.

### 3.3. Desenvolvimento

#### Frontend

- Utilizar os mecanismos seguros oferecidos pelo React e pelo Next.js.

- Não renderizar conteúdo não confiável com `dangerouslySetInnerHTML`.

- Não implementar regras críticas exclusivamente na interface.

- Não armazenar segredos em variáveis iniciadas por `NEXT_PUBLIC_`, pois elas são incluídas no bundle público.

- Evitar URLs hardcoded e utilizar configuração específica para cada ambiente.

- Não registrar JWT, ID Token ou dados sensíveis no console.

- Validar entradas para melhorar a experiência do usuário, mantendo a validação definitiva no backend.

- Tratar respostas `401 Unauthorized` e `403 Forbidden` de maneira distinta.

- Aplicar Content Security Policy e headers de segurança.

- Não armazenar tokens de autenticação no `localStorage`.

- Preferir cookies `HttpOnly`, `Secure` e `SameSite` para a sessão.

- Remover PINs, perfis simulados e qualquer mecanismo de elevação de privilégio implementado no navegador.

#### Backend

- Utilizar DTOs específicos para entrada e saída.

- Aplicar Bean Validation em todos os dados recebidos.

- Definir limites de tamanho para textos, listas e arquivos.

- Utilizar listas de valores permitidos para enums, tipos e formatos.

- Nunca confiar em IDs, perfis ou dados de usuário enviados pelo cliente quando puderem ser obtidos da autenticação.

- Aplicar `@PreAuthorize` ou controle equivalente nos endpoints protegidos.

- Utilizar JPA ou consultas parametrizadas para evitar injeção SQL.

- Nunca concatenar entrada do usuário em SQL, shell, URLs ou caminhos de arquivo.

- Utilizar transações para operações que alterem estoque ou múltiplas entidades.

- Validar saldo e regras de consistência dentro da transação.

- Considerar concorrência ao realizar entrada e saída de produtos.

- Impedir exposição de stack traces, SQL, caminhos internos e configurações nas respostas.

- Retornar mensagens genéricas para erros internos.

- Não incluir segredos, tokens ou credenciais no código-fonte.

#### Autenticação e autorização

- Validar assinatura, audiência, emissor e expiração do ID Token do Google.

- Utilizar segredo JWT aleatório, forte e exclusivo por ambiente.

- Impedir que a aplicação de produção seja iniciada sem `JWT_SECRET`.

- Nunca utilizar o segredo de exemplo em ambientes compartilhados.

- Definir expiração curta e compatível com a operação.

- Consultar o usuário no banco e verificar se ele continua ativo.

- Aplicar autorização no backend mesmo quando a interface ocultar a funcionalidade.

- Criar testes positivos e negativos para cada perfil.

- Não utilizar o perfil declarado no JWT como única fonte de autorização quando o perfil atual estiver disponível no banco.

#### Banco de dados

- Controlar o schema exclusivamente por migrations Flyway.

- Nunca modificar uma migration que já tenha sido aplicada.

- Criar uma nova migration para cada alteração de schema.

- Manter o Hibernate configurado com `ddl-auto=validate`.

- Não utilizar `create`, `update` ou `create-drop` em produção.

- Criar constraints no banco para regras essenciais.

- Avaliar índices para consultas frequentes.

- Utilizar usuário de banco com as permissões mínimas necessárias.

- Manter a porta do PostgreSQL inacessível pela internet.

- Gerar backup antes de migrations destrutivas.

- Utilizar o padrão expand/contract para alterações que precisem permitir rollback.

#### Upload de arquivos

- Aceitar somente tipos de arquivos necessários para a funcionalidade.

- Manter o limite de 5 MB para as fotos.

- Validar a assinatura binária do arquivo, e não somente o `Content-Type`.

- Tentar decodificar o conteúdo como imagem válida.

- Aceitar somente formatos explicitamente permitidos, como JPEG e PNG.

- Remover metadados desnecessários das imagens quando possível.

- Nunca executar ou interpretar o conteúdo enviado.

- Utilizar nomes internos aleatórios quando arquivos forem armazenados fora do banco.

- Retornar o header `X-Content-Type-Options: nosniff`.

- Aplicar quota e rate limiting para evitar abuso do armazenamento.

#### Logs e tratamento de erros

Os logs devem registrar informações suficientes para auditoria sem expor dados sensíveis.

Podem ser registrados:

- identificador do usuário;
- ação realizada;
- data e horário;
- endpoint;
- resultado da operação;
- identificador de correlação da requisição;
- versão implantada;
- falhas de autenticação e autorização.

Não devem ser registrados:

- JWT;
- ID Token;
- segredo;
- chave privada;
- senha;
- header `Authorization`;
- conteúdo completo de arquivos;
- credenciais de banco;
- dados pessoais desnecessários.

As mensagens retornadas ao usuário não devem conter:

- stack trace;
- comandos SQL;
- caminhos internos;
- versões detalhadas de componentes;
- nomes de secrets;
- detalhes que facilitem enumeração de contas.

### 3.4. Testes e Validação

- Criar testes unitários para as regras de negócio.

- Criar testes de integração utilizando PostgreSQL real por meio do Testcontainers.

- Testar migrations Flyway durante a inicialização da aplicação.

- Testar chamadas sem token, com token inválido e com token expirado.

- Testar cada endpoint com todos os perfis relevantes.

- Verificar respostas `401` para usuários não autenticados.

- Verificar respostas `403` para usuários autenticados sem permissão.

- Testar usuários inativos e não cadastrados.

- Testar valores ausentes, inválidos, negativos e excessivamente grandes.

- Testar upload vazio, acima do limite e com formato não permitido.

- Testar operações concorrentes de estoque.

- Validar que mensagens de erro não exponham informações internas.

- Executar análise estática de código.

- Executar análise de dependências.

- Executar scans de segredos e configurações inseguras.

- Executar scans das imagens de container.

- Realizar testes dinâmicos e testes de penetração antes de releases relevantes.

- Realizar testes de carga para endpoints e operações críticas.

Comandos mínimos antes de abrir uma Pull Request:

```bash
mvn -f backend/pom.xml clean verify
```

```bash
cd frontend
npm ci
npm audit --audit-level=critical
npm run build
```

Build das imagens:

```bash
docker build -t gestao-refeitorio-backend:test backend
docker build -t gestao-refeitorio-frontend:test frontend
```

### 3.5. Implantação e Monitoramento

- Manter ambientes separados para desenvolvimento e produção.

- Não compartilhar credenciais entre ambientes.

- Utilizar GitHub Secrets e GitHub Environment Secrets.

- Proteger as branches `develop` e `main`.

- Exigir Pull Request e revisão antes do merge.

- Não realizar deploy quando o CI estiver reprovado.

- Verificar imagens com Trivy antes da publicação.

- Utilizar tags imutáveis, como versão ou SHA do commit.

- Não depender de `latest` para identificar a versão implantada.

- Executar containers com usuários não privilegiados.

- Utilizar chaves SSH exclusivas para o deploy.

- Cadastrar previamente o `known_hosts` do servidor.

- Aplicar o princípio do menor privilégio aos workflows.

- Utilizar approval no GitHub Environment de produção.

- Executar health checks depois do deploy.

- Manter rollback automático para a última versão saudável.

- Monitorar logs, CPU, memória, disco, conexões do banco e reinicializações de containers.

- Configurar alertas para erros recorrentes, indisponibilidade e falhas de autenticação.

- Criar backups criptografados e armazenar cópias fora do servidor.

- Testar a restauração dos backups periodicamente.

- Atualizar dependências, Actions e imagens de container regularmente.

## 4. Boas Práticas Específicas para o Gestão de Refeitório

### 4.1. Gestão de Usuários

- Permitir login somente por meio do Google OAuth/OIDC configurado para a aplicação.

- Exigir cadastro prévio do e-mail do usuário.

- Validar se o usuário está ativo antes de emitir ou aceitar sua sessão.

- Restringir o gerenciamento de usuários ao perfil `ADMIN`.

- Impedir que o administrador desative a própria conta quando isso puder deixar o sistema sem administração.

- Registrar cadastros, edições, alterações de perfil e desativações.

- Revisar periodicamente usuários ativos e permissões.

- Desativar imediatamente contas que não devam mais acessar o sistema.

- Não permitir que o frontend altere o perfil efetivo do usuário.

### 4.2. Produtos e Estoque

- Restringir o cadastro e a alteração de produtos aos perfis autorizados.

- Validar quantidade, unidade de medida, origem, local e tipo de movimentação.

- Impedir valores nulos, negativos ou incompatíveis com a operação.

- Executar movimentações dentro de transações.

- Impedir saldo negativo quando essa for a regra de negócio aplicável.

- Registrar o responsável por cada entrada ou saída.

- Manter histórico de movimentações em ordem cronológica.

- Não apagar registros históricos para corrigir erros; preferir movimentação de ajuste devidamente auditada.

- Utilizar constraints no banco para preservar a consistência entre entrada, saída, origem, valor e tipo de saída.

### 4.3. Fotos e Arquivos

- Permitir anexos somente em movimentações existentes.

- Restringir o envio aos perfis autorizados.

- Validar tipo, assinatura e tamanho do arquivo.

- Não confiar no nome ou `Content-Type` informado pelo navegador.

- Controlar o volume armazenado.

- Proteger backups que contenham fotos.

- Definir política de retenção e exclusão.

- Avaliar migração para storage de objetos privado caso o volume de arquivos cresça.

### 4.4. Integração com Google

- Armazenar as credenciais OAuth somente em secrets ou variáveis protegidas.

- Configurar corretamente as origens e URLs de redirecionamento autorizadas.

- Não expor `GOOGLE_CLIENT_SECRET` no frontend.

- Validar o Client ID utilizado como audiência.

- Aplicar menor privilégio aos escopos solicitados.

- Não registrar o ID Token nos logs.

- Tratar indisponibilidade do Google sem expor detalhes internos.

### 4.5. CI/CD e Cadeia de Fornecimento

- Executar testes e scans em Pull Requests para `develop` e `main`.

- Manter o lockfile do frontend versionado.

- Utilizar instalação reproduzível com `npm ci`.

- Executar `mvn clean verify` no backend.

- Utilizar CodeQL para análise estática.

- Utilizar Dependency Review em Pull Requests.

- Utilizar Trivy para dependências, segredos, configurações e containers.

- Impedir publicação de imagens com vulnerabilidades críticas corrigíveis.

- Publicar somente a revisão que foi testada.

- Restringir a permissão `packages: write` aos workflows que realmente publicam imagens.

- Revisar alterações em `.github/workflows`, Dockerfiles e scripts de deploy com atenção especial.

- Fixar GitHub Actions por SHA como evolução da segurança da cadeia de fornecimento.

- Gerar SBOM e assinar imagens antes da implantação.

### 4.6. Auditoria e Conformidade

- Registrar ações administrativas e movimentações relevantes.

- Preservar autoria, data e resultado de cada operação.

- Definir período de retenção para logs e dados.

- Restringir acesso a logs e backups.

- Aplicar minimização de dados pessoais.

- Atender solicitações legítimas de correção ou tratamento de dados sem destruir registros necessários para auditoria.

- Manter documentação de incidentes e aceitações de risco.

- Revisar a conformidade com a LGPD e as políticas internas do IFPE.

## 5. Checklist de Pull Request

### Código

- [ ] A alteração não contém segredos ou dados reais.
- [ ] Todas as entradas possuem validação.
- [ ] As mensagens de erro não expõem detalhes internos.
- [ ] Os logs não contêm tokens ou dados sensíveis.
- [ ] As consultas são parametrizadas.
- [ ] Operações críticas são transacionais.
- [ ] Novos endpoints possuem autorização explícita.
- [ ] O frontend não é a única barreira de segurança.
- [ ] Novas variáveis foram adicionadas ao `.env.example`.

### Autenticação e autorização

- [ ] O endpoint sem token retorna `401`.
- [ ] O perfil sem permissão recebe `403`.
- [ ] Os perfis autorizados foram testados.
- [ ] O usuário inativo não consegue acessar.
- [ ] Nenhuma permissão depende apenas do DOM ou estado do frontend.

### Banco de dados

- [ ] Foi criada uma nova migration.
- [ ] Nenhuma migration aplicada foi alterada.
- [ ] Constraints e índices foram avaliados.
- [ ] O impacto em dados existentes foi analisado.
- [ ] A compatibilidade com rollback foi considerada.

### Testes e operação

- [ ] Os testes do backend passaram.
- [ ] A auditoria e o build do frontend passaram.
- [ ] As imagens foram construídas.
- [ ] Os scans de segurança passaram.
- [ ] A documentação foi atualizada.
- [ ] O plano de rollback foi definido quando necessário.

## 6. Recomendações Finais

- Promover capacitação contínua em segurança para a equipe.

- Revisar acessos, usuários e credenciais periodicamente.

- Manter um plano de resposta a incidentes.

- Realizar simulações de recuperação e restauração.

- Atualizar a modelagem de ameaças após mudanças relevantes.

- Revisar as práticas deste documento pelo menos a cada semestre.

- Corrigir prioritariamente as seguintes dívidas técnicas:

  - remover o PIN mestre do frontend;
  - retirar o JWT do `localStorage`;
  - eliminar o segredo JWT padrão;
  - parametrizar CORS e URLs por ambiente;
  - adicionar HTTPS e proxy reverso;
  - implementar rate limiting;
  - reforçar a validação dos uploads;
  - automatizar backups;
  - criar trilha de auditoria persistente;
  - assinar imagens e gerar SBOM.

- Registrar qualquer exceção de segurança com justificativa, responsável e prazo.

- Não desativar controles de segurança apenas para liberar uma entrega.

## 7. Conclusão

O desenvolvimento seguro do sistema **Gestão de Refeitório** é essencial para preservar os dados pessoais, a integridade do estoque, a rastreabilidade das movimentações e a continuidade das atividades do refeitório.

A aplicação das práticas apresentadas neste guia contribui para que segurança seja tratada durante todo o ciclo de desenvolvimento, desde o planejamento até a operação em produção.

A combinação de autenticação institucional, autorização no backend, validação de dados, testes automatizados, análise de dependências, scans de segurança, containers não privilegiados e deploy controlado permite construir uma solução mais confiável e resistente a falhas e ataques.

Este documento deve permanecer atualizado e ser utilizado como referência obrigatória durante o desenvolvimento, a revisão de código e a implantação de novas versões.