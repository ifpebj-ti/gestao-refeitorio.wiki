# 1. Introdução

Este guia tem como objetivo estabelecer boas práticas de desenvolvimento seguro para o **Sistema de Gestão de Refeitório do IFPE Campus Belo Jardim**.

A aplicação será responsável pelo armazenamento e gerenciamento de informações relacionadas ao estoque da cozinha, incluindo produtos, movimentações de entrada e saída, valores, produção interna, notas, documentos e informações de usuários.

Considerando que o sistema armazenará dados institucionais e informações relacionadas às operações realizadas pelos usuários, é necessário garantir a **confidencialidade, integridade, disponibilidade, autenticidade e rastreabilidade** das informações durante todo o ciclo de vida da aplicação.

As práticas descritas neste documento deverão orientar as etapas de planejamento, desenvolvimento, testes, implantação e manutenção da aplicação, buscando reduzir vulnerabilidades e prevenir acessos, alterações ou exposições não autorizadas.

---

# 2. Princípios Fundamentais de Segurança da Informação

As práticas de segurança adotadas no projeto deverão considerar os seguintes princípios:

- **Confidencialidade:** garantir que somente usuários devidamente autorizados tenham acesso às informações e funcionalidades do sistema.
- **Integridade:** garantir que produtos, movimentações, valores, documentos e demais informações não sejam alterados de maneira indevida.
- **Disponibilidade:** assegurar que a aplicação e seus dados estejam disponíveis aos usuários autorizados sempre que necessário.
- **Autenticidade:** garantir que os usuários e serviços envolvidos sejam corretamente identificados e autenticados.
- **Auditabilidade:** registrar ações relevantes realizadas no sistema, possibilitando rastrear alterações e identificar os responsáveis pelas operações.
- **Princípio do menor privilégio:** conceder a cada usuário apenas as permissões necessárias para realizar suas funções.
- **Defesa em profundidade:** aplicar diferentes mecanismos de segurança em diferentes camadas da aplicação, evitando que uma única falha comprometa todo o sistema.

---

# 3. Referências de Segurança

As práticas descritas neste guia serão orientadas principalmente pelos seguintes referenciais:

- **Microsoft Security Development Lifecycle (SDL):** abordagem de desenvolvimento que incorpora segurança ao longo de todo o ciclo de vida do software.
- **OWASP:** referência para identificação e prevenção das principais vulnerabilidades encontradas em aplicações web.
- **OWASP Top 10:** conjunto das categorias de riscos mais relevantes em aplicações web.
- **STRIDE:** metodologia utilizada na modelagem de ameaças do sistema.
- **CVSS (Common Vulnerability Scoring System):** sistema utilizado para classificar a severidade das vulnerabilidades encontradas.

Essas referências serão utilizadas de forma complementar durante o desenvolvimento do sistema.

---

# 4. Boas Práticas por Etapa de Desenvolvimento

## 4.1 Planejamento e Requisitos

A segurança deverá ser considerada desde a definição dos requisitos do sistema.

Devem ser adotadas as seguintes práticas:

- identificar os diferentes perfis de usuários do sistema;
- definir previamente as permissões associadas a cada perfil;
- utilizar **RBAC (Role-Based Access Control)** para controle de acesso baseado em papéis;
- identificar quais informações possuem maior nível de sensibilidade;
- definir requisitos de autenticação e autorização;
- realizar modelagem de ameaças utilizando STRIDE;
- considerar riscos relacionados ao OWASP Top 10;
- identificar operações que precisam de rastreabilidade;
- definir quais ações deverão ser registradas nos logs;
- avaliar riscos associados ao armazenamento de documentos;
- definir políticas para tratamento e retenção de dados;
- aplicar o princípio do menor privilégio;
- revisar periodicamente os requisitos de segurança.

Entre os principais riscos que deverão ser considerados estão:

