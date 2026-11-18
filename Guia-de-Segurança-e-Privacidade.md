## 1. Objetivo

Este guia define como o **Gestão Refeitório** protege e trata dados pessoais, documentos, notas, fotos, registros operacionais e credenciais.

Os objetivos são:

- classificar os dados tratados pelo sistema;
- limitar o acesso conforme o perfil do usuário;
- reduzir coleta e exposição desnecessárias;
- definir regras mínimas de retenção e descarte;
- estabelecer cuidados com documentos, fotos, logs e backups;
- orientar a equipe durante desenvolvimento, operação e suporte;
- atender aos princípios de necessidade, finalidade, segurança, prevenção e responsabilização.

Este documento deve ser revisado sempre que forem adicionados novos dados, perfis, integrações, relatórios ou formas de armazenamento.

---

## 2. Escopo

Este guia abrange:

- dados dos usuários;
- dados de autenticação;
- remetentes e fornecedores;
- CPF e CNPJ;
- notas e documentos anexados;
- fotos associadas às movimentações;
- produtos, estoque e movimentações;
- cardápios e produções internas;
- relatórios exportados;
- logs;
- backups do PostgreSQL;
- ambientes de desenvolvimento, testes e produção.

---

## 3. Papéis e responsabilidades

| Papel | Responsabilidades |
|---|---|
| Responsável institucional pelo sistema | Definir finalidade, período de retenção e regras institucionais de acesso aos dados. |
| Equipe de infraestrutura e DevSecOps | Proteger ambientes, secrets, backups, logs, containers, domínio, TLS e pipeline. |
| Equipe de desenvolvimento | Implementar validação, autenticação, autorização, minimização e proteção contra exposição indevida. |
| `ADMIN` | Cadastrar usuários, definir perfis, ativar ou desativar acessos e gerenciar senhas locais. |
| `NUTRICIONISTA` | Operar estoque, entradas, notas, documentos, remetentes, cardápios e relatórios. |
| `COZINHA` | Consultar estoque e registrar saídas, produção interna e fotos permitidas. |
| Usuário autenticado | Utilizar somente os dados necessários às atribuições do seu perfil. |

---

## 4. Princípios de privacidade

O tratamento dos dados deve seguir os seguintes princípios:

1. **Finalidade:** os dados devem ser utilizados apenas para gestão do refeitório, controle de acesso, estoque, notas, cardápios, relatórios e auditoria.
2. **Necessidade:** somente os dados estritamente necessários devem ser coletados.
3. **Acesso mínimo:** cada perfil deve acessar apenas as informações necessárias às suas atividades.
4. **Segurança por padrão:** endpoints devem exigir autenticação e autorização no backend.
5. **Transparência:** os responsáveis devem saber quais dados são armazenados e por quanto tempo.
6. **Prevenção:** dados pessoais não devem aparecer em logs, mensagens de erro ou ambientes públicos.
7. **Rastreabilidade:** alterações relevantes devem passar por Pull Request, revisão e pipeline.
8. **Descarte seguro:** dados vencidos devem ser eliminados ou anonimizados.
9. **Não reutilização:** dados coletados para o refeitório não devem ser empregados para outra finalidade sem autorização institucional.

---

## 5. Classificação dos dados

### 5.1. Dados públicos

Informações que podem ser disponibilizadas sem autenticação, desde que não contenham dados pessoais ou operacionais restritos.

Exemplos:

- nome público do sistema;
- versão pública da aplicação, quando autorizada;
- cardápio destinado à exibição pública;
- documentação pública sem secrets ou dados reais.

### 5.2. Dados internos

Informações de uso operacional que não devem ser publicadas livremente.

Exemplos:

- catálogo de produtos;
- quantidades em estoque;
- locais de armazenamento;
- movimentações;
- produção interna;
- planejamento de cardápios;
- indicadores operacionais.

### 5.3. Dados pessoais e confidenciais

Informações relacionadas a pessoas físicas identificadas ou identificáveis.

Exemplos:

- nome;
- e-mail;
- perfil de acesso;
- situação ativa ou inativa do usuário;
- CPF de remetente;
- telefone ou contato;
- identidade do responsável por uma operação;
- registros de tentativas de autenticação.

