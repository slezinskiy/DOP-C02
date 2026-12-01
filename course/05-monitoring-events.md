# 5. Моніторинг, логування, події (лекції 169–209)

⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)

<a id="l169"></a>
## ⬜ 169. [SAA] CloudWatch Metrics · 4min
- **Metric** — часовий ряд у **namespace** з **dimensions** (до 30).
- **Resolution**: standard (1 хв) і high-resolution (до 1 с).
- **EC2 basic (5 хв) vs detailed (1 хв) monitoring**; пам'яті немає. → [D4-012](../questiones/d4-monitoring-logging/D4-012.md)
- **Metric Streams** — потік у Firehose. → [D4-013](../questiones/d4-monitoring-logging/D4-013.md)
- Retention до **15 місяців**. → [D4-022](../questiones/d4-monitoring-logging/D4-022.md)

<a id="l170"></a>
## ⬜ 170. [DVA/SOA] CloudWatch Custom Metrics · 4min
- **Custom metrics** — `PutMetricData`; **StorageResolution** 1 або 60 с; приймає дані з минулого (2 тижні) і майбутнього (2 год).
- **Embedded Metric Format (EMF)** — метрики через структуровані логи.

<a id="l171"></a>
## ⬜ 171. CloudWatch Anomaly Detection · 1min
- **Anomaly detection** — ML-модель «очікуваного коридору» метрики; alarm на вихід за межі (band).

<a id="l172"></a>
## ⬜ 172. [SAA/DVA/SOA] CloudWatch Logs - Overview · 6min
- **Log group / log stream**, **retention** (1 день – назавжди), шифрування KMS.
- **Logs Insights** — мова запитів; **export to S3** (до 12 год, не real-time); **subscription filters** → Kinesis/Firehose/Lambda/OpenSearch.
- **Cross-account aggregation** — **destination** + subscription filter. → [D4-042](../questiones/d4-monitoring-logging/D4-042.md)

<a id="l173"></a>
## ⬜ 173. [SAA/DVA/SOA] CloudWatch Logs - Hands On · 9min
Практика CloudWatch Logs, Logs Insights.

<a id="l174"></a>
## ⬜ 174. [SAA/DVA/SOA] CloudWatch Logs - Live Tail - Hands On · 2min
- **Live Tail** — перегляд логів у реальному часі з фільтрами.

<a id="l175"></a>
## ⬜ 175. [DVA] CloudWatch Logs - Metric Filters · 1min
- **Metric filter** — шаблон по логах → CloudWatch-метрика; діє лише на **нові** записи; → alarm → SNS. → [D4-016](../questiones/d4-monitoring-logging/D4-016.md)

<a id="l176"></a>
## ⬜ 176. [DVA] CloudWatch Logs - Metric Filters Hands On · 4min
Практика metric filter + alarm.

<a id="l177"></a>
## ⬜ 177. All Kinds of Logs · 5min
- **Логи сервісів**: Lambda, API Gateway, CloudTrail, VPC Flow Logs, Route 53 Resolver query logs, ELB access logs, S3 access logs, CloudFront, Config, Network Firewall, WAF…
- Що куди: CloudWatch Logs / S3 / Firehose. → [D4-020](../questiones/d4-monitoring-logging/D4-020.md), [D4-026](../questiones/d4-monitoring-logging/D4-026.md)

<a id="l178"></a>
## ⬜ 178. [SAA/DVA] CloudWatch Agent & CloudWatch Logs Agent · 3min
- **CloudWatch Logs agent (старий)** — лише логи.
- **Unified CloudWatch agent** — логи + метрики ОС (memory, disk, процеси, netstat), StatsD/collectd; конфіг у Parameter Store. → [D4-011](../questiones/d4-monitoring-logging/D4-011.md), [D4-029](../questiones/d4-monitoring-logging/D4-029.md)

<a id="l179"></a>
## ⬜ 179. [SAA/DVA/SOA] CloudWatch Alarms - Overview · 4min
- **Alarm states**: OK, ALARM, INSUFFICIENT_DATA; **period**, **evaluation periods**, **datapoints to alarm** (M з N).
- **Targets**: EC2 actions (stop, terminate, reboot, **recover**), ASG, SNS, SSM OpsItem.
- **Composite alarms** (AND/OR) + actions suppressor. → [D4-015](../questiones/d4-monitoring-logging/D4-015.md)
- **EC2 recovery** на `StatusCheckFailed_System`. → [D3-032](../questiones/d3-resilient-cloud-solutions/D3-032.md)
- Alarm на **Logs metric filter**.

<a id="l180"></a>
## ⬜ 180. [SAA/DVA/SOA] CloudWatch Alarms - Hands On · 5min
Практика alarms (`set-alarm-state` для тесту).