- acesso não autorizado;
- acesso direto a páginas através da URL;
- violação ou adulteração de tokens;
- alteração indevida de parâmetros;
- SQL Injection;
- IDOR;
- upload inseguro de arquivos;
- exposição de dados;
- escalonamento de privilégios;
- indisponibilidade causada por excesso de requisições.

---

## 4.2 Arquitetura e Design

A arquitetura deverá favorecer a separação de responsabilidades entre os diferentes componentes da aplicação.

A estrutura prevista será composta principalmente por:

- Frontend Web;
- Backend API;
- Banco de Dados;
- Armazenamento de documentos.

Deverão ser aplicadas as seguintes boas práticas:

- separar frontend, backend e banco de dados;
- nunca utilizar o frontend como única camada de segurança;
- realizar validações de autorização obrigatoriamente no backend;
- proteger endpoints privados;
- implementar autenticação segura;
- validar tokens em todas as rotas protegidas;
- adotar comunicação utilizando HTTPS;
- manter o banco de dados sem exposição pública sempre que possível;
- restringir acesso ao banco somente aos serviços que realmente necessitem;
- definir regras de autorização para acesso aos documentos;
- evitar exposição direta de diretórios;
- impedir acesso a recursos apenas pela alteração manual da URL;
- utilizar identificadores adequados para recursos;
- separar ambientes de desenvolvimento, testes e produção;
- evitar armazenamento de secrets diretamente no código;
- aplicar o princípio do menor privilégio entre serviços.

A aplicação deverá considerar as ameaças identificadas através da modelagem STRIDE antes da implementação das funcionalidades.

---

## 4.3 Desenvolvimento

Durante o desenvolvimento deverão ser utilizadas práticas que reduzam a introdução de vulnerabilidades no código.

### 4.3.1 Validação de Entradas

Todos os dados recebidos pelo backend deverão ser considerados potencialmente inseguros.

Deverão ser validados:

- tipos dos dados;
- tamanho;
- formato;
- limites mínimos e máximos;
- campos obrigatórios;
- valores permitidos.

Por exemplo, uma movimentação de estoque não deverá aceitar:

```json
{
  "quantidade": -5000
}
```

caso a regra de negócio não permita valores negativos.

Não se deve confiar apenas nas validações realizadas pelo frontend.

---

### 4.3.2 Proteção contra SQL Injection

As consultas ao banco de dados deverão utilizar:

- queries parametrizadas;
- prepared statements;
- ORMs confiáveis.

Deve-se evitar a montagem manual de consultas utilizando valores enviados diretamente pelo usuário.

Exemplo inseguro:

```text
SELECT * FROM usuarios WHERE email = ' + emailUsuario + '
```

A aplicação deverá utilizar mecanismos que separem os comandos SQL dos valores fornecidos pelo usuário.

---

### 4.3.3 Prevenção contra XSS

Dados enviados pelos usuários não deverão ser renderizados diretamente na aplicação sem tratamento.

Deverão ser adotadas:

- validação das entradas;
- escape de saída;
- sanitização de conteúdo quando necessário;
- uso adequado dos mecanismos de segurança disponibilizados pelo framework.

---

### 4.3.4 Autenticação

O sistema deverá possuir mecanismos seguros de autenticação.

Entre as práticas recomendadas estão:

- armazenamento de senhas utilizando algoritmos adequados de hash;
- utilização de salt;
- nunca armazenar senha em texto puro;
- limitar tentativas consecutivas de login;
- utilizar sessões ou tokens com tempo de expiração;
- invalidar sessões quando necessário;
- não registrar senhas em logs;
- não transmitir senha através da URL.

Quando utilizados tokens JWT, deverão ser verificadas informações como:

- assinatura;
- expiração;
- emissor;
- usuário;
- permissões associadas.

Tokens inválidos, expirados ou adulterados deverão ser rejeitados.

---

### 4.3.5 Autorização e Controle de Acesso

Toda funcionalidade restrita deverá possuir controle de acesso no backend.

