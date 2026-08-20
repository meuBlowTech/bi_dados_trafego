# BI de dados - Contas das Franquias (BLOW)

Dashboard estático de tráfego pago (Meta Ads) para o cliente **BLOW**, cobrindo as contas de anúncio
"BLOW - *" (~38 contas ativas, aprox. Business Manager 1309732502497424). Mostra Investimento
(spend), Resultado (definido por tipo de campanha: Agendamento, Recrutamento, Cadastros (Leads)) e
Custo por Resultado, com filtros de conta, tipo de resultado e período (presets ou intervalo
personalizado).

## Arquivo

`index.html` é um arquivo único e autocontido (HTML + CSS + JS + os dados em uma variável `DATA`
embutida no `<script>` final) — sem build step, sem dependências externas. Basta abrir no navegador.

## Origem e fonte de verdade

Este dashboard é publicado e mantido como um **artifact do Claude** (Claude Code / claude.ai):

- Link do artifact (versão sempre atualizada): https://claude.ai/code/artifact/19ace733-d12f-4460-9a32-d08f5e0c7c87

Este repositório é um **espelho/backup em versão de código** desse artifact — cada commit aqui
corresponde a um snapshot do HTML publicado em algum momento. A fonte de verdade operacional
(o que o cliente vê no link compartilhado) é o próprio artifact, não este repo.

## Dados

Os dados vêm do Supermetrics (Facebook Ads, `ds_id="FA"`), um dia por conta por tipo de resultado,
puxados e mapeados assim:

| `optimization_goal` | Tipo de resultado | Métrica de resultado |
|---|---|---|
| `OFFSITE_CONVERSIONS` | Agendamento | `offsite_conversions_fb_pixel_custom` |
| `REPLIES` | Recrutamento | `new_messaging_conversations_7d` |
| `LEAD_GENERATION` | Cadastros (Leads) | `onsite_conversion.lead_grouped` + `offsite_conversions_fb_pixel_lead` |

Outros `optimization_goal` (ex.: `PROFILE_VISIT`, `THRUPLAY`) não são rastreados.

## Atualização automática

Uma rotina agendada (cloud routine do Claude) roda todos os dias às 09:00 (America/Sao_Paulo),
puxa os dias que faltam até "ontem", verifica contas novas na Business Manager e republica o
artifact — este arquivo neste repo **não é atualizado automaticamente**; é um snapshot manual.

**Bloqueio conhecido:** desde 2026-08-19 o trial gratuito do Supermetrics da equipe "meublow"
expirou, então tanto a rotina automática quanto qualquer atualização manual estão bloqueadas até a
assinatura ser renovada (supermetrics.com/pricing).
