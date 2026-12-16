# ADR-001: Escolha da Stack Tecnológica e Estilo Arquitetural

- **Status:** Aceito
- **Data:** 15/12/2026

## Contexto
Precisamos construir uma Agenda Inteligente Pessoal organizada em 4 pilares (Vida Pessoal, Estudo, Trabalho e Finanças), com detecção de conflitos de horário, lembretes persistentes (cobrança periódica até confirmação explícita), integração bidirecional com WhatsApp e entrada de dados via linguagem natural. O projeto tem como objetivo consolidar práticas de Clean Architecture, DDD tático e portfólio técnico em um prazo de 3 semanas.

## Decisão
1. **Topologia Web Responsiva (Mobile-First) + WhatsApp:** Optamos por uma aplicação web responsiva em vez de um aplicativo desktop local para garantir disponibilidade contínua do worker de cobrança e recepção estável de webhooks do WhatsApp, mantendo fácil acesso pelo celular.
2. **Arquitetura Híbrida Pragmática (Monólito Modular + Microsserviço Stateless de IA):**
   - **Backend Principal (`backend/`):** Node.js + TypeScript + Fastify + Zod + PostgreSQL, estruturado em Clean Architecture (`domain`, `application`, `infrastructure`, `presentation`). Gerencia regras de negócio, persistência, scheduler de lembretes e webhook do WhatsApp.
   - **Serviço de IA (`ai-service/`):** Python + FastAPI + Pydantic. Serviço interno stateless (sem banco próprio) dedicado exclusivamente a interpretar texto livre via LLM e devolver JSON estruturado para o backend via HTTP interno.
   - **Frontend (`frontend/`):** React + TypeScript + Tailwind CSS, com foco em interface mobile-first.

## Consequências
- **Positivas:** Tipagem forte e contratos explícitos no núcleo do sistema; uso do ecossistema Python/Pydantic onde ele é mais forte (structured outputs de IA); prática real do padrão *Ports & Adapters* na comunicação entre serviços via Docker.
- **Negativas / Trade-offs:** Necessidade de manter dois runtimes (Node.js e Python) no repositório, no `docker-compose.yml` e na esteira de CI. Mitigamos esse custo mantendo o `ai-service` ultra-enxuto e sem estado.