# 1. Introdução

A modelagem de ameaças é uma etapa importante do desenvolvimento seguro de software, permitindo identificar possíveis vulnerabilidades antes que o sistema seja disponibilizado aos usuários.

Para o sistema **Controle de Estoque da Cozinha do IFPE Campus Belo Jardim**, será utilizada a metodologia **STRIDE**, que divide as ameaças em seis categorias:

- **S — Spoofing:** falsificação de identidade;
- **T — Tampering:** manipulação de dados;
- **R — Repudiation:** repúdio de ações;
- **I — Information Disclosure:** exposição indevida de informações;
- **D — Denial of Service:** negação de serviço;
- **E — Elevation of Privilege:** elevação de privilégio.

A análise considera os principais componentes do sistema, os fluxos de dados e os diferentes níveis de acesso dos usuários.

Além da identificação das ameaças através do STRIDE, as vulnerabilidades encontradas durante o desenvolvimento poderão ser classificadas quanto à sua severidade utilizando o **CVSS (Common Vulnerability Scoring System)**.

A validação técnica será apoiada por ferramentas de análise de código, dependências e desempenho, incluindo **Horusec**, **Dependabot** e **k6**.

---

# 2. Diagrama de Modelagem de Ameaças

O diagrama de ameaças deverá representar os principais componentes do sistema e seus fluxos de comunicação.

A modelagem poderá ser realizada utilizando a ferramenta **OWASP Threat Dragon**.

### 2.1 Componentes Principais