# 📖 Домен 3 — Resilient Cloud Solutions (15%)

Що перевіряють: високу доступність (Multi-AZ), масштабування (ASG, ECS, EKS, Lambda), disaster recovery (RPO/RTO, мультирегіон), вибір сховища та бази для кожного сценарію.

⬅️ [Усі гайди](README.md) · 📂 [Питання домену](../questiones/d3-resilient-cloud-solutions/README.md) · 📚 [Глосарій](../glossary.md)

---

## 1. RPO, RTO і стратегії DR

- **RPO** (Recovery Point Objective) — скільки **даних** можна втратити (час від останньої копії).
- **RTO** (Recovery Time Objective) — скільки **часу** можна бути недоступним.

| Стратегія | RPO / RTO | Що працює в DR-регіоні | Вартість |
|---|---|---|---|
| Backup & Restore | години / години | нічого, лише бекапи | $ |
| **Pilot Light** | хвилини / десятки хв.–години | дані реплікуються (read replica, S3 CRR), compute вимкнено (ASG desired=0) | $$ |
| **Warm Standby** | секунди-хвилини / хвилини | зменшена працююча копія | $$$ |
| Multi-site active/active | ≈0 / ≈0 | повна копія, обслуговує трафік | $$$$ |

- RTO 3 год, RPO 15 хв, «cost-effective» → **pilot light** з cross-region read replica — [D3-008](../questiones/d3-resilient-cloud-solutions/D3-008.md), [D3-029](../questiones/d3-resilient-cloud-solutions/D3-029.md).
- RPO < 1 хв для EC2/EBS, мінімум ідлової ємності → **AWS Elastic Disaster Recovery (DRS)** — [D3-028](../questiones/d3-resilient-cloud-solutions/D3-028.md).
- Шукайте у варіанті **найдешевшу стратегію, яка ще виконує** RPO/RTO.

## 2. Бази даних і реплікація

| Сервіс | Мультирегіон | Ключові факти |
|---|---|---|
| RDS | cross-region read replica → promote | major upgrade з мін. простоєм: репліка → upgrade → promote (або RDS Blue/Green) — [D5-032](../questiones/d5-incident-event-response/D5-032.md) |
| **Aurora Global Database** | secondary кластери, лаг < 1 с | **switchover** (без втрат) vs **failover** (allow data loss); **global writer endpoint** — [D3-006](../questiones/d3-resilient-cloud-solutions/D3-006.md); `rds.global_db_rpo` — [D3-025](../questiones/d3-resilient-cloud-solutions/D3-025.md) |
| **DynamoDB Global Tables** | multi-active | кожен регіон пише в свою репліку — [D3-024](../questiones/d3-resilient-cloud-solutions/D3-024.md), [D3-036](../questiones/d3-resilient-cloud-solutions/D3-036.md) |
| DAX | — | кеш DynamoDB — [D3-044](../questiones/d3-resilient-cloud-solutions/D3-044.md) |
| RDS Proxy | — | пул з'єднань для Lambda — [D3-027](../questiones/d3-resilient-cloud-solutions/D3-027.md) |

## 3. Сховища

| Потреба | Відповідь |
|---|---|
| NFS лише Linux, Multi-AZ | **EFS** (+ EFS Replication між регіонами) |
| SMB **і** NFS одночасно, SSD | **FSx for NetApp ONTAP** — [D3-001](../questiones/d3-resilient-cloud-solutions/D3-001.md), [D3-023](../questiones/d3-resilient-cloud-solutions/D3-023.md) |
| Реплікація ONTAP між регіонами / з on-prem | **SnapMirror** — [D3-018](../questiones/d3-resilient-cloud-solutions/D3-018.md), [D3-033](../questiones/d3-resilient-cloud-solutions/D3-033.md) |
| Лише Windows SMB | FSx for Windows File Server |
| HPC | FSx for Lustre |
| S3 у двох регіонах з одним endpoint | **Multi-Region Access Point** + двостороння реплікація + **RTC** (99.99% за 15 хв) — [D3-003](../questiones/d3-resilient-cloud-solutions/D3-003.md) |
| Повторити FAILED реплікацію / існуючі об'єкти | **S3 Batch Replication** — [D3-002](../questiones/d3-resilient-cloud-solutions/D3-002.md) |
| Шифрування при 10 000 PUT/с | SSE-S3 (SSE-KMS упирається в квоти KMS) — [D3-042](../questiones/d3-resilient-cloud-solutions/D3-042.md) |

## 4. Auto Scaling Group

- **Health checks**: за замовчуванням лише **EC2** (стан ВМ). Щоб замінювати «живі, але зламані» інстанси — увімкнути **ELB health checks** + **grace period** — [D3-009](../questiones/d3-resilient-cloud-solutions/D3-009.md), [D3-026](../questiones/d3-resilient-cloud-solutions/D3-026.md).
- Health check застосунку має перевіряти **залежності** (БД) і повертати відповідний **HTTP-код** — [D3-041](../questiones/d3-resilient-cloud-solutions/D3-041.md).
- **Типи політик**: target tracking, step, simple, **scheduled** (передбачувані піки — [D5-026](../questiones/d5-incident-event-response/D5-026.md)), predictive.
- **SQS-воркери**: target tracking на **backlog per instance** = `ApproximateNumberOfMessagesVisible / InService` — [D3-031](../questiones/d3-resilient-cloud-solutions/D3-031.md), [D3-007](../questiones/d3-resilient-cloud-solutions/D3-007.md).
  - Формула: прийнятна затримка / час обробки одного повідомлення. 600 с / 2 с = **300**.