<a id="l181"></a>
## ⬜ 181. [DVA/SOA] CloudWatch Synthetics · 3min
- **CloudWatch Synthetics canary** — скрипт (Node.js/Python, Puppeteer/Selenium) за розкладом перевіряє API/URL/UI; **blueprints**: heartbeat, API canary, broken link checker, visual monitoring, GUI workflow. → [D1-003](../questiones/d1-sdlc-automation/D1-003.md)

<a id="l182"></a>
## ⬜ 182. [SAA/DVA/SOA] Amazon Athena - Overview · 5min
- **Amazon Athena** — serverless SQL (Presto/Trino) по S3; оплата за скановані TB.
- Оптимізація: **колонкові формати** (Parquet/ORC), стиснення, **partitioning**, великі файли.
- **Federated query** — інші джерела через Lambda connectors.
- Аналіз логів ALB, CloudTrail, VPC Flow, S3 access. → [D4-003](../questiones/d4-monitoring-logging/D4-003.md)

<a id="l183"></a>
## ⬜ 183. [SAA/DVA/SOA] Amazon Athena - Hands On · 6min
Практика Athena + QuickSight.

<a id="l184"></a>
## ⬜ 184. [SAA/DVA/SOA] EventBridge - Overview · 7min
- **Amazon EventBridge** — шина подій (раніше CloudWatch Events).
- **Default / partner / custom event bus**; **rules** (event pattern або **schedule**); **targets**.
- **Archive & replay**; **schema registry**; **resource-based policy** для cross-account. → [D4-025](../questiones/d4-monitoring-logging/D4-025.md)

<a id="l185"></a>
## ⬜ 185. [SAA/DVA/SOA] EventBridge - Hands On · 6min
Практика EventBridge rule.

<a id="l186"></a>
## ⬜ 186. [SOA] EventBridge - Content Filtering Hands On · 6min
- **Content filtering** у event patterns: prefix/suffix, anything-but, numeric, exists, IP-address, wildcard, `$or`.

<a id="l187"></a>
## ⬜ 187. [SOA] EventBridge - Input Transformation Hands On · 7min
- **Input transformer** — `InputPathsMap` + `InputTemplate`: передати таргету лише потрібні поля в потрібному форматі.

<a id="l188"></a>
## ⬜ 188. [SAA/DVA/SOA] Amazon S3 - Event Notifications · 4min
- **S3 Event Notifications** — `s3:ObjectCreated`, `ObjectRemoved`, `Restore`, `Replication`… → SNS, SQS, Lambda (потрібні resource policies цілі). → [D5-005](../questiones/d5-incident-event-response/D5-005.md)
- **S3 → EventBridge** — усі події, складна фільтрація, багато таргетів, archive.

<a id="l189"></a>
## ⬜ 189. [SAA/DVA/SOA] Amazon S3 - Event Notifications Hands On · 6min
Практика S3 events.

<a id="l190"></a>
## ⬜ 190. Amazon S3 - Object Integrity · 2min
- **Object integrity** — **Content-MD5** заголовок і **checksums** (CRC32, CRC32C, SHA-1, SHA-256) при upload; **ETag**.

<a id="l191"></a>
## ⬜ 191. [SOA] AWS Health Dashboard - Overview · 2min
- **AWS Health Dashboard** — **Service health** (загальний стан AWS) і **Your account health** (події, що впливають на ваші ресурси).
- **Organizational view** — події всіх акаунтів.

<a id="l192"></a>
## ⬜ 192. [SOA] AWS Health Dashboard - Hands On · 2min
Практика Health Dashboard.

<a id="l193"></a>
## ⬜ 193. [SOA] AWS Health Dashboard - Events & Notifications · 2min
- **Health events → EventBridge** (`aws.health`): scheduled changes (retirement, maintenance), issues, `AWS_RISK_CREDENTIALS_EXPOSED`. → [D5-006](../questiones/d5-incident-event-response/D5-006.md), [D5-016](../questiones/d5-incident-event-response/D5-016.md)
- Реакція: Lambda, SSM Automation, SNS.

