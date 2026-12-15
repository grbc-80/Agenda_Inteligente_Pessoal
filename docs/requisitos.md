# Agenda Inteligente Pessoal — MVP (v1)

## Objetivo
Um assistente proativo de organização pessoal dividido em 4 pilares (**Vida Pessoal, Estudo, Trabalho e Finanças**), capaz de impedir conflitos de horário, registrar itens por linguagem natural e cobrar continuamente compromissos e contas atrasadas até confirmação explícita.

## O que entra na v1 (Escopo)
1. **Categorização nos 4 Pilares:** Todo compromisso, tarefa ou conta pertence a *Vida Pessoal*, *Estudo*, *Trabalho* ou *Finanças* (com suporte a valor monetário e vencimento no financeiro).
2. **Detectar conflito de horário:** Bloquear ou avisar caso um evento com horário marcado sobreponha outro já agendado.
3. **Visualizar agenda e pendências:** Listar compromissos por período (dia/semana) e filtrar por categoria, destacando itens atrasados.
4. **Agendar por texto livre (IA):** Digitar frases naturais (ex: *"pagar internet R$ 120 dia 20"* ou *"reunião amanhã às 14h"*) e ter a IA classificando a categoria e extraindo datas/valores automaticamente.
5. **Lembretes persistentes (Follow-up):** Avisar com antecedência (ex: 1 semana antes) e continuar cobrando periodicamente tarefas não confirmadas e contas vencidas até que o usuário confirme que concluiu ou pagou.
6. **Canal de alertas (Mensageria):** Integrar um adaptador de notificação (Bot WhatsApp/Telegram) para envio proativo dos alertas e confirmação rápida.
7. **Gerenciar e confirmar itens:** Editar, cancelar ou marcar explicitamente como concluído/pago (encerrando as cobranças).

## O que fica de fora por enquanto (Não-Escopo — v2)
- Módulo de Alimentação / Dieta detalhada.
- Autenticação multi-usuário / login social.
- Sincronização com Google Calendar ou Outlook.
- Conciliação bancária ou relatórios financeiros complexos.