Por exemplo, ocultar um botão administrativo no frontend não é suficiente para impedir que um usuário tente acessar:

```text
/admin
```

ou:

```text
/api/admin/usuarios
```

O servidor deverá verificar as permissões do usuário antes de realizar qualquer ação.

Devem ser prevenidos cenários como:

- acesso direto através de URL;
- Forced Browsing;
- alteração de ID na URL;
- IDOR;
- acesso de usuário comum a funcionalidades administrativas;
- alteração indevida do próprio perfil;
- alteração do perfil de outros usuários sem autorização.

Quando o usuário possuir autenticação, mas não possuir permissão para determinada ação, a API deverá retornar uma resposta adequada, como:

```text
403 Forbidden
```

---

### 4.3.6 Proteção de Tokens

Os tokens utilizados para autenticação deverão:

- possuir expiração;
- ser assinados;
- ser validados pelo backend;
- não ser enviados através de parâmetros de URL;
- não aparecer em logs;
- não ser armazenados de forma insegura;
- ser invalidados quando aplicável.

Tentativas de utilização de token adulterado deverão resultar em erro de autenticação.

---

### 4.3.7 Upload de Arquivos

Como o sistema permitirá armazenamento de notas e documentos, o upload deverá possuir controles específicos.

Deverão ser aplicadas as seguintes práticas:

- limitar tamanho máximo dos arquivos;
- limitar extensões aceitas;
- validar o tipo real do arquivo;
- gerar nomes internos seguros para os arquivos;
- impedir execução dos arquivos enviados;
- impedir acesso direto a diretórios de armazenamento;
- verificar autorização antes do download;
- evitar utilizar o nome enviado pelo usuário diretamente como caminho;
- impedir Path Traversal.

Exemplos de entradas que devem ser tratadas:

```text
../../../arquivo
```

ou:

```text
../documentos/segredo.pdf
```

O sistema não deverá permitir que usuários utilizem caminhos manipulados para acessar arquivos internos.

---

#### 4.3.8 Tratamento de Erros

Mensagens de erro apresentadas ao usuário não deverão expor informações internas como:

- queries SQL;
- stack traces;
- tokens;
- senhas;
- chaves;
- caminhos internos do servidor;
- configurações de infraestrutura.

Exemplo inadequado:

```text
Erro PostgreSQL:
password authentication failed for user postgres
at /app/database/config.ts:40
```

Para o usuário poderá ser apresentada uma mensagem genérica:

```text
Não foi possível concluir a operação.
```

Os detalhes técnicos poderão ser armazenados de forma segura nos logs.

---

#### 4.3.9 Gestão de Secrets

Informações sensíveis não deverão ser armazenadas diretamente no código-fonte.

Isso inclui:

- senha do banco;
- JWT_SECRET;
- tokens;
- chaves de APIs;
- credenciais;
- chaves privadas.

Essas informações deverão ser armazenadas através de:

- variáveis de ambiente;
- secrets do ambiente de CI/CD;
- soluções específicas de gerenciamento de secrets, quando disponíveis.

Arquivos como:

```text
.env
```

não deverão ser enviados ao repositório.

O `.gitignore` deverá conter:

```text
.env
.env.local
.env.production
```

---

#### 4.3.10 CORS

O backend deverá possuir uma política de CORS restritiva.

Deve-se evitar configurações amplas como:

```text
Access-Control-Allow-Origin: *
```

quando a aplicação não necessitar permitir acesso de qualquer origem.

Devem ser configurados apenas os domínios autorizados.

---

# 5. Segurança das Dependências

As bibliotecas utilizadas pela aplicação deverão ser constantemente verificadas.

Não deverão ser utilizadas dependências:

- sem manutenção;
- com vulnerabilidades conhecidas sem mitigação;
- provenientes de fontes não confiáveis;
- desnecessárias para o funcionamento da aplicação.

O projeto utilizará o **Dependabot** para monitorar as dependências do repositório.

