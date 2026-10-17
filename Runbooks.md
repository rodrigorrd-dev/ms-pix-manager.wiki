> Página gerada automaticamente de [`docs/runbooks/README.md`](https://github.com/rodrigorrd-dev/ms-pix-manager/blob/main/docs/runbooks/README.md). Não edite aqui: a edição é sobrescrita; altere o arquivo no repositório.

# Runbooks — ms-pix-manager

Um runbook por alerta (`ops/prometheus/alert-rules.yml` aponta para eles na anotação `runbook`). Formato fixo: **Sintoma → Impacto → Diagnóstico → Ação → Escalonamento**.

| Alerta | Severidade | Runbook |
|---|---|---|
| `PixAppDown` | crítico | [app-fora-do-ar.md](Runbook-app-fora-do-ar) |
| `PixCircuitBreakerOpen`, `PixKeysStuckPendingDict`, `PixLedgerReservationsStuck` | crítico / aviso | [circuit-breaker-aberto.md](Runbook-circuit-breaker-aberto) |
| `PixPaymentsStuck` | crítico | [pagamento-preso.md](Runbook-pagamento-preso) |
| `PixDltMessages` | crítico | [mensagem-na-dlt.md](Runbook-mensagem-na-dlt) |
| `PixWebhookDeliveriesDead`, `PixWebhookDeliveriesOverdue` | aviso | [webhook-entregas.md](Runbook-webhook-entregas) |
| `PixScheduledOccurrencesOverdue` | crítico | [pix-agendado.md](Runbook-pix-agendado) |
| `PixMedCasesOverdue`, `PixAutomaticAttemptsOverdue` | crítico | [med-e-pix-automatico.md](Runbook-med-e-pix-automatico) |
| `PixOutboxSlotLag`, `PixOutboxBacklog` | crítico / aviso | [debezium-slot-lag.md](Runbook-debezium-slot-lag) |
| `PixConsumerLagHigh`, `PixConsumerStuck` | aviso / crítico | [mensagem-na-dlt.md](Runbook-mensagem-na-dlt) §Lag |
| `PixHighLatencyP95`, `PixErrorRate`, `PixDbPoolSaturated` | aviso / crítico | [app-fora-do-ar.md](Runbook-app-fora-do-ar) §Degradação |

Procedimentos planejados (não são resposta a alerta): [rotacao-de-chave.md](Runbook-rotacao-de-chave) · [backup-e-dr.md](Runbook-backup-e-dr).

> **Honestidade sobre o estado:** os comandos abaixo foram escritos a partir do código e do ambiente de desenvolvimento. Os marcados com ⚠️ **não foram executados** em um ambiente real; ensaie-os em hml antes de depender deles numa madrugada de incidente. Troque `docker exec pix-…` pelos equivalentes da sua plataforma (kubectl, psql remoto etc.).
