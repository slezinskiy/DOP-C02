# Domain 5: Incident and Event Response

**Реагування на інциденти та події** · вага на іспиті DOP-C02: **14%** · питань у цій добірці: **34**

📖 Теорія та шпаргалка: [guides/d5-incident-event-response.md](../../guides/d5-incident-event-response.md) · ⬅️ [Усі домени](../README.md)

| # | Тема (суть) | Тип | Пастка |
|---|---|---|---|
| [D5-001](D5-001.md) | «AWS-provided diagnostic workflow» для нод EKS, що не приєднуються | single | — |
| [D5-002](D5-002.md) | UPDATE_ROLLBACK_FAILED | select 2 | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D5-003](D5-003.md) | CloudFormation має функцію Detect root cause у вкладці Events — позначає подію, що найімовірніше спричинила… | single | — |
| [D5-004](D5-004.md) | дубль D1-029: ASG scale-out під час деплою; нові інстанси отримали останню успішну ревізію; автооновлення o… | single | [asg-scale](../../tricky-questions.md#trap-asg-scale) |
| [D5-005](D5-005.md) | S3 | single | [direction](../../tricky-questions.md#trap-direction) |
| [D5-006](D5-006.md) | retirement EBS-backed інстансу | single | [almost](../../tricky-questions.md#trap-almost) |
| [D5-007](D5-007.md) | централізоване порівняння логів CodeDeploy | single | — |
| [D5-008](D5-008.md) | DynamoDB Streams: не більше 2 споживачів на шард одночасно, інакше throttling. Fan-out: одна Lambda читає с… | single | [limits](../../tricky-questions.md#trap-limits) |
| [D5-009](D5-009.md) | CloudTrail-події management-акаунта в інші акаунти | single | [direction](../../tricky-questions.md#trap-direction) |
| [D5-010](D5-010.md) | багато подій, коротка паралельна обробка | select 2 | — |
| [D5-011](D5-011.md) | auto-tagging | single | [polling](../../tricky-questions.md#trap-polling) |
| [D5-012](D5-012.md) | діагностика CodeDeploy | single | — |
| [D5-013](D5-013.md) | AWS Health | single | — |
| [D5-014](D5-014.md) | дії перед термінацією | select 2 | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D5-015](D5-015.md) | не перезапускати одразу, а в maintenance window | single | — |
| [D5-016](D5-016.md) | AWS_RISK_CREDENTIALS_EXPOSED — це подія AWS Health (не CloudTrail). Аудитований workflow | single | [almost](../../tricky-questions.md#trap-almost) |
| [D5-017](D5-017.md) | сповіщення про API-виклик | single | — |
| [D5-018](D5-018.md) | custom resource мусить надіслати відповідь (SUCCESS/FAILED) на pre-signed S3 URL (ResponseURL), інакше стек… | single | — |
| [D5-019](D5-019.md) | Trusted Advisor check «Low Utilization EC2» | single | — |
| [D5-020](D5-020.md) | ECS: healthCheckGracePeriodSeconds (ігнорувати ELB health checks перші N секунд) + deployment circuit break… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D5-021](D5-021.md) | ізолювати інстанс для дебагу → Standby (ASG не перевіряє здоров'я, ELB дерегіструє). | single | [almost](../../tricky-questions.md#trap-almost) |
| [D5-022](D5-022.md) | CodeBuild у VPC не отримує публічних IP → потрібні private subnets + NAT gateway. | single | [limits](../../tricky-questions.md#trap-limits) |
| [D5-023](D5-023.md) | (1) ASG при rebalancing може тимчасово перевищити max на 10% (або на 1 інстанс); (2) з mixed instances poli… | select 2 | — |
| [D5-024](D5-024.md) | те саме, що D5-006: Health retirement → SSM Automation stop/start. | single | [almost](../../tricky-questions.md#trap-almost) |
| [D5-025](D5-025.md) | (OpsWorks, legacy) — подія aws.opsworks з initiated_by: auto-healing → Lambda → Slack. | single | [legacy](../../tricky-questions.md#trap-legacy) |
| [D5-026](D5-026.md) | target tracking (CPU 75%) + scheduled actions на min capacity у бізнес-години. | single | — |
| [D5-027](D5-027.md) | stateful (Kafka) + auto-healing + той самий EBS | single | — |
| [D5-028](D5-028.md) | виявлення PII в S3 → Amazon Macie + EventBridge. | single | — |
| [D5-029](D5-029.md) | (старий підхід) копіювати артефакти в S3 іншого регіону, де інший пайплайн має S3 source. Сьогодні — cross-… | single | [legacy](../../tricky-questions.md#trap-legacy) |
| [D5-030](D5-030.md) | дубль D1-009: нова IAM policy з Deny GitPush на master. | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D5-031](D5-031.md) | умовна логіка, fail-safe, аудит виконань → Step Functions (Choice/Catch/Retry, історія виконань). | single | — |
| [D5-032](D5-032.md) | мінімальний простій при major upgrade RDS MySQL | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D5-033](D5-033.md) | дубль D1-029/D5-004. | single | [asg-scale](../../tricky-questions.md#trap-asg-scale) |
| [D5-034](D5-034.md) | KCL: один worker на шард максимум | select 2 | [limits](../../tricky-questions.md#trap-limits) |