Deverá existir o arquivo:

```text
.github/dependabot.yml
```

O Dependabot será utilizado para:

- identificar dependências desatualizadas;
- informar vulnerabilidades conhecidas;
- sugerir atualizações;
- abrir Pull Requests de atualização quando configurado.

As atualizações deverão ser revisadas e testadas antes de serem incorporadas à aplicação.

---

# 6. Análise Estática de Segurança

O projeto poderá utilizar o **Horusec** para auxiliar na identificação automática de possíveis vulnerabilidades durante o desenvolvimento.

A análise poderá verificar problemas como:

- credenciais expostas;
- secrets presentes no código;
- padrões de código inseguros;
- configurações inseguras;
- possíveis vulnerabilidades em diferentes linguagens e tecnologias.

O Horusec poderá ser executado:

- localmente durante o desenvolvimento;
- antes da criação de Pull Requests;
- através do pipeline CI/CD.

A descoberta de uma vulnerabilidade deverá gerar uma análise antes da integração do código à branch principal.

---

# 7. Testes e Validação

A aplicação deverá possuir testes funcionais e de segurança antes de sua disponibilização.

### 7.1 Testes de Controle de Acesso

Deverão ser realizados testes verificando:

- acesso sem autenticação;
- acesso com token expirado;
- acesso com token adulterado;
- acesso com perfil incorreto;
- acesso direto pela URL;
- alteração de identificadores;
- tentativa de acessar registros pertencentes a outro contexto;
- tentativa de executar funcionalidades administrativas.

---

## 7.2 Testes de Validação de Dados

Deverão ser testadas entradas:

- vazias;
- excessivamente grandes;
- negativas;
- fora do formato esperado;
- contendo caracteres especiais;
- contendo comandos potencialmente maliciosos.

Exemplo:

```json
{
  "produto": "' OR 1=1 --"
}
```

O sistema deverá tratar essas entradas sem permitir execução de comandos ou alteração indevida do banco.

---

## 7.3 Testes de Upload

Deverão ser realizados testes com:

- arquivo acima do tamanho permitido;
- extensão não permitida;
- arquivo com nome malicioso;
- tentativa de Path Traversal;
- tentativa de acesso a documento de outro usuário;
- arquivo vazio;
- arquivos com tipo diferente de sua extensão.

---

## 7.4 Testes de Carga

O **k6** poderá ser utilizado para realizar testes de carga e avaliar o comportamento da aplicação com múltiplos usuários simultâneos.

Os testes poderão envolver operações como:

```text
Login
   ↓
Consultar produtos
   ↓
Consultar estoque
   ↓
Registrar movimentação
   ↓
Consultar relatório
```

Deverão ser monitorados:

- tempo médio de resposta;
- percentis de latência;
- taxa de erro;
- número de requisições;
- usuários simultâneos;
- comportamento do banco de dados;
- estabilidade da API.

O k6 não será utilizado como mecanismo de proteção contra ataques DDoS, mas como ferramenta para verificar o comportamento da aplicação sob carga.

---

# 8. Classificação das Vulnerabilidades

As vulnerabilidades identificadas durante os testes poderão ser classificadas utilizando o **CVSS**.

A classificação permitirá priorizar as correções.

| Pontuação | Classificação |
|---|---|
| 0.0 | Nenhuma |
| 0.1 – 3.9 | Baixa |
| 4.0 – 6.9 | Média |
| 7.0 – 8.9 | Alta |
| 9.0 – 10.0 | Crítica |

Vulnerabilidades classificadas como críticas ou altas deverão possuir prioridade de correção antes da disponibilização de novas versões.

O CVSS deverá ser aplicado após a confirmação da vulnerabilidade e não diretamente sobre ameaças hipotéticas identificadas durante a modelagem STRIDE.

---

# 9. Containerização

A aplicação deverá ser containerizada utilizando **Docker**, permitindo padronizar seu ambiente de execução.

