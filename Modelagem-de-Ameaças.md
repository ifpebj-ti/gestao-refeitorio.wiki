# 1. Introdução

A modelagem de ameaças é uma etapa fundamental no desenvolvimento seguro de sistemas, pois permite identificar, analisar e mitigar possíveis riscos de segurança ainda nas fases iniciais do projeto.

Neste documento, será utilizada a metodologia **STRIDE**, que classifica as ameaças em seis categorias:

- **S — Spoofing:** falsificação de identidade;
- **T — Tampering:** manipulação de dados;
- **R — Repudiation:** repúdio de ações;
- **I — Information Disclosure:** divulgação indevida de informações;
- **D — Denial of Service:** negação de serviço;
- **E — Elevation of Privilege:** elevação de privilégio.

A modelagem será aplicada ao **Sistema de Controle de Estoque da Cozinha do IFPE Campus Belo Jardim**, considerando seus principais componentes, fluxos de dados, usuários, banco de dados, documentos armazenados e mecanismos de autenticação.

A ferramenta **OWASP Threat Dragon** poderá ser utilizada para representar visualmente a arquitetura do sistema e associar as ameaças aos seus respectivos componentes.

---

# 2. Diagrama de Modelagem de Ameaças

A seguir, apresenta-se o diagrama de modelagem de ameaças:
<img width="1645" height="956" alt="diagrama" src="https://github.com/user-attachments/assets/02290b5e-f82b-409b-8e96-84dfe6b9888d" />

---

# 3. Identificação dos Componentes do Sistema

A modelagem de ameaças do sistema inicia-se com a identificação dos principais componentes que compõem sua arquitetura.

Os elementos foram organizados de forma a representar os papéis e as interações mais relevantes para o funcionamento e a segurança da aplicação.

### Usuário

Representa os diferentes perfis que poderão acessar o sistema, como:

- administrador;
- nutricionista;
- responsável pelo estoque;
- usuário de consulta.

Os usuários poderão realizar operações de acordo com suas respectivas permissões.

### Frontend Web

Camada de apresentação da aplicação, acessada através do navegador.

Será responsável por:

- exibir informações;
- coletar dados;
- realizar autenticação;
- cadastrar produtos;
- registrar entradas e saídas;
- consultar estoque;
- acessar relatórios;
- enviar documentos;
- consultar notas.

O frontend se comunicará com o backend através de requisições HTTP/HTTPS.

### Backend API

Componente responsável pela lógica de negócio da aplicação.

Será responsável por:

- autenticação;
- autorização;
- validação de tokens;
- validação dos dados recebidos;
- controle de permissões;
- registro das movimentações de estoque;
- gerenciamento de documentos;
- geração de relatórios;
- comunicação com o banco de dados.

## Banco de Dados PostgreSQL

Componente responsável pelo armazenamento persistente das informações do sistema.

Entre os dados armazenados estão:

- usuários;
- produtos;
- categorias;
- entradas;
- saídas;
- movimentações;
- valores;
- informações de produção interna;
- notas;
- permissões;
- registros de auditoria.

## Armazenamento de Documentos

Componente responsável pelo armazenamento dos arquivos enviados para o sistema.

Podem ser armazenados:

- notas;
- comprovantes;
- documentos relacionados ao recebimento de alimentos;
- documentos da produção interna;
- outros arquivos administrativos.

---

# 4. Análise de Ameaças — STRIDE

## 4.1 S — Spoofing (Falsificação de Identidade)

Ocorre quando um agente malicioso consegue se passar por outro usuário ou sistema, geralmente com o objetivo de obter acesso não autorizado.

| Ameaça | Componente Impactado | Mitigação |
|---|---|---|
| Acesso utilizando credenciais roubadas | Usuário | Armazenamento seguro de senhas, bloqueio após tentativas inválidas e autenticação segura |
| Uso de sessão ou token roubado | Frontend / Backend | Tokens com expiração, HTTPS e armazenamento seguro |
| Uso de token expirado | Backend API | Verificar a validade e expiração do token em todas as requisições protegidas |
| Uso de token adulterado | Backend API | Validar assinatura do token antes de aceitar a requisição |
| Tentativas automatizadas de login | Backend API | Rate limiting e bloqueio temporário após múltiplas tentativas |
| Usuário se passando por outro perfil | Backend API | Validação do usuário autenticado e das permissões associadas ao token |

