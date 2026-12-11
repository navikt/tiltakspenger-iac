# tiltakspenger-iac

Felles infrastruktur som kode for Tiltakspenger (team `tpts`).

- [`alerts/`](alerts/felles-alerts.yaml) — felles Prometheus-alarmer (`PrometheusRule`) som deployes til `dev-gcp`, `dev-fss`, `prod-gcp` og `prod-fss`.
- [`kafka/`](kafka/README.md) — Kafka-topics som deployes til `dev-gcp` og `prod-gcp`.
- [`kafka-manager/`](kafka-manager/kafka-manager-dev.yaml) — `tiltakspenger-kafka-manager` i `dev-gcp`, som også deployes planlagt hverdager kl. 06 for å plukke opp nye releaser.
