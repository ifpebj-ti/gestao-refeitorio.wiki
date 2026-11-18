# Bem-vindo à Wiki do Projeto para Gestão do Refeitório IFPE!

Este espaço reúne a documentação técnica, funcional, operacional e de segurança do **Gestão Refeitório**, sistema desenvolvido para apoiar a gestão do refeitório do Instituto Federal de Pernambuco — IFPE Campus Belo Jardim.

A plataforma centraliza o controle de produtos, estoque, entradas e saídas, notas, documentos, cardápios, produção interna, alertas e relatórios. O sistema também utiliza controle de acesso por perfil para separar as responsabilidades da administração, da equipe de nutrição e da cozinha.

**Aplicação em produção:** [gestao-refeitorio-ifpe.duckdns.org](https://gestao-refeitorio-ifpe.duckdns.org)

**Protótipo no Figma:** [Gestão Refeitório — Esboço de Baixa Fidelidade](https://www.figma.com/design/4ndEJajgHfDGwRlFqvI7so/Gest%C3%A3o-Refeit%C3%B3rio---Esbo%C3%A7o-Baixa-Fidelidade)

---

## Visão Geral do Projeto

O **Gestão Refeitório** tem como objetivo melhorar o controle dos produtos e processos relacionados ao refeitório do IFPE Campus Belo Jardim.

O sistema substitui controles manuais e informações descentralizadas por uma aplicação integrada, permitindo maior rastreabilidade das movimentações, organização dos documentos, acompanhamento do estoque e separação clara das responsabilidades de cada usuário.

## Funcionalidades Principais

- Cadastro e manutenção do catálogo de produtos.
- Controle de quantidades mínimas e alertas de estoque.
- Registro de entradas e saídas.
- Controle de lote, validade e local de armazenamento.
- Registro de produção interna.
- Anexação de fotos às movimentações.
- Cadastro de remetentes.
- Criação, validação e cancelamento de notas.
- Anexação de documentos em PDF, JPEG ou PNG.
- Planejamento do cardápio semanal.
- Projeção de consumo.
- Geração de relatórios em PDF e Excel.
- Gestão de usuários e perfis.
- Autenticação com conta previamente cadastrada.
- Login local com senha protegida por BCrypt.
- Controle de acesso por perfil.
- Alertas de validade e estoque baixo.
- Exibição de cardápio em tela de TV.
- Backup automatizado do PostgreSQL.
- Logs, métricas e traces com OpenTelemetry e LGTM.

---

## Equipe do Projeto

| Nome | Função | Responsabilidades |
|---|---|---|
| **Ismaylla** | Desenvolvimento Backend | Desenvolvimento e manutenção da API, regras de negócio, testes, persistência, migrações e integrações do backend. |
| **Raphaela Samille** | Desenvolvimento Frontend | Desenvolvimento das interfaces, integração com a API, responsividade, experiência do usuário e testes do frontend. |
| **Kauanne Cavalcante** | Infraestrutura e DevSecOps | Containers, CI/CD, segurança da esteira, GHCR, deploy, VM, proxy reverso, domínio, TLS e observabilidade. |

---

## Documentação do Projeto

Aqui você encontrará informações detalhadas sobre a estrutura do projeto, guias de execução e outras documentações técnicas e gerenciais:

- [Análise de Concorrência](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/An%C3%A1lise-de-Concorr%C3%AAncia)
- [Checklist de Configuração Segura para Repositório e CI CD](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Checklist-de-Configura%C3%A7%C3%A3o-Segura-para-Reposit%C3%B3rio-e-CI-CD)
- [Documentação API Externa (se precisar)](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Documenta%C3%A7%C3%A3o-API-Externa-(se-precisar))
- [Documentação de Arquitetura](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Documenta%C3%A7%C3%A3o-de-Arquitetura)
- [Documento de Modelagem de Dados](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Documento-de-Modelagem-de-Dados)
- [Documento de Visão](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Documento-de-Vis%C3%A3o)
- [Guia de Boas Práticas de Desenvolvimento Seguro](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Guia-de-Boas-Pr%C3%A1ticas-de-Desenvolvimento-Seguro)
- [Guia de Execução e Configuração com Docker e Docker Compose](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Guia-de-Execu%C3%A7%C3%A3o-e-Configura%C3%A7%C3%A3o-com-Docker-e-Docker-Compose)
- [Guia de Segurança e Privacidade](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Guia-de-Seguran%C3%A7a-e-Privacidade)
- [Guia de Testes de Usuário](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Guia-de-Testes-de-Usu%C3%A1rio)
- [Guia DevSecOps](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Guia-DevSecOps)
- [Manual do Usuário](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Manual-do-Usu%C3%A1rio)
- [Mapeamento de Ameaças](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Mapeamento-de-Amea%C3%A7as)
- [Plano de testes](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Plano-de-testes)
- [Política de Privacidade](https://github.com/ifpebj-ti/gestao-refeitorio/wiki/Pol%C3%ADtica-de-Privacidade)