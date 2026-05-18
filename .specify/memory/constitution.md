<!--
SYNC IMPACT REPORT
==================
Version change: 1.0.0 → 1.1.0 (tradução para português brasileiro)

Modified principles:
  - I. Test-First → I. Test-First (NON-NEGOTIABLE) [conteúdo traduzido]
  - II. English-Only Commits → II. Commits Somente em Inglês [conteúdo traduzido]
  - III. Pull Request Workflow → III. Fluxo de Pull Request [conteúdo traduzido]
  - IV. Technology Stack → IV. Stack Tecnológica [conteúdo traduzido]
  - V. Code Simplicity → V. Simplicidade de Código [conteúdo traduzido]

Added sections: nenhuma
Removed sections: nenhuma

Templates requiring updates:
  ✅ .specify/templates/plan-template.md — seção Constitution Check compatível.
  ✅ .specify/templates/spec-template.md — nenhuma seção obrigatória nova.
  ✅ .specify/templates/tasks-template.md — tarefas de teste DEVEM ser incluídas
     por padrão, conforme o Princípio I.
  ⚠ README.md não encontrado — nenhum doc de orientação para atualizar.

Deferred items: nenhum
-->

# Constituição — My Example

## Princípios Fundamentais

### I. Test-First (NÃO NEGOCIÁVEL)

Toda funcionalidade ou correção de bug DEVE incluir testes automatizados escritos
antes ou junto com a implementação. Nenhum pull request pode ser mesclado sem
testes que cubram o comportamento novo ou alterado. O ciclo Red-Green-Refactor
DEVE ser seguido: escreva um teste que falha primeiro, implemente o mínimo para
fazê-lo passar, depois refatore. Testes unitários DEVEM cobrir funções e módulos
individualmente; testes de integração DEVEM cobrir as interações entre a camada
Express, a camada de serviços e o banco PostgreSQL. A cobertura de testes NÃO
DEVE regredir entre merges.

### II. Commits Somente em Inglês

Todas as mensagens de commit DEVEM ser escritas em inglês. As mensagens DEVEM
seguir o formato Conventional Commits: `<tipo>(<escopo>): <assunto>` (ex.:
`feat(auth): add JWT refresh endpoint`). O assunto DEVE estar no modo imperativo,
em minúsculas após o prefixo do tipo, e com no máximo 72 caracteres. Tipos
permitidos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.
Mensagens de commit em outros idiomas DEVEM ser rejeitadas durante a revisão e
NÃO DEVEM ser mescladas.

### III. Fluxo de Pull Request

Toda mudança em qualquer branch — incluindo `main` — DEVE passar por um pull
request. Pushes diretos para `main` são PROIBIDOS. Cada PR DEVE: (1) referenciar
a spec ou tarefa associada, (2) incluir uma descrição do que foi alterado e por
quê, (3) ter todos os testes automatizados passando antes da revisão, e
(4) receber ao menos uma aprovação de revisão antes do merge. Hotfixes seguem o
mesmo processo de PR: crie branch a partir de `main`, corrija, abra o PR, revise
e faça o merge.

### IV. Stack Tecnológica

A stack canônica é **Node.js** (runtime), **Express** (framework HTTP) e
**PostgreSQL** (banco de dados principal). Todos os serviços de backend DEVEM
ser implementados com essa stack. Introduzir um novo runtime, framework ou banco
de dados principal EXIGE uma emenda formal à constituição. Bibliotecas de
terceiros são permitidas quando não substituem um elemento central da stack e
quando sua adição é justificada na descrição do PR. As versões das dependências
DEVEM ser fixadas no `package.json` e commitadas junto com o código.

### V. Simplicidade de Código

O código DEVE resolver apenas o requisito declarado (YAGNI). Abstrações DEVEM
ser justificadas por pelo menos dois casos de uso concretos presentes na base de
código no momento da introdução. Otimização prematura, generalização especulativa
e over-engineering são motivos de rejeição de PR. Violações de complexidade
DEVEM ser documentadas na tabela Complexity Tracking do plano com uma justificativa
clara.

## Fluxo de Desenvolvimento

Todo trabalho de desenvolvimento DEVE seguir esta sequência:

1. **Spec** — documente a funcionalidade ou correção em `.specify/specs/` antes
   de escrever qualquer código.
2. **Branch** — crie uma branch de feature a partir de `main` no formato
   `###-descricao-curta` (ex.: `001-autenticacao-usuario`).
3. **Implementar** — escreva os testes primeiro, depois implemente, seguindo o
   Princípio I.
4. **PR** — abra um pull request conforme o Princípio III; commits conforme o
   Princípio II.
5. **Merge** — faça squash ou merge após aprovação; delete a branch de feature.

Alterações no schema do banco de dados DEVEM incluir um script de migração
versionado junto com o código da aplicação. Migrações DEVEM ser reversíveis
(up e down), salvo impossibilidade técnica, que DEVE ser documentada no PR.

## Gates de Qualidade

Os seguintes gates DEVEM ser aprovados antes do merge de qualquer PR:

- **Testes passando**: Todos os testes automatizados verdes no CI.
- **Sem regressões**: A cobertura de testes NÃO DEVE cair abaixo da baseline
  registrada no merge anterior.
- **Lint limpo**: O código DEVE passar pelo linter do projeto (ESLint) sem erros.
- **Revisão aprovada**: Ao menos um membro do time revisou e aprovou o PR.
- **Conformidade com a constituição**: A descrição do PR confirma que não há
  violações de princípios, ou documenta exceções justificadas na tabela
  Complexity Tracking.

## Governança

Esta constituição substitui todas as demais práticas escritas ou informais.
Qualquer emenda DEVE ser proposta via pull request que modifique este arquivo,
com descrição da mudança e sua justificativa. Emendas exigem aprovação de pelo
menos dois membros do time. O versionamento semântico se aplica ao número de
versão da constituição: MAJOR para remoção de princípios ou redefinições
incompatíveis, MINOR para novos princípios ou expansões materiais, PATCH para
esclarecimentos e ajustes de redação. Todos os PRs e revisões de código DEVEM
verificar a conformidade com os princípios vigentes. Consulte `.specify/memory/`
para orientações de desenvolvimento em runtime e specs por funcionalidade.

**Versão**: 1.1.0 | **Ratificado em**: 2026-05-18 | **Última alteração**: 2026-05-18