---

## 4.2 T — Tampering (Manipulação de Dados)

Envolve a modificação não autorizada de informações em trânsito ou armazenadas no sistema.

| Ameaça | Componente Impactado | Mitigação |
|---|---|---|
| Alteração de dados enviados pelo frontend | Backend API | Validar todas as informações recebidas no backend |
| Manipulação da quantidade de produtos | Backend API | Aplicar regras de negócio e validar valores mínimos e máximos |
| Registro de quantidade negativa | Backend API | Rejeitar valores inválidos |
| Alteração manual do valor de um produto | Backend API | Validar permissões e regras de negócio |
| Alteração de ID na requisição | Backend API | Validar existência do recurso e autorização do usuário |
| SQL Injection | Backend / Banco de Dados | Utilizar queries parametrizadas, prepared statements ou ORM |
| Manipulação de movimentações já registradas | Banco de Dados | Controle de acesso, logs e auditoria |
| Alteração indevida de notas | Backend / Documentos | Controle de permissões e registro das alterações |
| Substituição de arquivo armazenado | Armazenamento de Documentos | Utilizar identificadores únicos, controle de acesso e auditoria |
| Path Traversal | Armazenamento de Documentos | Validar nomes de arquivos e impedir caminhos manipulados |

---

## 4.3 R — Repudiation (Repúdio)

Refere-se à situação em que um usuário nega ter realizado determinada ação devido à ausência de registros ou evidências suficientes.

| Ameaça | Componente Impactado | Mitigação |
|---|---|---|
| Usuário negar que registrou uma entrada | Backend / Banco | Registrar usuário, data e horário |
| Usuário negar que registrou uma saída | Backend / Banco | Criar logs de auditoria |
| Nutricionista negar que validou uma nota | Backend / Documentos | Registrar responsável, data e horário da validação |
| Usuário negar alteração de produto | Banco de Dados | Registrar histórico de alterações |
| Exclusão de informação sem rastreabilidade | Backend / Banco | Utilizar logs de exclusão e, quando aplicável, exclusão lógica |
| Falta de rastreabilidade nas requisições | Backend API | Registrar ID do usuário, ação, timestamp e identificador da requisição |

Os logs não deverão armazenar informações sensíveis como:

- senhas;
- tokens completos;
- chaves privadas;
- credenciais do banco.

---

## 4.4 I — Information Disclosure (Divulgação de Informações)

Ocorre quando dados são expostos a usuários ou sistemas que não deveriam possuir acesso.

| Ameaça | Componente Impactado | Mitigação |
|---|---|---|
| Acesso a página administrativa digitando a URL | Frontend / Backend | Validar permissões no backend |
| Acesso direto a documentos sem autorização | Backend / Armazenamento | Exigir autenticação e autorização antes do download |
| Alteração de ID na URL para acessar outro registro | Backend API | Validar autorização sobre cada recurso |
| IDOR | Backend API | Verificar se o usuário possui acesso ao recurso solicitado |
| Exposição de token na URL | Frontend | Nunca transmitir tokens através de query string |
| Senhas armazenadas em texto puro | Banco de Dados | Utilizar hash seguro com salt |
| Banco de dados exposto publicamente | Banco de Dados | Restringir acesso por rede |
| Exposição de mensagens internas de erro | Backend API | Retornar mensagens genéricas e registrar detalhes apenas nos logs |
| Exposição de diretórios | Servidor / Armazenamento | Impedir listagem de diretórios e acesso direto |
| Vazamento de documentos | Armazenamento | Controle de acesso, validação de autorização e proteção dos arquivos |

Um cenário especialmente importante para este sistema é o **Forced Browsing**, no qual um usuário tenta acessar manualmente rotas que não deveriam estar disponíveis para seu perfil.

Exemplo:

```text
/admin
/admin/usuarios
/documentos/10
/estoque/movimentacoes/25
```

A ausência de um botão na interface não deve ser considerada uma medida de segurança.

A autorização deverá ser realizada obrigatoriamente no backend.

---

## 4.5 D — Denial of Service (Negação de Serviço)

São ações que podem tornar a aplicação indisponível ou degradar seu funcionamento.