CPF e dados de contato devem ser tratados como informações de alta criticidade, mesmo quando não forem classificados juridicamente como dados pessoais sensíveis.

### 5.4. Dados restritos ou críticos

Informações cuja exposição pode permitir fraude, acesso indevido ou dano operacional.

Exemplos:

- hash de senha;
- JWT;
- secrets;
- chaves SSH;
- credenciais do banco;
- credenciais SMTP;
- documentos digitalizados;
- notas assinadas;
- fotos que possam identificar pessoas ou áreas internas;
- arquivos de backup;
- logs de segurança;
- configurações internas da infraestrutura.

### 5.5. Dados pessoais sensíveis

O sistema não foi projetado para coletar dados como saúde, biometria, religião, origem racial ou outras categorias especiais.

Essas informações não devem ser incluídas em campos livres, fotografias ou documentos, salvo quando houver necessidade institucional formalmente autorizada. Caso sejam recebidas acidentalmente, o acesso deve ser restringido e o responsável institucional deve avaliar sua remoção.

---

## 6. Inventário, acesso e retenção

A tabela abaixo associa cada tipo de dado a uma finalidade, regra de acesso e período de retenção.

| Tipo de dado | Classificação | Finalidade | Quem pode acessar | Retenção mínima adotada |
|---|---|---|---|---|
| Nome, e-mail, perfil e situação do usuário | Pessoal e confidencial | Autenticação e controle de acesso | O próprio usuário consulta seus dados; `ADMIN` gerencia as contas | Enquanto a conta estiver ativa e por até 2 anos após a desativação |
| Hash de senha local | Restrito | Autenticação local | Somente o mecanismo de autenticação; nunca deve ser retornado pela API | Enquanto a autenticação local estiver habilitada; removido quando a senha for revogada |
| JWT | Restrito | Manter sessão autenticada | Usuário autenticado e mecanismo de validação | Até a expiração configurada ou encerramento da sessão |
| Tentativas de login e bloqueio temporário | Confidencial | Proteção contra força bruta | Mecanismo de autenticação e equipe técnica autorizada | Apenas durante o período necessário ao bloqueio e diagnóstico |
| Dados de remetentes, como nome e contato | Confidencial | Identificação da origem das notas | `NUTRICIONISTA` | 5 anos após a última nota relacionada, sujeito à política institucional |
| CPF ou CNPJ de remetente | Pessoal/confidencial | Identificação fiscal e administrativa | `NUTRICIONISTA` | 5 anos após a última nota relacionada; depois deve ser eliminado ou anonimizado |
| Notas e seus metadados | Confidencial | Conferência de entradas e rastreabilidade | `NUTRICIONISTA` | 5 anos após o encerramento do ano da validação ou cancelamento |
| Documento digitalizado da nota | Restrito | Evidência administrativa da nota | `NUTRICIONISTA` | Mesmo prazo da nota associada |
| Produtos e estoque | Interno | Controle operacional | `NUTRICIONISTA` e `COZINHA`, conforme as permissões | Durante a vida operacional e por 5 anos quando relacionado a movimentações |
| Movimentações de entrada e saída | Interno/confidencial | Rastreabilidade do estoque | Perfis autenticados, conforme RBAC | 5 anos após o registro |
| Fotos das movimentações | Confidencial | Evidência de entrada, saída ou condição do produto | Perfis autenticados; inclusão por `NUTRICIONISTA` ou `COZINHA` | Mesmo prazo da movimentação associada |
| Cardápios | Interno ou público | Planejamento e divulgação das refeições | Leitura conforme finalidade; alteração por `NUTRICIONISTA` | 2 anos após o período do cardápio |
| Produção interna | Interno | Controle de consumo e estoque | `NUTRICIONISTA` e `COZINHA` | 5 anos após o registro |
| Relatórios PDF e Excel | Confidencial | Prestação de contas e análise | `NUTRICIONISTA` | Não são mantidos pelo servidor após a geração; cópias baixadas devem ser eliminadas quando perderem a finalidade |
| Logs técnicos e de segurança | Confidencial | Diagnóstico, auditoria e resposta a incidentes | Equipe técnica autorizada | Até 90 dias, salvo investigação ou obrigação institucional |
| Backup local do PostgreSQL | Restrito | Recuperação operacional | Equipe de infraestrutura | 7 dias |
| Backup externo em bucket privado | Restrito | Recuperação de desastre | Equipe de infraestrutura | 30 dias |
| Secrets e credenciais de infraestrutura | Crítico | Operação segura | Somente responsáveis autorizados e GitHub Environments | Enquanto forem necessários; devem ser revogados imediatamente em caso de exposição |