- **Warm pools** — швидкий scale-out для довгої ініціалізації — [D3-019](../questiones/d3-resilient-cloud-solutions/D3-019.md).
- **Golden AMI** + динамічна частина в User Data — [D3-043](../questiones/d3-resilient-cloud-solutions/D3-043.md).
- **Standby** — ізолювати інстанс для дебагу — [D5-021](../questiones/d5-incident-event-response/D5-021.md).
- **Rebalancing** може тимчасово перевищити max (на 10% або 1 інстанс) — [D5-023](../questiones/d5-incident-event-response/D5-023.md).
- Stateful-сервіси (Kafka/Cassandra) з прив'язкою EBS → ASG min=max=1 на ноду + user data «забирає» свій том — [D5-027](../questiones/d5-incident-event-response/D5-027.md).
- **EC2 auto recovery**: alarm `StatusCheckFailed_System` + recover (зберігає ID, IP, EBS) — [D3-032](../questiones/d3-resilient-cloud-solutions/D3-032.md).

## 5. Контейнери

**ECS**
- **Capacity provider** з managed scaling + managed termination protection (**вимагає** scale-in protection ASG) — [D3-004](../questiones/d3-resilient-cloud-solutions/D3-004.md).
- Кастомні метрики для autoscaling — агреговані по сервісу, статистика Average — [D3-013](../questiones/d3-resilient-cloud-solutions/D3-013.md).
- `healthCheckGracePeriodSeconds` + **deployment circuit breaker** з rollback — [D5-020](../questiones/d5-incident-event-response/D5-020.md).

**EKS**
- **HPA** — кількість подів (потребує CPU requests + Metrics Server).
- **VPA** — розмір requests (режим рекомендацій для аналізу) — [D2-039](../questiones/d2-configuration-management-iac/D2-039.md).
- **Cluster Autoscaler** — ноди через ASG node groups — [D3-010](../questiones/d3-resilient-cloud-solutions/D3-010.md).
- **Karpenter** — швидкий провізінг нод + консолідація — [D3-015](../questiones/d3-resilient-cloud-solutions/D3-015.md).

## 6. Lambda

- **Provisioned concurrency** — прибирає cold start (на alias/version, можна за розкладом через Application Auto Scaling) — [D3-020](../questiones/d3-resilient-cloud-solutions/D3-020.md), [D3-027](../questiones/d3-resilient-cloud-solutions/D3-027.md).
- **Reserved concurrency** — лише резерв/ліміт. Найчастіша пастка!
- Ініціалізуйте з'єднання **поза handler**.
- Ліміт 15 хв → довге — Step Functions / ECS / CodeBuild.

## 7. Маршрутизація трафіку

| Потреба | Сервіс |
|---|---|
| Найнижча латентність між регіонами, HTTP | Route 53 **latency** + health checks — [D3-021](../questiones/d3-resilient-cloud-solutions/D3-021.md), [D3-024](../questiones/d3-resilient-cloud-solutions/D3-024.md) |
| Active-passive DNS | Route 53 failover, або weighted **100/0** — [D3-035](../questiones/d3-resilient-cloud-solutions/D3-035.md) |
| TCP/UDP/WebSocket, глобально, без кешу, швидкий failover | **Global Accelerator** — [D3-030](../questiones/d3-resilient-cloud-solutions/D3-030.md) |
| Кешований контент + failover origin | CloudFront **origin group** (+ Origin Shield) — [D3-017](../questiones/d3-resilient-cloud-solutions/D3-017.md) |
| Відвести трафік від проблемної AZ | **ARC zonal shift** (з expiration) — [D3-012](../questiones/d3-resilient-cloud-solutions/D3-012.md), [D3-016](../questiones/d3-resilient-cloud-solutions/D3-016.md) |
| Cookie stickiness + WebSocket | **ALB** (NLB — лише source IP) |
| Канарка/бета на частину трафіку | ALB weighted target groups — [D1-025](../questiones/d1-sdlc-automation/D1-025.md) |

## 8. Тестування стійкості

- **AWS FIS**: дії (`aws:rds:failover-db-cluster`, network latency, stop instances), **stop conditions** = CloudWatch alarms — [D3-034](../questiones/d3-resilient-cloud-solutions/D3-034.md).
- **Resilience Hub**: оцінка RTO/RPO політики, статус `PolicyBreached` — [D3-014](../questiones/d3-resilient-cloud-solutions/D3-014.md).
- **AWS Backup Vault Lock** compliance mode (`ChangeableForDays`) — WORM, ніхто не видалить — [D3-011](../questiones/d3-resilient-cloud-solutions/D3-011.md).

## 9. Ключові фрази

| Якщо в умові… | …то |
|---|---|
| «no data loss, planned» (Aurora) | switchover + global writer endpoint |
| «instance unhealthy at ALB but not replaced» | ELB health check type на ASG |
| «cold start» | provisioned concurrency |
| «SMB and NFS» | FSx for ONTAP |
| «WebSocket, global, low latency, non-cacheable» | Global Accelerator |
| «clients cache DNS» | перемикати на ALB, не в DNS |
| «underlying host failure, keep instance ID» | StatusCheckFailed_System + recover |
| «retirement scheduled» | Health event → stop/start runbook |
| «RPO seconds, minimal idle cost, drills» | Elastic Disaster Recovery |

➡️ Далі: [Домен 4 — Monitoring](d4-monitoring-logging.md)
