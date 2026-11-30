# 📖 Домен 4 — Monitoring and Logging (15%)

Що перевіряють: CloudWatch (метрики, alarms, логи, Insights, agent), CloudTrail, збір і централізація логів, аналітика (Athena, QuickSight, OpenSearch), трейсинг (X-Ray, ADOT), моніторинг контейнерів.

⬅️ [Усі гайди](README.md) · 📂 [Питання домену](../questiones/d4-monitoring-logging/README.md) · 📚 [Глосарій](../glossary.md)

---

## 1. CloudWatch Metrics

- **Basic monitoring** EC2 — 5 хв; **detailed** — 1 хв. **Пам'яті та диска** в стандартних метриках EC2 **немає** (гіпервізор не бачить ОС) → **CloudWatch agent** — [D4-012](../questiones/d4-monitoring-logging/D4-012.md), [D4-011](../questiones/d4-monitoring-logging/D4-011.md).
- **High-resolution** кастомні метрики — до 1 с; alarms з періодом 10/30 с лише на них — [D4-027](../questiones/d4-monitoring-logging/D4-027.md).
- **Retention**: < 60 с — 3 год; 1 хв — 15 днів; 5 хв — 63 дні; 1 год — **455 днів (15 міс.)**. Довше → Metric Streams → Firehose → S3 — [D4-022](../questiones/d4-monitoring-logging/D4-022.md), [D4-013](../questiones/d4-monitoring-logging/D4-013.md).
- **Статистики**: Average, Sum, Minimum, **Maximum** (піки — [D4-001](../questiones/d4-monitoring-logging/D4-001.md)), SampleCount, percentiles (p99).
- **Metrics Insights** — SQL-подібні запити по метриках — [D4-033](../questiones/d4-monitoring-logging/D4-033.md).
- **Anomaly detection** — модель «нормального» коридору.

## 2. Alarms