| Ameaça | Componente Impactado | Mitigação |
|---|---|---|
| Grande quantidade de requisições simultâneas | Backend API | Rate limiting e monitoramento |
| Muitas tentativas de login | Backend API | Limitar tentativas e aplicar bloqueio temporário |
| Upload de arquivos muito grandes | Backend / Armazenamento | Definir limite máximo de tamanho |
| Upload repetitivo de arquivos | Backend / Armazenamento | Limitar frequência de uploads |
| Consultas muito pesadas | Banco de Dados | Utilizar índices, paginação e otimização de queries |
| Geração repetitiva de relatórios | Backend API | Limitar chamadas e otimizar consultas |
| Grande número de usuários simultâneos | Aplicação | Realizar testes de carga |
| Consumo excessivo de recursos do banco | Banco de Dados | Monitoramento e limites de conexão |

O **k6** poderá ser utilizado para testes de carga e avaliação do comportamento da aplicação sob diferentes volumes de requisição.

---

## 4.6 E — Elevation of Privilege (Elevação de Privilégio)

Ocorre quando um usuário obtém permissões superiores às que deveria possuir.

| Ameaça | Componente Impactado | Mitigação |
|---|---|---|
| Usuário comum acessar funcionalidade administrativa | Backend API | Implementar RBAC e validação de permissões |
| Alteração de informações no frontend para exibir botão administrativo | Frontend | Nunca confiar no frontend para controle de acesso |
| Alteração do perfil através do payload | Backend API | Ignorar campos de privilégio não autorizados |
| Alteração de ID para editar registro sem permissão | Backend API | Validar autorização sobre o recurso |
| Usuário comum cadastrar administrador | Backend API | Restringir endpoint a perfis administrativos |
| Usuário alterar sua própria role | Backend API | Impedir alteração de permissões pelo próprio usuário |
| Usuário acessar rota protegida digitando a URL | Backend API | Validar autorização em todas as rotas protegidas |

---

# 5. Ameaças Prioritárias

Com base na análise STRIDE, algumas ameaças deverão receber prioridade durante o desenvolvimento.

| ID | Ameaça | Categoria STRIDE | Prioridade |
|---|---|---|---|
| AME-01 | Acesso administrativo pela URL | Information Disclosure / Elevation of Privilege | Alta |
| AME-02 | Alteração de ID para acessar outro recurso | Information Disclosure / Elevation of Privilege | Alta |
| AME-03 | Uso de token inválido ou adulterado | Spoofing | Crítica |
| AME-04 | Elevação indevida de privilégio | Elevation of Privilege | Crítica |
| AME-05 | SQL Injection | Tampering | Crítica |
| AME-06 | Manipulação de quantidade de estoque | Tampering | Alta |
| AME-07 | Upload de arquivo malicioso | Tampering | Alta |
| AME-08 | Download de documento sem autorização | Information Disclosure | Alta |
| AME-09 | Dependência com vulnerabilidade crítica | Tampering / Elevation of Privilege | Crítica |
| AME-10 | Sobrecarga da API | Denial of Service | Média/Alta |
| AME-11 | Falta de auditoria nas movimentações | Repudiation | Média |
| AME-12 | Vazamento de informações através de logs | Information Disclosure | Alta |

---

# 6. Validação das Ameaças

As ameaças identificadas deverão ser validadas através de testes durante o desenvolvimento.

O processo poderá seguir o seguinte fluxo:

```text
Identificação da ameaça
        ↓
       STRIDE
        ↓
Definição do cenário de teste
        ↓
Execução do teste
        ↓
Vulnerabilidade encontrada?
        ↓
       Sim
        ↓
Classificação da severidade
        ↓
       CVSS
        ↓
Correção / Mitigação
```

A identificação de uma ameaça não significa necessariamente que exista uma vulnerabilidade implementada.

O **CVSS** deverá ser utilizado somente após a confirmação de uma vulnerabilidade real.

---

# 7. Classificação de Vulnerabilidades com CVSS

O **Common Vulnerability Scoring System (CVSS)** será utilizado para classificar a severidade das vulnerabilidades encontradas.

| Pontuação CVSS | Severidade |
|---|---|
| 0.0 | Nenhuma |
| 0.1 – 3.9 | Baixa |
| 4.0 – 6.9 | Média |
| 7.0 – 8.9 | Alta |
| 9.0 – 10.0 | Crítica |

Durante a análise deverão ser considerados fatores como:

- possibilidade de exploração pela rede;
- complexidade do ataque;
- necessidade de autenticação;
- privilégios necessários;
- interação do usuário;
- impacto na confidencialidade;
- impacto na integridade;
- impacto na disponibilidade.

---

# 8. Ferramentas de Apoio à Segurança

## 8.1 Horusec

O **Horusec** poderá ser utilizado para análise estática de segurança do código-fonte.

Poderá auxiliar na identificação de:

- secrets expostos;
- credenciais no código;
- configurações inseguras;
- padrões de código potencialmente vulneráveis.

---

## 8.2 Dependabot

O projeto utilizará o **GitHub Dependabot** para monitoramento das dependências utilizadas pela aplicação.

Serão utilizados:

- Dependabot Alerts;
- Dependabot Security Updates;
- Dependabot Version Updates;
- monitoramento de dependências npm;
- monitoramento das imagens Docker.

Será estabelecido como critério de segurança:

> **A branch principal do projeto deverá possuir zero vulnerabilidades críticas abertas identificadas pelo Dependabot.**

O arquivo de configuração será mantido em:

```text
.github/dependabot.yml
```

Vulnerabilidades críticas deverão ser corrigidas antes da aprovação da versão.

---

## 8.3 k6

O **k6** poderá ser utilizado para testes de carga.

Os testes poderão avaliar:

- quantidade de usuários simultâneos;
- tempo de resposta;
- taxa de erro;
- estabilidade da API;
- comportamento do banco de dados;
- desempenho em operações críticas.

O k6 será utilizado como ferramenta de validação de desempenho e disponibilidade, e não como mecanismo direto de prevenção contra DDoS.

---

# 9. Matriz de Rastreabilidade de Ameaças

A seguinte matriz poderá ser utilizada para acompanhar a validação das ameaças identificadas.

| ID | Ameaça | STRIDE | Teste | Ferramenta | Status | CVSS |
|---|---|---|---|---|---|---|
| AME-01 | Acesso administrativo pela URL | I / E | Teste de autorização | Manual/API | Pendente | - |
| AME-02 | IDOR | I / E | Alteração de ID | Manual/API | Pendente | - |
| AME-03 | Token adulterado | S | Manipulação de token | API | Pendente | - |
| AME-04 | Elevação de privilégio | E | Alteração de role/payload | Manual/API | Pendente | - |
| AME-05 | SQL Injection | T | Payload malicioso | Horusec + Testes | Pendente | - |
| AME-06 | Manipulação da quantidade | T | Alteração do payload | API | Pendente | - |
| AME-07 | Upload inseguro | T | Upload de arquivo inválido | Manual | Pendente | - |
| AME-08 | Documento sem autorização | I | Alteração de ID/URL | API | Pendente | - |
| AME-09 | Dependência vulnerável | T / E | Scan de dependências | Dependabot | Pendente | - |
| AME-10 | Sobrecarga da API | D | Teste de carga | k6 | Pendente | - |
| AME-11 | Falta de auditoria | R | Verificação de logs | Manual | Pendente | - |
| AME-12 | Vazamento nos logs | I | Inspeção de logs | Manual/Horusec | Pendente | - |

O campo **CVSS** deverá ser preenchido apenas quando uma vulnerabilidade real for encontrada.

---

# 10. Conclusão

A modelagem de ameaças realizada com base na metodologia STRIDE permite identificar antecipadamente riscos de segurança relacionados ao **Sistema de Controle de Estoque da Cozinha do IFPE Campus Belo Jardim**.

A análise considera riscos associados à autenticação, autorização, manipulação de dados, movimentações de estoque, armazenamento de documentos, disponibilidade da aplicação e controle de privilégios.

A identificação dessas ameaças permite que medidas preventivas sejam incorporadas desde as etapas iniciais do desenvolvimento, reduzindo a possibilidade de acessos não autorizados, vazamento de informações, manipulação indevida dos dados e indisponibilidade da aplicação.

Complementarmente, ferramentas como **Horusec**, **Dependabot** e **k6** poderão apoiar a validação da segurança durante o desenvolvimento.

As vulnerabilidades efetivamente identificadas deverão ser avaliadas utilizando o **CVSS**, permitindo definir a severidade e priorizar as correções.

A modelagem deverá ser revisada sempre que houver alterações significativas na arquitetura, nos fluxos de dados ou nas funcionalidades da aplicação.