A arquitetura poderá ser dividida inicialmente nos seguintes containers:

```text
Frontend
    |
    v
Backend API
    |
    v
PostgreSQL
```

O ambiente poderá utilizar **Docker Compose** para gerenciar os serviços.

As seguintes práticas deverão ser adotadas:

- utilizar imagens oficiais ou confiáveis;
- evitar imagens desnecessariamente grandes;
- preferir imagens minimalistas;
- não executar aplicações como root quando não for necessário;
- não armazenar secrets dentro da imagem;
- não enviar `.env` para a imagem;
- utilizar `.dockerignore`;
- manter imagens atualizadas;
- definir portas explicitamente;
- utilizar volumes para dados persistentes;
- limitar exposição de serviços;
- não expor o PostgreSQL publicamente em produção;
- utilizar redes internas entre containers;
- verificar vulnerabilidades nas imagens utilizadas.

---

# 10. Banco de Dados

O banco de dados deverá seguir práticas específicas de segurança.

Devem ser aplicadas:

- credenciais próprias para a aplicação;
- senha forte;
- restrição de acesso por rede;
- princípio do menor privilégio;
- backups periódicos;
- queries parametrizadas;
- validação de entradas;
- registro de operações importantes;
- proteção contra acesso externo desnecessário;
- criptografia de conexão quando aplicável.

O usuário utilizado pela aplicação não deverá possuir permissões administrativas além das necessárias.

---

# 11. Logs e Auditoria

O sistema deverá registrar ações relevantes para possibilitar rastreabilidade.

Podem ser registrados:

- identificação do usuário;
- ação realizada;
- data e horário;
- recurso alterado;
- identificador da requisição;
- resultado da operação.

Por exemplo:

```text
2026-09-15 09:20
Usuário: 17
Ação: SAIDA_ESTOQUE
Produto: 32
Quantidade: 5
```

Não deverão ser armazenados nos logs:

- senhas;
- tokens JWT completos;
- chaves privadas;
- credenciais de banco;
- informações sigilosas desnecessárias.

Entre as operações que deverão possuir maior rastreabilidade estão:

- cadastro e alteração de produtos;
- entradas no estoque;
- saídas do estoque;
- exclusões;
- alterações de valores;
- upload de documentos;
- validação de notas;
- alterações de usuários ou permissões.

---

# 12. Backup e Recuperação

O sistema deverá possuir estratégia de backup principalmente para:

- banco de dados;
- documentos armazenados;
- configurações relevantes.

O processo deverá considerar:

- periodicidade de backup;
- retenção dos arquivos;
- armazenamento seguro;
- proteção contra acesso não autorizado;
- teste de restauração.

Um backup que nunca foi testado não deve ser considerado garantia de recuperação.

Deverão ser realizados testes periódicos para verificar se as informações podem ser restauradas corretamente.

---

# 13. CI/CD

O processo de integração e entrega contínua deverá incluir verificações automáticas sempre que possível.

Um fluxo recomendado é:

```text
Commit
   ↓
Pull Request
   ↓
Lint
   ↓
Testes
   ↓
Horusec
   ↓
Verificação de Dependências
   ↓
Build da Imagem Docker
   ↓
Aprovação
   ↓
Merge
   ↓
Deploy
```

Commits com falhas críticas de segurança deverão impedir a continuidade do pipeline até que o problema seja analisado e tratado.

---

# 14. Boas Práticas Específicas para o Sistema de Estoque

## 14.1 Gestão de Usuários

O sistema deverá possuir perfis de acesso adequados às responsabilidades dos usuários.

Exemplos:

- Administrador;
- Nutricionista;
- Responsável pelo estoque;
- Usuário de consulta.

As permissões deverão ser definidas conforme o papel de cada usuário.

Um usuário não deverá obter acesso administrativo apenas alterando informações no frontend ou na requisição.

---

## 14.2 Controle de Estoque

As movimentações de entrada e saída deverão possuir validações específicas.

