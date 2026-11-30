# Domain 4: Monitoring and Logging

**Моніторинг і логування** · вага на іспиті DOP-C02: **15%** · питань у цій добірці: **42**

📖 Теорія та шпаргалка: [guides/d4-monitoring-logging.md](../../guides/d4-monitoring-logging.md) · ⬅️ [Усі домени](../README.md)

| # | Тема (суть) | Тип | Пастка |
|---|---|---|---|
| [D4-001](D4-001.md) | «пікове» значення за період | single | [almost](../../tricky-questions.md#trap-almost) |
| [D4-002](D4-002.md) | «один інстанс дає > 50% помилок» | select 2 | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D4-003](D4-003.md) | логи перед термінацією | select 3 | [scope](../../tricky-questions.md#trap-scope) |
| [D4-004](D4-004.md) | без змін коду: (1) DLQ для таргету EventBridge — лише SQS standard (FIFO не підтримується); (2) CloudTrail … | select 3 | [limits](../../tricky-questions.md#trap-limits) |
| [D4-005](D4-005.md) | EventBridge schedule | select 3 | — |
| [D4-006](D4-006.md) | безперервна доставка логів з багатьох акаунтів у S3 в архівний акаунт з CMK | single | — |
| [D4-007](D4-007.md) | збагачення/трансформація логів до потрапляння в S3 | single | — |
| [D4-008](D4-008.md) | AWS Config rule s3-bucket-logging-enabled + auto remediation з AWS managed runbook AWS-ConfigureS3BucketLog… | select 2 | [almost](../../tricky-questions.md#trap-almost) |
| [D4-009](D4-009.md) | без Prometheus-серверів, PromQL, Grafana SSO, алерти в SNS | single | — |
| [D4-010](D4-010.md) | organization trail | single | [scope](../../tricky-questions.md#trap-scope) |
| [D4-011](D4-011.md) | CloudWatch agent config у Parameter Store, метрика mem_used_percent з aggregation_dimensions: AutoScalingGr… | single | [limits](../../tricky-questions.md#trap-limits) |
| [D4-012](D4-012.md) | EC2 не бачить пам'ять ОС (гіпервізор) | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D4-013](D4-013.md) | CloudWatch Metric Streams (весь namespace | single | — |
| [D4-014](D4-014.md) | EKS Fargate + Container Insights через ADOT: на Fargate немає DaemonSet | select 3 | [limits](../../tricky-questions.md#trap-limits) |
| [D4-015](D4-015.md) | composite alarm з ALARM(A) AND ALARM(B) + actions suppressor = DeploymentInProgress. | single | [almost](../../tricky-questions.md#trap-almost) |
| [D4-016](D4-016.md) | metric filter («Critical») → кастомна метрика → alarm → SNS. | single | — |
| [D4-017](D4-017.md) | CloudWatch Logs subscription filter на події логіну | single | — |
| [D4-018](D4-018.md) | CloudWatch agent + Fluent Bit (Container Insights) з IRSA/Pod Identity; metric alarms на CPU/memory/node fa… | select 3 | — |
| [D4-019](D4-019.md) | хто більше всього споживає ingest → метрика IncomingBytes у AWS/Logs з виміром LogGroupName. | single | — |
| [D4-020](D4-020.md) | записи запитів, включно з невдалою автентифікацією → S3 server access logs (best effort). | single | [limits](../../tricky-questions.md#trap-limits) |
| [D4-021](D4-021.md) | незалежно від способу створення VPC → AWS Config rule vpc-flow-logs-enabled + auto-remediation. | single | [scope](../../tricky-questions.md#trap-scope) |
| [D4-022](D4-022.md) | CloudWatch metrics зберігаються максимум 15 місяців (1-хв дані — 15 днів, 5-хв — 63 дні, 1-год — 455 днів).… | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D4-023](D4-023.md) | розподілений трейсинг між мікросервісами → AWS X-Ray (trace map, фільтри за latency/errors). | single | — |
| [D4-024](D4-024.md) | CloudWatch cross-account observability (monitoring account + source accounts через Organizations — автомати… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D4-025](D4-025.md) | cross-account EventBridge: resource policy на шині-отримувачі (monitoring) дозволяє PutEvents; у source-ака… | single | [direction](../../tricky-questions.md#trap-direction) |
| [D4-026](D4-026.md) | аналіз GET-запитів → S3 server access logs + Athena. | single | — |
| [D4-027](D4-027.md) | detailed monitoring (1 хв) + custom app metrics + alarms + CloudWatch Logs / Logs Insights. | single | — |
| [D4-028](D4-028.md) | рейтинг найактивніших principals | single | — |
| [D4-029](D4-029.md) | CloudWatch agent має вбудований StatsD (і collectd) listener. | single | — |
| [D4-030](D4-030.md) | логи контейнерів ECS | single | [almost](../../tricky-questions.md#trap-almost) |
| [D4-031](D4-031.md) | EKS memory метрики на рівні застосунку | select 3 | — |
| [D4-032](D4-032.md) | Logs Insights може візуалізувати результат stats count() by tier як pie chart і додати як віджет дашборду. | single | — |
| [D4-033](D4-033.md) | organization trail з S3 data events | single | — |
| [D4-034](D4-034.md) | lifecycle hook + Run Command | select 3 | — |
| [D4-035](D4-035.md) | дубль D4-030 — awslogs + IAM instance role. | single | [almost](../../tricky-questions.md#trap-almost) |
| [D4-036](D4-036.md) | комплаєнс тегів → AWS Config (required-tags) → дані в S3 → QuickSight. | single | — |
| [D4-037](D4-037.md) | незмінність логів → CloudTrail log file integrity validation (digest files, SHA-256 + підпис) і validate-logs. | single | — |
| [D4-038](D4-038.md) | metric filter → метрика → alarm → SNS email. Metric filter не має «target». | single | [almost](../../tricky-questions.md#trap-almost) |
| [D4-039](D4-039.md) | StackSet для CloudTrail (усі акаунти/регіони) + StackSet для AWS Config і rule cloudtrail-enabled + aggrega… | single | — |
| [D4-040](D4-040.md) | Config rule cloudtrail-enabled + EventBridge на NON_COMPLIANT | single | [polling](../../tricky-questions.md#trap-polling) |
| [D4-041](D4-041.md) | SSM Inventory (список пакетів) | select 2 | — |
| [D4-042](D4-042.md) | централізація логів: CloudWatch Logs destination у центральному акаунті + subscription filters у source-ака… | single | [overhead](../../tricky-questions.md#trap-overhead) |
