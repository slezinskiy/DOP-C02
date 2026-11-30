# Domain 3: Resilient Cloud Solutions

**Стійкі хмарні рішення** · вага на іспиті DOP-C02: **15%** · питань у цій добірці: **45**

📖 Теорія та шпаргалка: [guides/d3-resilient-cloud-solutions.md](../../guides/d3-resilient-cloud-solutions.md) · ⬅️ [Усі домени](../README.md)

| # | Тема (суть) | Тип | Пастка |
|---|---|---|---|
| [D3-001](D3-001.md) | SMB (Windows) і NFS (Linux) одночасно + реплікація в інший регіон | single | [limits](../../tricky-questions.md#trap-limits) |
| [D3-002](D3-002.md) | повторна реплікація об'єктів зі статусом FAILED | single | [existing-data](../../tricky-questions.md#trap-existing-data) |
| [D3-003](D3-003.md) | active-passive S3 з однією точкою доступу | select 3 | [almost](../../tricky-questions.md#trap-almost) |
| [D3-004](D3-004.md) | ECS on EC2: capacity provider з managed scaling (ємність слідує за потребою задач, метрика CapacityProvider… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D3-005](D3-005.md) | Lambda в акаунті B | select 2 | — |
| [D3-006](D3-006.md) | Aurora Global Database: switchover (раніше managed planned failover) — без втрати даних, для планових перен… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D3-007](D3-007.md) | масштабування воркерів за чергою | single | — |
| [D3-008](D3-008.md) | RTO 3 год / RPO 15 хв, дешево | single | — |
| [D3-009](D3-009.md) | ASG за замовчуванням використовує EC2 health checks (стан інстансу, а не застосунку). Треба (1) увімкнути E… | select 2 | [almost](../../tricky-questions.md#trap-almost) |
| [D3-010](D3-010.md) | EKS: HPA (поди за CPU) + Cluster Autoscaler (ноди, коли поди Pending). | single | — |
| [D3-011](D3-011.md) | AWS Backup Vault Lock: без ChangeableForDays — governance mode (можна видалити з правами); з ChangeableForD… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D3-012](D3-012.md) | ARC zonal shift — тимчасово (з expiration) відводить трафік від AZ на ALB/NLB, сам повертається після закін… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D3-013](D3-013.md) | ECS autoscaling на кастомній метриці: метрика має бути агрегованою по сервісу (спільні dimensions, напр. Se… | select 2 | — |
| [D3-014](D3-014.md) | AWS Resilience Hub — оцінка застосунку на відповідність RTO/RPO політиці; у пайплайні провал стадії, якщо с… | single | — |
| [D3-015](D3-015.md) | HPA (CPU, Metrics Server, requests) + Karpenter (NodePool: швидко додає ноди під Pending поди і консолідує/… | select 2 | — |
| [D3-016](D3-016.md) | зонний shift через ARC zonal shift; cross-zone має лишатися — target group «inherit» від ALB. | single | — |
| [D3-017](D3-017.md) | CloudFront + Origin Shield (менше запитів до origin) + origin group (primary S3 + replica S3) для origin fa… | single | — |
| [D3-018](D3-018.md) | On-prem NetApp ONTAP | single | — |
| [D3-019](D3-019.md) | (1) warm pool (Stopped) — заздалегідь ініціалізовані інстанси для швидкого scale-out; (2) окрема Spot ASG д… | select 2 | [limits](../../tricky-questions.md#trap-limits) |
| [D3-020](D3-020.md) | cold starts | single | [almost](../../tricky-questions.md#trap-almost) |
| [D3-021](D3-021.md) | WebSocket + cookie stickiness | single | — |
| [D3-022](D3-022.md) | прибрати керування серверами без переписування | single | — |
| [D3-023](D3-023.md) | SMB+NFS, SSD, sub-ms | select 3 | [limits](../../tricky-questions.md#trap-limits) |
| [D3-024](D3-024.md) | active-active мультирегіон serverless: DynamoDB global tables + API Gateway/Lambda в обох регіонах + Route … | select 3 | — |
| [D3-025](D3-025.md) | rds.global_db_rpo — Aurora PostgreSQL зупиняє записи, якщо всі secondary відстають більше RPO. Додати ще од… | single | — |
| [D3-026](D3-026.md) | ELB health checks на ASG + AWS Config managed rule autoscaling-group-elb-healthcheck-required + EventBridge | single | — |
| [D3-027](D3-027.md) | латентність першого сплеску (init) | select 3 | [almost](../../tricky-questions.md#trap-almost) |
| [D3-028](D3-028.md) | RPO < 1 хв, RTO < 1 год, мінімум ідлової ємності, тестування без переривання | single | — |
| [D3-029](D3-029.md) | pilot light з RTO/RPO 25 хв: CloudFront origin failover на ALB DR-регіону, ASG з desired=0, OpenSearch DR-д… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D3-030](D3-030.md) | не кешований TCP/WebSocket трафік, глобальні клієнти, швидкий failover | single | — |
| [D3-031](D3-031.md) | backlog per instance: допустима черга на інстанс = 10 хв × 60 / 2 с = 300 повідомлень. Target tracking на A… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D3-032](D3-032.md) | апаратна проблема хоста → alarm на StatusCheckFailed_System + дія EC2 recover (зберігає instance ID, IP, EBS). | single | [almost](../../tricky-questions.md#trap-almost) |
| [D3-033](D3-033.md) | FSx ONTAP DR в іншому регіоні з RPO 15 хв → SnapMirror з розкладом 5 хв. | single | — |
| [D3-034](D3-034.md) | AWS FIS: дія aws:rds:failover-db-cluster для Aurora; stop condition = CloudWatch alarm (зупиняє експеримент… | select 2 | — |
| [D3-035](D3-035.md) | Route 53 weighted 100 / 0 + health check: запис з вагою 0 отримує трафік лише коли всі ненульові записи нез… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D3-036](D3-036.md) | розширення в us-west-2: S3 MRAP + двостороння реплікація; ECR replication + NLB + ECS у новому регіоні + Ro… | select 3 | [almost](../../tricky-questions.md#trap-almost) |
| [D3-037](D3-037.md) | CloudFormation UpdatePolicy: AutoScalingRollingUpdate (батчами, MinInstancesInService=4), AutoScalingReplac… | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D3-038](D3-038.md) | Aurora Global Database реплікує весь кластер, але з мінімальним рефакторингом: глобальні таблиці в одному к… | single | — |
| [D3-039](D3-039.md) | hardened AMI: SSM Automation створює AMI в центральному акаунті і шарить (launch permissions), старий AMI —… | select 2 | — |
| [D3-040](D3-040.md) | клієнти кешують DNS | single | — |
| [D3-041](D3-041.md) | health check має перевіряти залежності (БД) і повертати відповідний HTTP-код — ALB перевіряє лише статус-код. | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D3-042](D3-042.md) | шифрування in transit | single | [limits](../../tricky-questions.md#trap-limits) |
| [D3-043](D3-043.md) | golden AMI зі встановленим застосунком + динамічна конфігурація в User Data; кеш потрібен живий, тому з AMI… | single | — |
| [D3-044](D3-044.md) | DAX — кеш для DynamoDB (мікросекунди, без змін коду крім клієнта); CloudFront — кеш для S3. | single | — |
| [D3-045](D3-045.md) | (застаріле питання) EFS DR без peering | single | [legacy](../../tricky-questions.md#trap-legacy) |