Os prazos acima constituem uma política operacional mínima. Caso o IFPE possua tabela de temporalidade ou regra institucional mais específica, ela deve prevalecer.

---

## 7. Controle de acesso por perfil

### 7.1. `ADMIN`

O perfil `ADMIN` é destinado à equipe técnica ou responsável pela gestão de acessos.

Pode:

- cadastrar usuários;
- alterar nome, perfil e situação do usuário;
- ativar e desativar contas;
- definir, redefinir ou remover senhas locais;
- reenviar convites;
- consultar os dados necessários à gestão dos usuários.

Não deve:

- operar estoque;
- consultar notas e documentos por conveniência;
- produzir relatórios operacionais;
- utilizar o perfil administrativo para atividades rotineiras;
- visualizar hashes de senha ou secrets.

### 7.2. `NUTRICIONISTA`

O perfil `NUTRICIONISTA` é responsável pelos módulos operacionais e gerenciais.

Pode:

- cadastrar e atualizar produtos;
- registrar e conferir entradas;
- registrar saídas;
- consultar movimentações;
- anexar e consultar fotos;
- cadastrar remetentes;
- acessar CPF ou CNPJ quando necessário;
- criar, validar e cancelar notas;
- anexar e consultar documentos das notas;
- planejar cardápios;
- consultar alertas;
- gerar relatórios;
- registrar produção interna.

Não deve:

- gerenciar usuários ou senhas;
- compartilhar documentos e relatórios com pessoas não autorizadas;
- baixar documentos sem finalidade operacional;
- utilizar dados de remetentes para finalidade diferente da gestão do refeitório.

### 7.3. `COZINHA`

O perfil `COZINHA` possui acesso operacional limitado.

Pode:

- consultar produtos e estoque;
- consultar movimentações permitidas;
- registrar saídas;
- registrar produção interna;
- anexar fotos às movimentações;
- consultar cardápios necessários à operação.

Não deve:

- acessar a gestão de usuários;
- acessar notas, documentos digitalizados ou dados fiscais de remetentes;
- cadastrar ou alterar produtos;
- gerar relatórios gerenciais restritos;
- consultar dados pessoais sem necessidade operacional.

### 7.4. Equipe de infraestrutura

O acesso direto ao banco, logs, backups, secrets e VM deve ser restrito aos responsáveis técnicos autorizados.

Esse acesso deve:

- ocorrer somente para manutenção, recuperação ou investigação;
- usar contas individuais sempre que possível;
- evitar consultas desnecessárias a dados pessoais;
- ser revogado quando o integrante deixar a função;
- utilizar autenticação forte e 2FA;
- nunca compartilhar chaves privadas por canais públicos.

---

## 8. Matriz resumida de acesso

| Recurso | `ADMIN` | `NUTRICIONISTA` | `COZINHA` |
|---|:---:|:---:|:---:|
| Gerenciar usuários | Sim | Não | Não |
| Definir ou revogar senha local | Sim | Não | Não |
| Consultar o próprio usuário | Sim | Sim | Sim |
| Consultar produtos e estoque | Não | Sim | Sim |
| Cadastrar ou alterar produtos | Não | Sim | Não |
| Registrar entrada | Não | Sim | Não |
| Registrar saída | Não | Sim | Sim |
| Registrar produção interna | Não | Sim | Sim |
| Consultar movimentações | Não | Sim | Sim |
| Anexar foto à movimentação | Não | Sim | Sim |
| Consultar foto da movimentação | Não | Sim | Sim |
| Gerenciar remetentes | Não | Sim | Não |
| Acessar CPF/CNPJ de remetente | Não | Sim | Não |
| Gerenciar notas | Não | Sim | Não |
| Acessar documento da nota | Não | Sim | Não |
| Criar cardápio | Não | Sim | Não |
| Consultar cardápio operacional | Não | Sim | Sim |
| Gerar relatórios | Não | Sim | Não |

