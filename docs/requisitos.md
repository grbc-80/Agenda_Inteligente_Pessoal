# Agenda Inteligente Pessoal — MVP (v1)

## Objetivo
Uma agenda pessoal local para gerenciar compromissos, impedir conflitos de horário automaticamente e criar eventos usando linguagem natural.

## O que entra na v1 (Escopo)
1. **Criar evento:** Cadastrar compromisso com título, data/hora de início e fim (validando que o fim é posterior ao início).
2. **Detectar conflito:** Bloquear ou avisar caso o novo horário sobreponha um evento já marcado.
3. **Listar agenda:** Visualizar os eventos do dia ou da semana em ordem cronológica.
4. **Agendar por texto livre:** Digitar frases naturais (ex: *"dentista amanhã às 14h"*) e ter a IA extraindo os dados para criar o evento.
5. **Editar e cancelar:** Alterar horário/título (revalidando conflito) ou cancelar um compromisso.

## O que fica de fora por enquanto (Não-Escopo)
- Autenticação / múltiplos usuários.
- Sincronização com Google Calendar ou Outlook.
- Recorrência complexa (ex: "toda primeira segunda-feira do mês").