<a id="l194"></a>
## ⬜ 194. [SOA] EC2 Instance Status Checks - Overview · 5min
- **System status check** — проблеми хоста AWS (живлення, мережа) → **stop/start** (міграція на інший хост) або **EC2 recover**.
- **Instance status check** — проблеми ОС (пам'ять, мережа ОС, kernel) → reboot / виправити конфігурацію.
- **Attached EBS status check**.
- **Auto recovery** — `StatusCheckFailed_System` alarm + recover action (зберігає ID, IP, EBS) або простий автовідновлення за замовчуванням. → [D3-032](../questiones/d3-resilient-cloud-solutions/D3-032.md)

<a id="l195"></a>
## ⬜ 195. [SOA] EC2 Instance Status Checks - Hands On · 6min
Практика status checks.

<a id="l196"></a>
## ⬜ 196. [SAA/DVA/SOA] CloudTrail - Overview · 6min
- **AWS CloudTrail** — журнал API-викликів (консоль, SDK, CLI, сервіси).
- **Management events** (за замовчуванням), **data events** (S3 object, Lambda invoke — окремо, платно), **Insights events** (аномалії).
- **Event history** — 90 днів; довше — trail у S3 + Athena.
- **Organization trail**, **log file integrity validation**. → [D4-037](../questiones/d4-monitoring-logging/D4-037.md)
- **CloudTrail Lake** — SQL по подіях.

<a id="l197"></a>
## ⬜ 197. [SAA/DVA/SOA] CloudTrail - Hands On · 2min
Практика CloudTrail.

<a id="l198"></a>
## ⬜ 198. [SAA/DVA/SOA] CloudTrail - EventBridge Integration · 2min
- **CloudTrail → EventBridge** — rule «AWS API Call via CloudTrail» на будь-який API-виклик (наприклад, DeleteTable, AuthorizeSecurityGroupIngress) → SNS/Lambda. → [D5-017](../questiones/d5-incident-event-response/D5-017.md), [D5-011](../questiones/d5-incident-event-response/D5-011.md)

<a id="l199"></a>
## ⬜ 199. [DVA] SQS - Dead Letter Queues · 3min
- **Dead Letter Queue (DLQ)** — черга для повідомлень, що не оброблені після `maxReceiveCount`.
- DLQ FIFO-черги — теж FIFO; retention DLQ ставити довшим.
- **Redrive to source** — повернути повідомлення з DLQ на обробку.

<a id="l200"></a>
## ⬜ 200. [DVA] SQS - Dead Letter Queues - Hands On · 4min
Практика DLQ і redrive.

<a id="l201"></a>
## ⬜ 201. SNS - Redrive Policy · 1min
- **SNS redrive policy** — DLQ (SQS) на рівні **підписки** для повідомлень, які не вдалося доставити.

<a id="l202"></a>
## ⬜ 202. AWS X-Ray · 1min
- **AWS X-Ray** — розподілений трейсинг: **segments**, **subsegments**, **trace**, **service map**, **sampling**, **annotations** (індексуються) vs **metadata**.
- Потрібні SDK/agent (X-Ray daemon) + IAM права.

<a id="l203"></a>
## ⬜ 203. [DVA] AWS X-Ray with Beanstalk · 4min
- **X-Ray з Beanstalk** — увімкнути daemon опцією в `.ebextensions` (`XRayEnabled: true`) + роль інстансу з правами X-Ray. → [D4-023](../questiones/d4-monitoring-logging/D4-023.md)

<a id="l204"></a>
## ⬜ 204. [DVA] AWS Distro for OpenTelemetry · 3min
- **AWS Distro for OpenTelemetry (ADOT)** — дистрибутив OpenTelemetry: трейси й метрики в X-Ray, CloudWatch, AMP, сторонні системи; заміна X-Ray SDK. → [D4-014](../questiones/d4-monitoring-logging/D4-014.md)

<a id="l205"></a>
## ⬜ 205. [SAA/SOA] AWS Config - Overview · 5min
- **AWS Config** — запис конфігурацій ресурсів і їх змін (configuration items, timeline).
- **Config rules**: AWS managed і custom (Lambda або **Guard**), тригер — **configuration change** або **periodic**.
- **Remediation** — SSM Automation documents (ручна або **automatic** з retry). → [D4-008](../questiones/d4-monitoring-logging/D4-008.md), [D6-020](../questiones/d6-security-compliance/D6-020.md)
- Config **не запобігає** — лише виявляє.
- Сповіщення — EventBridge / SNS.

<a id="l206"></a>
## ⬜ 206. [SAA/SOA] AWS Config - Hands On · 10min
Практика Config rules + remediation.

<a id="l207"></a>
## ⬜ 207. AWS Config - Configurations Recorder and Aggregator · 3min
- **Configuration recorder** — що записувати (усі ресурси / вибрані; continuous vs daily recording).
- **Aggregator** — дані з багатьох акаунтів/регіонів в одному (з Organizations або авторизацією акаунтів). → [D3-039](../questiones/d3-resilient-cloud-solutions/D3-039.md)

<a id="l208"></a>
## ⬜ 208. AWS Config - Conformance Packs · 3min
- **Conformance pack** — набір правил + remediation як один YAML (CloudFormation-подібний); розгортається на акаунт або організацію; шаблони (CIS, PCI, HIPAA). → [D6-015](../questiones/d6-security-compliance/D6-015.md)

<a id="l209"></a>
## ⬜ 209. AWS Config - Organizational Rules · 2min
- **Organizational Config rules** — розгортання правил з management/delegated admin акаунта на всю організацію.


---
⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)