A matriz representa as regras atuais do backend. Ocultar menus no frontend é apenas uma medida de usabilidade e não substitui a autorização com `@PreAuthorize`.

---

## 9. Tratamento de usuários e credenciais

### 9.1. Cadastro

- Não existe auto-cadastro.
- O usuário deve ser previamente cadastrado pelo `ADMIN`.
- Deve ser atribuído somente um perfil compatível com sua função.
- O cadastro deve usar preferencialmente o e-mail institucional.
- Contas genéricas ou compartilhadas devem ser evitadas.

### 9.2. Senhas

- Senhas nunca devem ser armazenadas em texto.
- O sistema armazena apenas hash BCrypt.
- A senha local deve possuir, no mínimo, 12 caracteres.
- O hash não deve aparecer em respostas da API, logs, relatórios ou backups de diagnóstico.
- A senha deve ser revogada quando não for mais necessária.
- Suspeita de exposição exige redefinição imediata.

### 9.3. Desativação

Quando um usuário deixa de atuar no sistema:

1. a conta deve ser desativada;
2. a senha local deve ser removida;
3. sessões e tokens ainda válidos devem ser revogados quando tecnicamente possível;
4. o acesso à VM, GitHub e ferramentas administrativas deve ser removido;
5. os dados da conta devem ser revisados ao final do período de retenção;
6. referências históricas necessárias à auditoria devem ser preservadas de forma minimizada ou anonimizada.

---

## 10. Tratamento de documentos e notas

- Documentos de notas podem ser PDF, JPEG ou PNG.
- O tamanho máximo por documento é de 5 MB.
- O tipo deve ser identificado pelo conteúdo binário, e não apenas pela extensão ou `Content-Type`.
- O nome original do arquivo não deve ser armazenado.
- Cada nota possui, no máximo, um documento anexado.
- O documento pode ser substituído somente enquanto a nota estiver `PENDENTE`.
- Documentos de notas `VALIDADAS` ou `CANCELADAS` não devem ser alterados.
- Apenas `NUTRICIONISTA` pode acessar notas e documentos.
- Documentos não devem ser enviados por e-mail ou aplicativos pessoais sem autorização.
- Downloads locais devem ser apagados quando a finalidade for concluída.
- Documentos não devem ser utilizados como massa de teste em ambientes de desenvolvimento.

Quando um documento for substituído, a versão anterior deve ser removida do banco ativo. Ela poderá permanecer nos backups até o término da rotação, por no máximo 30 dias.

---

## 11. Tratamento de fotos

- Fotos são opcionais.
- Cada movimentação pode possuir, no máximo, uma foto.
- Somente JPEG e PNG devem ser aceitos.
- O formato deve ser validado pelos bytes do arquivo.
- O tamanho máximo deve ser limitado a 5 MB.
- A foto deve mostrar apenas o necessário para comprovar a movimentação.
- Deve-se evitar capturar rostos, documentos pessoais, crachás, telas, placas ou áreas restritas.
- O arquivo deve ser armazenado no banco associado à movimentação.
- A foto não deve ser exposta por URL pública.
- O acesso deve exigir autenticação e respeitar o RBAC.

Quando uma foto for substituída, a anterior deve ser eliminada do banco ativo e expirar naturalmente nos backups.

---

## 12. Relatórios e exportações

Relatórios PDF e Excel podem reunir informações operacionais e devem ser tratados como confidenciais.

Regras:

- gerar somente quando necessário;
- restringir a geração ao perfil `NUTRICIONISTA`;
- evitar incluir CPF, e-mail ou outros dados pessoais sem necessidade;
- não armazenar relatórios gerados no servidor;
- não compartilhar relatórios por links públicos;
- proteger arquivos baixados contra acesso não autorizado;
- apagar cópias locais quando a finalidade terminar;
- não utilizar relatórios reais em apresentações públicas sem anonimização.

---

## 13. Logs e monitoramento

Os logs devem registrar informações suficientes para diagnóstico, sem expor dados desnecessários.

### Permitido

- identificador interno do registro;
- endpoint acessado;
- código HTTP;
- data e horário;
- resultado da operação;
- perfil utilizado;
- identificador técnico do erro.

### Proibido