- Дії: SNS, Auto Scaling, EC2 (stop/terminate/reboot/**recover**), Systems Manager OpsItem/Incident.
- **Composite alarm**: `ALARM(a) AND ALARM(b)` + **actions suppressor** (наприклад, alarm «DeploymentInProgress») — [D4-015](../questiones/d4-monitoring-logging/D4-015.md).
- Alarm сам по собі не читає логи — спочатку **metric filter** → метрика → alarm — [D4-016](../questiones/d4-monitoring-logging/D4-016.md), [D4-038](../questiones/d4-monitoring-logging/D4-038.md), [D4-018](../questiones/d4-monitoring-logging/D4-018.md).
- `INSIGHT_RULE_METRIC` — alarm на правило Contributor Insights — [D4-002](../questiones/d4-monitoring-logging/D4-002.md).

## 3. CloudWatch Logs

| Функція | Для чого | Питання |
|---|---|---|
| **Metric filter** | лог → метрика (кількість помилок, значення) | [D4-010](../questiones/d4-monitoring-logging/D4-010.md), [D4-038](../questiones/d4-monitoring-logging/D4-038.md) |
| **Subscription filter** | потік у Lambda / Kinesis / **Firehose** / OpenSearch; cross-account через **destination** | [D4-042](../questiones/d4-monitoring-logging/D4-042.md), [D4-006](../questiones/d4-monitoring-logging/D4-006.md), [D4-017](../questiones/d4-monitoring-logging/D4-017.md) |
| **Logs Insights** | інтерактивні запити, візуалізації (у т.ч. pie), віджет дашборду | [D4-032](../questiones/d4-monitoring-logging/D4-032.md) |
| **Contributor Insights** | топ-N контриб'юторів | [D4-002](../questiones/d4-monitoring-logging/D4-002.md), [D4-028](../questiones/d4-monitoring-logging/D4-028.md) |
| **Data protection policy** | маскування PII; бачити оригінал — `logs:Unmask` | [D6-014](../questiones/d6-security-compliance/D6-014.md) |
| Export to S3 | пакетне, не real-time | |
| Метрика `IncomingBytes` (AWS/Logs) | хто «їсть» ingest | [D4-019](../questiones/d4-monitoring-logging/D4-019.md) |

**Централізація логів з багатьох акаунтів**: subscription filter → log **destination** у центральному акаунті → **Firehose → S3** (немає провізіювання) — [D4-042](../questiones/d4-monitoring-logging/D4-042.md).

## 4. CloudWatch agent

- Метрики ОС (`mem_used_percent`, `disk_used_percent`), логи файлів, **StatsD** і collectd — [D4-029](../questiones/d4-monitoring-logging/D4-029.md).
- Конфіг у **Parameter Store** → розкатка **State Manager** — [D4-011](../questiones/d4-monitoring-logging/D4-011.md).
- `aggregation_dimensions: [["AutoScalingGroupName"]]` — одна метрика на ASG для скейлінгу.
- `append_dimensions` додає InstanceId, ImageId тощо.

## 5. Контейнери

- **ECS**: log driver **awslogs** у task definition. На EC2 launch type права на CloudWatch Logs — роль інстансу / execution role, а не task role — [D4-030](../questiones/d4-monitoring-logging/D4-030.md), [D4-035](../questiones/d4-monitoring-logging/D4-035.md).
- **EKS Container Insights**: CloudWatch agent або **ADOT** як DaemonSet + **Fluent Bit** для логів; на **Fargate** немає DaemonSet → StatefulSet/sidecar; права через **IRSA** (потрібен OIDC provider) або Pod Identity; політика **CloudWatchAgentServerPolicy** — [D4-014](../questiones/d4-monitoring-logging/D4-014.md), [D4-031](../questiones/d4-monitoring-logging/D4-031.md), [D4-018](../questiones/d4-monitoring-logging/D4-018.md).
- Prometheus без серверів → **Amazon Managed Service for Prometheus** (+ managed collector) + **Amazon Managed Grafana** — [D4-009](../questiones/d4-monitoring-logging/D4-009.md).

## 6. Трейсинг

- **X-Ray**: trace map, segments/subsegments, annotations (індексуються для фільтрів), metadata (ні), groups, sampling rules. Шлях запиту крізь мікросервіси — [D4-023](../questiones/d4-monitoring-logging/D4-023.md).
- **ADOT** (OpenTelemetry) — вендор-нейтральний збір метрик/трейсів.
- **Synthetics canaries** — синтетичні user journeys — [D1-003](../questiones/d1-sdlc-automation/D1-003.md), [D5-013](../questiones/d5-incident-event-response/D5-013.md).

## 7. CloudTrail

- **Management events** — за замовчуванням (90 днів Event history без trail).
- **Data events** (S3 GetObject/PutObject, Lambda Invoke, DynamoDB items) — треба вмикати окремо — [D4-033](../questiones/d4-monitoring-logging/D4-033.md).
- **Insights events** — аномальна кількість API-викликів.
- **Organization trail** — один trail на всю організацію — [D4-010](../questiones/d4-monitoring-logging/D4-010.md), [D4-028](../questiones/d4-monitoring-logging/D4-028.md).
- **Log file integrity validation** — digest-файли, доказ незмінності — [D4-037](../questiones/d4-monitoring-logging/D4-037.md).
- Невдалі запити з **невалідними креденшелами** CloudTrail може не зафіксувати → **S3 server access logs** — [D4-020](../questiones/d4-monitoring-logging/D4-020.md).
- Події API → **EventBridge** «AWS API Call via CloudTrail» (найдешевше real-time сповіщення) — [D5-017](../questiones/d5-incident-event-response/D5-017.md), [D5-011](../questiones/d5-incident-event-response/D5-011.md).

## 8. Логи сервісів

| Сервіс | Логи | Куди |
|---|---|---|
| ALB / NLB | access logs (на рівні **LB**) | S3 — [D4-003](../questiones/d4-monitoring-logging/D4-003.md) |
| S3 | server access logs | S3 (best effort) — [D4-026](../questiones/d4-monitoring-logging/D4-026.md) |
| VPC | Flow Logs (default/custom format) | CloudWatch Logs, S3, Firehose — [D6-003](../questiones/d6-security-compliance/D6-003.md) |
| Network Firewall | flow/alert logs | S3, CloudWatch Logs, **Firehose** — [D4-007](../questiones/d4-monitoring-logging/D4-007.md) |
| CloudFront | standard/real-time logs | S3 / Kinesis |
| EventBridge | — | CloudWatch Logs як target, archive, DLQ — [D4-004](../questiones/d4-monitoring-logging/D4-004.md) |

## 9. Аналітика

- **Athena** — SQL по S3 за скановані байти (рідкі запити — найдешевше) — [D4-003](../questiones/d4-monitoring-logging/D4-003.md), [D4-026](../questiones/d4-monitoring-logging/D4-026.md).
- **Glue crawler** → Data Catalog → Athena → **QuickSight (Quick Sight)** дашборди — [D4-005](../questiones/d4-monitoring-logging/D4-005.md).
- **Firehose + Lambda transformation** — збагачення до запису в S3 — [D4-007](../questiones/d4-monitoring-logging/D4-007.md).
- Redshift / EMR / OpenSearch — потребують провізіювання (часто дистрактори для «least cost»).

## 10. Мультиакаунт-моніторинг

- **CloudWatch cross-account observability** (monitoring account + source accounts через Organizations) — метрики, логи, трейси в одному місці — [D4-024](../questiones/d4-monitoring-logging/D4-024.md).
- **EventBridge cross-account**: resource policy на шині-отримувачі + rule-відправник — [D4-025](../questiones/d4-monitoring-logging/D4-025.md), [D5-009](../questiones/d5-incident-event-response/D5-009.md).

## 11. Ключові фрази

| Якщо в умові… | …то |
|---|---|
| «memory / disk metrics» | CloudWatch agent |
| «1-minute EC2 metrics» | detailed monitoring |
| «retain metrics 7 years» | Metric Streams → Firehose → S3 |
| «alert on log pattern» | metric filter → alarm → SNS |
| «top N contributors» | Contributor Insights |
| «both conditions, ignore during deploy» | composite alarm + suppressor |
| «logs from many accounts, no storage provisioning» | destination → Firehose → S3 |
| «prove logs not tampered» | CloudTrail integrity validation |
| «failed auth requests to S3» | S3 server access logs |
| «which service in the chain is slow» | X-Ray |
| «Fargate + Container Insights» | ADOT StatefulSet/sidecar, IRSA |

➡️ Далі: [Домен 5 — Incident Response](d5-incident-event-response.md)
