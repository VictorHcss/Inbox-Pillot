# InboxPilot

Assistente inteligente para gerenciamento, classificação e limpeza automatizada de e-mails, começando pelo **Gmail** com motor de regras determinístico e arquitetura de monólito modular com filas assíncronas.

## Visão Geral

- **Abordagem inicial:** Regras, pontuação, normalização, hashes e detecção de duplicidade/recorrência sem dependência de IA generativa no MVP.
- **Segurança:** Novas regras iniciam em simulação, exclusão envia para a lixeira (sem exclusão permanente no MVP) e todas as ações ficam auditáveis.
- **Arquitetura:** Monorepo com `apps/web`, `apps/api`, `apps/worker` e `packages/`.

## Estrutura Inicial

- `apps/`: aplicações web, API e worker.
- `packages/`: tipos compartilhados e configurações.
- `docs/`: documentação técnica e decisões arquiteturais.
- `infrastructure/`: Docker e scripts auxiliares.
