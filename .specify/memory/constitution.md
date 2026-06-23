<!--
SYNC IMPACT REPORT
==================
Version change: 1.0.0 → 2.0.0
Bump rationale: Removal of a core principle is a backward-incompatible governance
  change (MAJOR).

Modified principles (renumbering after removal):
  III. Performance e Orçamento de Recursos → REMOVED
  IV. Design Responsivo e Aprimoramento Progressivo → III. Design Responsivo e Aprimoramento Progressivo
  V. Simplicidade e Manutenibilidade → IV. Simplicidade e Manutenibilidade

Added sections: none

Removed sections:
  - Principle "Performance e Orçamento de Recursos" (anteriormente III)

Templates requiring updates:
  ✅ .specify/templates/plan-template.md (Constitution Check genérico — sem alteração necessária)
  ✅ .specify/templates/spec-template.md (sem seções obrigatórias conflitantes)
  ✅ .specify/templates/tasks-template.md (categorias de tarefas compatíveis)
  ✅ .specify/templates/checklist-template.md (compatível)

Follow-up TODOs: none
-->

# Cafeteria Constitution
<!-- Static web app da cafeteria -->

## Core Principles

### I. Static-First Architecture

A aplicação MUST ser entregue como artefatos estáticos (HTML, CSS, JS e assets)
servíveis por qualquer CDN ou host de arquivos estáticos, sem runtime de servidor
próprio. Nenhuma funcionalidade essencial PODE depender de processamento dinâmico
no servidor; dados dinâmicos MUST ser obtidos via APIs externas a partir do cliente
ou pré-renderizados em tempo de build. Todo o site MUST poder ser gerado por um
único comando de build reproduzível.

**Rationale**: Garante hospedagem barata, escalável e segura, com superfície de
ataque mínima e deploys triviais — o objetivo central de um static web app.

### II. Acessibilidade e HTML Semântico

Todo conteúdo MUST usar HTML semântico e atender, no mínimo, WCAG 2.1 nível AA.
Imagens MUST ter texto alternativo, formulários MUST ter labels associados e a
navegação MUST ser totalmente operável por teclado. O contraste de cores MUST
cumprir AA.

**Rationale**: Acessibilidade é requisito mínimo de qualidade e amplia o alcance
do produto sem custo proporcional.

### III. Design Responsivo e Aprimoramento Progressivo

A interface MUST funcionar de mobile a desktop usando layout responsivo. O conteúdo
essencial MUST permanecer acessível sem JavaScript (aprimoramento progressivo);
JavaScript adiciona melhorias e não é pré-requisito para ler informações básicas
(cardápio, horário, endereço, contato).

**Rationale**: Garante alcance no maior número de dispositivos e resiliência a
falhas de carregamento de scripts.

### IV. Simplicidade e Manutenibilidade

A solução MUST seguir YAGNI: começar simples e adicionar complexidade apenas com
justificativa registrada. Dependências MUST ser mínimas e auditáveis. O código MUST
ser organizado de forma previsível e formatado por ferramenta automática.

**Rationale**: Um projeto pequeno e estático perde seu valor se acumular dependências
e complexidade desnecessárias.

## Restrições Técnicas e de Segurança

- A saída de build MUST ser totalmente estática (sem servidor de aplicação requerido).
- O site MUST ser servido exclusivamente via HTTPS.
- Segredos (chaves de API privadas) MUST NOT ser embutidos nos artefatos publicados;
  apenas chaves públicas ou restritas por domínio são permitidas no cliente.
- Dependências de terceiros MUST ser fixadas (lockfile) e revisadas quanto a
  vulnerabilidades conhecidas antes do deploy.
- Cabeçalhos de segurança recomendados (CSP, X-Content-Type-Options, Referrer-Policy)
  SHOULD ser configurados no host/CDN.

## Fluxo de Desenvolvimento e Portões de Qualidade

- Todo deploy MUST passar por um build limpo, sem erros nem warnings de lint.
- Antes de publicar, um portão de qualidade MUST verificar: build válido,
  lint/format e validação de acessibilidade.
- Mudanças MUST ser revisadas (PR ou revisão equivalente) antes de ir para produção.
- Links e assets MUST ser validados (sem links quebrados) antes do deploy.

## Governance

Esta constituição supersede outras práticas do projeto. Emendas MUST ser
documentadas neste arquivo, com justificativa e incremento de versão conforme
versionamento semântico:

- MAJOR: remoção ou redefinição incompatível de princípios/governança.
- MINOR: adição de princípio/seção ou expansão material de orientação.
- PATCH: esclarecimentos e correções não semânticas.

Toda revisão/PR MUST verificar conformidade com estes princípios; violações MUST
ser justificadas na seção de Complexity Tracking do plano correspondente. Use o
arquivo `CLAUDE.md` e o plano atual como orientação de desenvolvimento em runtime.

**Version**: 2.0.0 | **Ratified**: 2026-06-23 | **Last Amended**: 2026-06-23
