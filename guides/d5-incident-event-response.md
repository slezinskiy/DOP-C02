# 📖 Домен 5 — Incident and Event Response (14%)

Що перевіряють: event-driven автоматизацію (EventBridge, AWS Health, Config, CloudTrail події), автоматичну ремедіацію (SSM Automation, Lambda, Step Functions), діагностику збоїв деплою та інфраструктури.

⬅️ [Усі гайди](README.md) · 📂 [Питання домену](../questiones/d5-incident-event-response/README.md) · 📚 [Глосарій](../glossary.md)

---

## 1. Ментальна модель: «Джерело → Шина → Дія»

```
Джерело події                 Маршрутизація             Дія / ремедіація
──────────────                ─────────────             ────────────────
AWS Health  ─┐                                       ┌─ SSM Automation runbook
CloudTrail API calls ─┤                              ├─ Lambda
AWS Config compliance ─┼──►  EventBridge rule  ──────┼─ Step Functions
GuardDuty / Security Hub ─┤   (pattern / schedule)   ├─ SNS / Chatbot
ASG lifecycle / EC2 state ─┤                         ├─ SQS (DLQ, буфер)
CodePipeline/CodeDeploy ─┘                           └─ інша шина (cross-account)
```

Майже кожне питання домену зводиться до вибору **правильного джерела** і **найпростішої дії**.

## 2. AWS Health

- Події про **ваш акаунт**: scheduled retirement, maintenance, issue — в EventBridge з `source: aws.health`.
- **Scheduled retirement EBS-backed** → runbook `AWS-RestartEC2Instance` (**stop/start**, не reboot — reboot лишає на тому ж хості) — [D5-006](../questiones/d5-incident-event-response/D5-006.md), [D5-024](../questiones/d5-incident-event-response/D5-024.md).
- Не одразу, а в **maintenance window** → Lambda реєструє task у вікні — [D5-015](../questiones/d5-incident-event-response/D5-015.md).
- **`AWS_RISK_CREDENTIALS_EXPOSED`** — це подія **Health**, а не CloudTrail — [D5-016](../questiones/d5-incident-event-response/D5-016.md).
- Health Dashboard не публікує в SNS напряму; кореляція з метриками — EventBridge (+ archive) → CloudWatch Logs — [D5-013](../questiones/d5-incident-event-response/D5-013.md).

## 3. EventBridge: що треба пам'ятати

- **Default bus** отримує події AWS-сервісів **свого акаунта і регіону**.
- **Cross-account**: resource policy на шині-отримувачі + rule-відправник з target «event bus in another account» — [D5-009](../questiones/d5-incident-event-response/D5-009.md), [D4-025](../questiones/d4-monitoring-logging/D4-025.md).
- **Archive / replay** — зберегти й повторити події.
- **DLQ** для таргету — лише **SQS standard**; retry policy (до 24 год / 185 спроб) — [D4-004](../questiones/d4-monitoring-logging/D4-004.md).
- **Pipes** — точка-точка з фільтрацією/збагаченням (але споживач стріму лишається окремим) — [D5-008](../questiones/d5-incident-event-response/D5-008.md).
- **Scheduler / schedule rules** — cron/rate.
- Targets напряму: Step Functions, SSM Automation, Run Command, CodePipeline, CodeBuild, ECS task, SNS, SQS, Lambda… — **не додавайте Lambda-посередника**, якщо таргет підтримується напряму — [D5-010](../questiones/d5-incident-event-response/D5-010.md).

## 4. ASG lifecycle hooks

```
Pending → Pending:Wait → Pending:Proceed → InService
InService → Terminating → Terminating:Wait → Terminating:Proceed → Terminated
```
- Перед термінацією зібрати логи / вийти з домену / зробити AMI: hook (Terminating:Wait) → EventBridge → SSM Automation / Run Command → `CompleteLifecycleAction` — [D5-014](../questiones/d5-incident-event-response/D5-014.md), [D4-003](../questiones/d4-monitoring-logging/D4-003.md), [D4-034](../questiones/d4-monitoring-logging/D4-034.md).
- Станів `Terminating:Pending` не існує.

## 5. Діагностика збоїв