Deverão ser verificadas:

- existência do produto;
- quantidade válida;
- usuário responsável;
- tipo da movimentação;
- data da movimentação;
- saldo disponível.

O sistema deverá impedir, quando aplicável:

- saída superior ao estoque disponível;
- quantidade negativa;
- alteração não autorizada de movimentações;
- exclusão sem rastreabilidade.

---

## 14.3 Produção Interna

Os produtos provenientes da produção interna do campus deverão possuir informações rastreáveis, como:

- produto;
- quantidade;
- setor de origem;
- data;
- responsável;
- documento associado quando aplicável.

Alterações nesses registros deverão respeitar as permissões dos usuários.

---

## 14.4 Notas e Documentos

As notas recebidas deverão possuir acesso restrito aos usuários autorizados.

O sistema deverá:

- validar os documentos enviados;
- controlar os usuários que podem consultar os documentos;
- registrar alterações relevantes;
- impedir acesso através de manipulação da URL;
- impedir acesso direto ao diretório de armazenamento;
- registrar quando uma nota for validada pelo nutricionista.

A validação de uma nota deverá armazenar informações como:

- usuário responsável;
- data;
- horário;
- status.

---

## 14.5 Relatórios

Os relatórios deverão respeitar as permissões dos usuários.

O sistema deverá evitar:

- exposição de informações não autorizadas;
- consultas excessivamente pesadas;
- geração ilimitada de relatórios;
- exposição de dados internos além do necessário.

Caso existam relatórios exportáveis, os arquivos deverão respeitar as mesmas regras de autorização utilizadas pela aplicação.

---

# 15. Implantação e Monitoramento

Durante a implantação deverão ser seguidas as seguintes práticas:

- utilizar ambientes separados para desenvolvimento e produção;
- utilizar HTTPS;
- utilizar containers Docker;
- restringir portas desnecessárias;
- manter banco de dados protegido;
- utilizar variáveis de ambiente;
- proteger secrets;
- manter dependências atualizadas;
- manter imagens Docker atualizadas;
- habilitar logs;
- monitorar erros da aplicação;
- monitorar tentativas de acesso não autorizado;
- realizar backups;
- realizar testes de restauração;
- revisar periodicamente os acessos.

---

## 16. Recomendações Finais

Recomenda-se que a segurança seja tratada como uma responsabilidade contínua durante todo o desenvolvimento e manutenção da aplicação.

A equipe deverá:

- revisar periodicamente a modelagem de ameaças;
- atualizar dependências regularmente;
- acompanhar alertas do Dependabot;
- executar análises com Horusec;
- realizar testes de autorização;
- monitorar logs;
- manter backups;
- revisar permissões dos usuários;
- corrigir vulnerabilidades de acordo com a severidade;
- revisar este guia sempre que houver alterações significativas na arquitetura.

A adição de uma nova funcionalidade deverá considerar também seus impactos de segurança antes de sua disponibilização.

---

## 17. Conclusão

O desenvolvimento seguro do **Sistema de Controle de Estoque da Cozinha do IFPE Campus Belo Jardim** é essencial para garantir que as informações institucionais, movimentações de estoque, documentos e dados dos usuários sejam tratados de maneira adequada.

A aplicação das boas práticas descritas neste guia permite incorporar segurança desde as etapas iniciais do projeto, reduzindo a possibilidade de vulnerabilidades relacionadas a autenticação, autorização, exposição de informações, manipulação de dados e indisponibilidade do sistema.

A utilização conjunta da **modelagem de ameaças STRIDE**, da classificação de vulnerabilidades através do **CVSS**, da análise de código com **Horusec**, do monitoramento de dependências com **Dependabot**, dos testes de carga com **k6** e da containerização através do **Docker** estabelece uma base para o desenvolvimento de uma aplicação mais segura, confiável e sustentável.

O guia deverá ser revisado ao longo do projeto conforme novas funcionalidades, tecnologias e riscos forem identificados.