- senha;
- hash de senha;
- JWT;
- chave SSH;
- secret;
- credencial do banco;
- conteúdo de documento;
- conteúdo de foto;
- CPF completo;
- corpo completo de requisições sensíveis;
- token do Google;
- cookie de sessão.

Quando for necessário identificar um usuário em evento de auditoria, deve-se preferir identificador interno ou e-mail mascarado.

---

## 14. Backups

O backup lógico do PostgreSQL contém:

- usuários;
- hashes de senha;
- produtos;
- estoque;
- movimentações;
- notas;
- documentos;
- fotos;
- demais dados operacionais.

Por isso, o backup possui classificação **restrita**.

### Política atual

- backup lógico diário com `pg_dump`;
- arquivo compactado e validado;
- diretório local com acesso somente ao proprietário;
- retenção local de 7 dias;
- bucket OCI privado, quando configurado;
- retenção externa recomendada de 30 dias;
- restauração testada em banco separado;
- proibição de restauração de teste sobre o banco real.

### Regras adicionais

- backups não devem ser enviados por e-mail;
- backups não devem ser armazenados em computadores pessoais;
- o bucket não deve permitir acesso público;
- a credencial de backup deve possuir privilégio mínimo;
- falhas de backup devem gerar alerta operacional;
- testes de restauração devem ser realizados periodicamente;
- após uma restauração, exclusões e revogações ocorridas depois da data do backup devem ser reaplicadas;
- backups vencidos devem ser eliminados automaticamente pela política de lifecycle.

---

## 15. Ambientes de desenvolvimento e testes

- Dados reais não devem ser copiados para desenvolvimento.
- Testes devem utilizar dados fictícios.
- E-mails de teste devem usar domínios reservados ou contas controladas.
- Fotos e documentos de teste não devem conter pessoas ou dados reais.
- Arquivos `.env` não devem ser versionados.
- Secrets devem permanecer em GitHub Secrets ou GitHub Environments.
- Logs e screenshots usados em issues ou Pull Requests devem ser revisados antes da publicação.
- Dumps de produção não devem ser usados como fixture de teste.
- Caso seja indispensável usar dados derivados de produção, eles devem ser previamente anonimizados.

---

## 16. Direitos e solicitações relacionadas a dados

Solicitações de consulta, correção, anonimização ou exclusão devem ser encaminhadas ao responsável institucional pelo sistema.

Antes de atender a uma exclusão, deve-se verificar:

- se o solicitante está devidamente identificado;
- se o dado ainda possui finalidade operacional;
- se existe obrigação institucional de preservação;
- se o dado está vinculado a auditoria ou investigação;
- se a exclusão compromete a integridade dos registros;
- se é possível anonimizar em vez de excluir.

A solicitação, decisão, responsável e data de execução devem ser documentados.

---

## 17. Eliminação e anonimização

Ao final do prazo de retenção:

- arquivos binários devem ser removidos;
- CPF e contatos devem ser apagados ou anonimizados;
- contas devem ser excluídas ou anonimizadas quando não houver necessidade de preservação;
- registros históricos devem manter somente os campos indispensáveis;
- exports locais devem ser eliminados;
- logs vencidos devem ser rotacionados;
- backups devem expirar conforme a política de retenção.

A eliminação pode ser suspensa quando houver auditoria, incidente, investigação ou determinação institucional. A suspensão deve possuir responsável, justificativa e prazo de revisão.

---

## 18. Resposta a incidentes de privacidade

São exemplos de incidentes:

- documento acessado por perfil indevido;
- backup tornado público;
- secret enviado ao repositório;
- token ou senha exibido em log;
- CPF incluído em relatório público;
- perda de controle sobre uma chave SSH;
- foto contendo pessoa ou documento identificável;
- acesso indevido à VM ou ao banco;
- envio de documento ao destinatário errado.

Ao identificar um incidente:

1. interromper ou limitar a exposição;
2. revogar tokens, senhas e chaves comprometidas;
3. preservar evidências técnicas;
4. identificar dados e titulares potencialmente afetados;
5. registrar data, horário, causa e extensão;
6. comunicar o responsável institucional;
7. corrigir a vulnerabilidade;
8. avaliar necessidade de comunicação institucional ou regulatória;
9. acompanhar ações preventivas até sua conclusão.

Secrets expostos devem ser revogados e substituídos. Apenas removê-los do commit não é suficiente.