| Проблема | Де шукати |
|---|---|
| CodeDeploy lifecycle script failed | `/opt/codedeploy-agent/deployment-root/<group>/<deployment>/logs/scripts.log`, `/var/log/aws/codedeploy-agent/` → CloudWatch agent → Logs Insights — [D5-007](../questiones/d5-incident-event-response/D5-007.md), [D5-012](../questiones/d5-incident-event-response/D5-012.md) |
| AllowTraffic failed, логи чисті | health checks target group — [D1-006](../questiones/d1-sdlc-automation/D1-006.md) |
| Змішані версії після «успішного» деплою | scale-out під час деплою — [D5-004](../questiones/d5-incident-event-response/D5-004.md) |
| ECS задачі перезапускаються під час деплою | health check grace period, circuit breaker — [D5-020](../questiones/d5-incident-event-response/D5-020.md) |
| EKS NodeCreationFailure | `AWSSupport-TroubleshootEKSWorkerNode` — [D5-001](../questiones/d5-incident-event-response/D5-001.md) |
| CFN `UPDATE_ROLLBACK_FAILED` | виправити → `ContinueUpdateRollback` — [D5-002](../questiones/d5-incident-event-response/D5-002.md) |
| CFN стек впав — чому | Detect root cause — [D5-003](../questiones/d5-incident-event-response/D5-003.md) |
| Custom resource висить | не надіслано відповідь на ResponseURL — [D5-018](../questiones/d5-incident-event-response/D5-018.md) |
| S3 → Lambda не викликається | resource policy Lambda — [D5-005](../questiones/d5-incident-event-response/D5-005.md) |
| Config custom rule не викликає Lambda | resource policy Lambda — [D6-031](../questiones/d6-security-compliance/D6-031.md) |
| CodeBuild у VPC не бачить інтернет | private subnet + NAT — [D5-022](../questiones/d5-incident-event-response/D5-022.md) |
| Lambda throttling на DynamoDB Stream | ≤2 споживачі на шард → fan-out через SNS — [D5-008](../questiones/d5-incident-event-response/D5-008.md) |
| KCL відстає | більше воркерів (ASG за MillisBehindLatest), більший retention — [D5-034](../questiones/d5-incident-event-response/D5-034.md) |

## 6. Автоматизована ремедіація — шаблони

| Сценарій | Рішення |
|---|---|
| Ресурс став non-compliant | AWS Config rule + **auto-remediation** (SSM Automation runbook) — [D4-008](../questiones/d4-monitoring-logging/D4-008.md), [D6-020](../questiones/d6-security-compliance/D6-020.md) |
| Аварійна подія інфраструктури | Health → EventBridge → SSM Automation |
| Підозріла активність | GuardDuty → EventBridge → Lambda/SSM/SNS — [D6-043](../questiones/d6-security-compliance/D6-043.md) |
| Автотегування нових ресурсів | EventBridge (CloudTrail API call) → Lambda — [D5-011](../questiones/d5-incident-event-response/D5-011.md) |
| Потрібне ручне підтвердження | SSM Automation з кроком **`aws:approve`** — [D5-019](../questiones/d5-incident-event-response/D5-019.md) |
| Багатокрокова логіка з гілками, аудит | **Step Functions** — [D5-031](../questiones/d5-incident-event-response/D5-031.md), [D5-016](../questiones/d5-incident-event-response/D5-016.md) |
| Масова паралельна обробка подій | **Express** workflow (async) — [D5-010](../questiones/d5-incident-event-response/D5-010.md) |

## 7. Ключові фрази

| Якщо в умові… | …то |
|---|---|
| «scheduled for retirement» | Health → stop/start (AWS-RestartEC2Instance) |
| «credentials exposed» | Health event AWS_RISK_CREDENTIALS_EXPOSED |
| «notify when API X is called» | EventBridge + CloudTrail |
| «before termination do X» | lifecycle hook Terminating:Wait |
| «isolate instance for troubleshooting» | Standby |
| «manual approval before action» | SSM `aws:approve` / CodePipeline approval |
| «auditable workflow» | Step Functions |
| «throttling on stream, more consumers» | fan-out (SNS) |

➡️ Далі: [Домен 6 — Security](d6-security-compliance.md)
