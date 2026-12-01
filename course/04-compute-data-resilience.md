# 4. Lambda, API Gateway, контейнери, дані, стійкість (лекції 104–168)

⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)

<a id="l104"></a>
## ⬜ 104. [DVA] Lambda - Versions and Aliases · 3min
- **Lambda version** — незмінний знімок коду+конфігурації (`$LATEST` — змінна).
- **Alias** — вказівник на версію (prod, dev); може **розділяти трафік** між двома версіями (weights) — основа canary.

<a id="l105"></a>
## ⬜ 105. [DVA] Lambda - Versions and Aliases Hands On · 6min
Практика: публікація версій, alias з weighted routing.

<a id="l106"></a>
## ⬜ 106. [DVA] Lambda - Environment Variables · 1min
- **Environment variables** — key/value для конфігурації; шифрування KMS (у т.ч. власний ключ і encryption helpers).

<a id="l107"></a>
## ⬜ 107. [DVA] Lambda - Environment Variables Hands On · 3min
Практика змінних середовища.

<a id="l108"></a>
## ⬜ 108. [SAA/DVA/SOA] Lambda - Concurrency · 6min
- **Concurrency** — кількість одночасних виконань; ліміт акаунта за замовчуванням 1000 на регіон.
- **Reserved concurrency** — резерв **і ліміт** для функції; 0 = функція вимкнена.
- **Provisioned concurrency** — прогріті середовища, **без cold start**; на alias/version; масштабується Application Auto Scaling. → [D3-020](../questiones/d3-resilient-cloud-solutions/D3-020.md)
- **Throttling**: sync → 429; async → повтори до 6 год, потім DLQ/destination.
- **Cold start** — ініціалізація середовища; код поза handler виконується раз.

<a id="l109"></a>
## ⬜ 109. [SAA/DVA/SOA] Lambda - Concurrency Hands On · 3min
Практика reserved/provisioned concurrency.

<a id="l110"></a>
## ⬜ 110. [DVA] Lambda - File Systems Mounting · 4min
- **Lambda + EFS** — функція в VPC монтує EFS через **access point**; для спільних великих файлів.
- Сховища Lambda: `/tmp` (до 10 GB, ефемерне), layers, EFS, S3.

<a id="l111"></a>
## ⬜ 111. Lambda - Cross-Account File Systems Mounting · 1min
- **Cross-account EFS** — VPC peering/TGW + EFS file system policy + роль функції. → [D3-005](../questiones/d3-resilient-cloud-solutions/D3-005.md)

<a id="l112"></a>
## ⬜ 112. [SAA/DVA] API Gateway - Overview · 7min
- **Amazon API Gateway** — керовані API: **REST**, **HTTP** (дешевше, простіше), **WebSocket**.
- **Endpoint types**: Edge-optimized, Regional, **Private** (через VPC endpoint + resource policy). → [D6-022](../questiones/d6-security-compliance/D6-022.md)
- Інтеграції: Lambda (proxy), HTTP, AWS service, Mock, VPC Link.
- Безпека: IAM (SigV4), Cognito, Lambda authorizer, resource policies, mTLS. → [D6-025](../questiones/d6-security-compliance/D6-025.md)
- Таймаут інтеграції ~29 с.

<a id="l113"></a>
## ⬜ 113. [SAA/DVA] API Gateway - Hands On · 10min
Практика: REST API + Lambda.

<a id="l114"></a>
## ⬜ 114. [DVA] API Gateway - Stages and Deployment · 4min
- **Stage** (dev/test/prod) — зміни набувають сили лише після **deployment** у stage.
- **Stage variables** — змінні stage (наприклад, Lambda alias).
- **Mapping templates** (VTL) — трансформація запиту/відповіді. → [D2-046](../questiones/d2-configuration-management-iac/D2-046.md)

<a id="l115"></a>
## ⬜ 115. [DVA] API Gateway - Stages and Deployment Hands On · 8min
Практика stages і stage variables з Lambda aliases.

<a id="l116"></a>
## ⬜ 116. [DVA] API Gateway - Open API · 3min
- **OpenAPI (Swagger)** — імпорт/експорт API як специфікації; **request validation**.
- **SDK generation** (`GetSdk`). → [D1-007](../questiones/d1-sdlc-automation/D1-007.md)

<a id="l117"></a>
## ⬜ 117. [DVA] API Gateway - Open API Hands On · 2min
Практика OpenAPI import/export.

<a id="l118"></a>
## ⬜ 118. [DVA] API Gateway - Caching · 4min
- **Caching** — на рівні stage, TTL 300 с за замовчуванням (до 3600), 0.5–237 GB; інвалідація `Cache-Control: max-age=0` (з правами).

<a id="l119"></a>
## ⬜ 119. [DVA] API Gateway - Canary Deployments · 1min
- **Canary deployment** — у stage частина трафіку на canary deployment, окремі логи/метрики; потім **promote**. → [D1-046](../questiones/d1-sdlc-automation/D1-046.md)

<a id="l120"></a>
## ⬜ 120. [DVA] API Gateway - Canary Deployments Hands On · 4min
Практика canary в API Gateway.

<a id="l121"></a>
## ⬜ 121. [DVA] API Gateway - Monitoring, Logging and Tracing · 5min
- **CloudWatch metrics**: `Count`, `Latency`, `IntegrationLatency`, `4XXError`, `5XXError`, `CacheHitCount/MissCount`.
- **Execution logs / access logs**, **X-Ray tracing**.
- Помилки: 429 (throttling), 502 (Bad Gateway, некоректна відповідь Lambda), 503, 504 (таймаут інтеграції).

<a id="l122"></a>
## ⬜ 122. [SAA/DVA] Amazon ECS - Overview · 7min
- **Amazon ECS** — оркестратор контейнерів AWS.
- **Launch types**: **EC2** (ви керуєте інстансами, ECS agent) і **Fargate** (serverless).
- **Task definition**, **task**, **service**, **cluster**.
- **Task role** (права застосунку) vs **task execution role** (pull з ECR, логи, секрети).
- Балансування: ALB з динамічним маппінгом портів.
- Сховище: **EFS** для персистентних даних.

<a id="l123"></a>
## ⬜ 123. [SAA/DVA] Amazon ECS - Auto Scaling · 3min
- **Service Auto Scaling** (Application Auto Scaling): target tracking (CPU, memory, ALB RequestCountPerTarget), step, scheduled.
- **Capacity providers** + ASG — масштабування EC2 під задачі. → [D3-004](../questiones/d3-resilient-cloud-solutions/D3-004.md)

<a id="l124"></a>
## ⬜ 124. [SAA/DVA] Amazon ECS - Solutions Architectures · 3min
- Патерни: EventBridge → ECS task; S3 event → ECS task; scheduled tasks; SQS-воркери. → [D3-007](../questiones/d3-resilient-cloud-solutions/D3-007.md)

<a id="l125"></a>
## ⬜ 125. Amazon ECS - Logging · 3min
- **awslogs log driver** → CloudWatch Logs; **FireLens** (Fluent Bit/Fluentd sidecar) → будь-куди. → [D4-030](../questiones/d4-monitoring-logging/D4-030.md)
- **Container Insights** — метрики CPU/memory/network на рівні кластера/сервісу/задачі.

<a id="l126"></a>
## ⬜ 126. [SAA/DVA] Amazon ECR - Overview · 2min
- **Amazon ECR** — приватний/публічний реєстр образів (зберігання в S3).
- Доступ — IAM (`ecr:GetAuthorizationToken`, `aws ecr get-login-password`).
- **Lifecycle policies**, **image scanning** (basic / enhanced через Inspector), **tag immutability**. → [D2-003](../questiones/d2-configuration-management-iac/D2-003.md), [D6-008](../questiones/d6-security-compliance/D6-008.md)

<a id="l127"></a>
## ⬜ 127. Amazon ECR - Extras · 2min
- **Replication** cross-region/cross-account (registry-level, лише нові push + backfill). → [D1-012](../questiones/d1-sdlc-automation/D1-012.md)
- **Pull through cache** — кешування образів з Docker Hub/ECR Public/Quay.
- **Repository policy** — cross-account доступ. → [D6-005](../questiones/d6-security-compliance/D6-005.md)

<a id="l128"></a>
## ⬜ 128. [SAA/DVA] Amazon EKS - Overview · 4min
- **Amazon EKS** — керований Kubernetes control plane.
- **Node types**: managed node groups, self-managed nodes, **Fargate**.
- **IRSA / EKS Pod Identity**, **Cluster Autoscaler / Karpenter**, add-ons. → [D6-023](../questiones/d6-security-compliance/D6-023.md), [D3-015](../questiones/d3-resilient-cloud-solutions/D3-015.md)

<a id="l129"></a>
## ⬜ 129. Amazon EKS - Logging · 1min
- **Control plane logging** → CloudWatch Logs: api, **audit**, authenticator, controllerManager, scheduler.
- Логи застосунків — Fluent Bit/CloudWatch agent (Container Insights). → [D4-018](../questiones/d4-monitoring-logging/D4-018.md)

<a id="l130"></a>
## ⬜ 130. [SAA/DVA] Amazon Kinesis Data Streams · 4min
- **Kinesis Data Streams** — потік даних у реальному часі; **shard** (1 MB/с або 1000 записів/с на запис, 2 MB/с на читання).
- **Retention** 24 год – 365 днів; дані незмінні; replay.
- Режими: **provisioned** і **on-demand**.
- **Producers** (SDK, KPL, Kinesis Agent), **consumers** (KCL, Lambda, Firehose, Flink); **enhanced fan-out** (2 MB/с на споживача на шард).
- **KCL** — один worker на шард, чекпоінти в DynamoDB; метрика `MillisBehindLatest`. → [D5-034](../questiones/d5-incident-event-response/D5-034.md)

<a id="l131"></a>
## ⬜ 131. [SAA/DVA] Amazon Kinesis Data Streams - Hands On · 10min
Практика Kinesis Data Streams.

<a id="l132"></a>
## ⬜ 132. [SAA/DVA] Amazon Data Firehose · 4min
- **Amazon Data Firehose** — повністю керована доставка в S3, Redshift, OpenSearch, Splunk, HTTP endpoints; near real-time (буфер за розміром/часом).
- **Lambda transformation**, конвертація в Parquet/ORC, стиснення; failed records → S3. → [D4-007](../questiones/d4-monitoring-logging/D4-007.md)
- Firehose — **без** replay і без зберігання.

<a id="l133"></a>
## ⬜ 133. [SAA/DVA] Amazon Data Firehose - Hands On · 8min
Практика Firehose.

<a id="l134"></a>
## ⬜ 134. [SAA/DVA] Amazon Managed Service for Apache Flink · 2min
- **Amazon Managed Service for Apache Flink** — аналітика потоків (SQL/Java/Python) по Kinesis Data Streams / MSK.

<a id="l135"></a>
## ⬜ 135. [SAA] Amazon Managed Service for Apache Flink - Hands On · 2min
Практика Flink.

<a id="l136"></a>
## ⬜ 136. [SAA/DVA/SOA] Route 53 - Overview · 6min
- **Route 53** — DNS, реєстратор, health checks.
- **Record types**: A, AAAA, CNAME (не для zone apex), NS, **Alias** (AWS-ресурси, працює для apex, безкоштовні запити).
- **TTL**, **hosted zones** (public/private).
- **Health checks**: endpoint, **calculated**, на **CloudWatch alarm** (для приватних ресурсів).

<a id="l137"></a>
## ⬜ 137. [SAA/DVA/SOA] Route 53 - Routing Policy - Weighted · 5min
- **Weighted routing** — розподіл за вагами; **вага 0** отримує трафік лише якщо всі інші нездорові. → [D3-035](../questiones/d3-resilient-cloud-solutions/D3-035.md)

<a id="l138"></a>
## ⬜ 138. [SAA/DVA/SOA] Route 53 - Routing Policy - Latency · 5min
- **Latency routing** — до регіону з найменшою латентністю для користувача. → [D3-021](../questiones/d3-resilient-cloud-solutions/D3-021.md)

<a id="l139"></a>
## ⬜ 139. [SAA/DVA/SOA] Route 53 - Routing Policy - Failover · 4min
- **Failover routing** — primary/secondary (active-passive) з обов'язковим health check на primary.
- Інші: geolocation, geoproximity, multivalue, IP-based.

<a id="l140"></a>
## ⬜ 140. [SAA/DVA/SOA] RDS Read Replicas vs. Multi-AZ · 7min
- **Read replicas** — асинхронна реплікація, читання, масштабування; можуть бути cross-region; **promote** для DR. → [D3-008](../questiones/d3-resilient-cloud-solutions/D3-008.md)
- **Multi-AZ** — синхронний standby для HA, автоматичний failover (DNS), не для читання (крім Multi-AZ cluster з 2 readable standby).
- Мережевий трафік реплікації в межах регіону — безкоштовний.

<a id="l141"></a>
## ⬜ 141. Amazon Aurora - Extras · 4min
- **Aurora** — сховище 6 копій у 3 AZ; до 15 replicas; endpoints writer/reader/custom.
- **Aurora Global Database** — secondary регіони з лагом < 1 с; **switchover** і **failover**; **global writer endpoint**; write forwarding. → [D3-006](../questiones/d3-resilient-cloud-solutions/D3-006.md)
- **Backtrack**, **cloning**, **Aurora Serverless v2**, **RDS Proxy**.

<a id="l142"></a>
## ⬜ 142. [SAA/DVA/SOA] ElastiCache - Overview · 5min
- **ElastiCache** — керований Redis/Valkey/Memcached; кеш перед БД, сесії.
- Патерни: **lazy loading**, **write-through**, **TTL**.

<a id="l143"></a>
## ⬜ 143. [SAA/DVA/SOA] ElastiCache - Hands On · 5min
Практика ElastiCache.

<a id="l144"></a>
## ⬜ 144. [SOA] ElastiCache - Redis Cluster Modes · 6min
- **Cluster mode disabled** — один shard, primary + до 5 replicas, Multi-AZ failover.
- **Cluster mode enabled** — дані шардовані (до 500 nodes), масштабування запису.
- **Auto scaling** ElastiCache (shards/replicas).

<a id="l145"></a>
## ⬜ 145. [SAA] DynamoDB - Overview · 5min
- **DynamoDB** — serverless NoSQL; partition key / sort key; **provisioned** (RCU/WCU, auto scaling) vs **on-demand**.

<a id="l146"></a>
## ⬜ 146. [SAA] DynamoDB - Hands On · 5min
Практика DynamoDB.

<a id="l147"></a>
## ⬜ 147. [SAA] DynamoDB - Advanced Features · 9min
- **DynamoDB Streams** — зміни елементів на 24 год; тригер Lambda; **≤ 2 споживачі на шард**. → [D5-008](../questiones/d5-incident-event-response/D5-008.md)
- **Global tables** — multi-active реплікація (потребує streams). → [D3-024](../questiones/d3-resilient-cloud-solutions/D3-024.md)
- **DAX** — кеш у мікросекундах. → [D3-044](../questiones/d3-resilient-cloud-solutions/D3-044.md)
- **TTL**, **PITR** (35 днів), on-demand backup, export to S3, Kinesis Data Streams for DynamoDB.

<a id="l148"></a>
## ⬜ 148. [SAA] AWS DMS - Overview · 5min
- **AWS DMS** — міграція БД (homogeneous/heterogeneous) з мінімальним простоєм; **CDC** (change data capture) для безперервної реплікації; **SCT** для конвертації схеми.

<a id="l149"></a>
## ⬜ 149. [SAA] AWS DMS - Hands On · 5min
Практика DMS: replication instance, endpoints, task.

<a id="l150"></a>
## ⬜ 150. AWS DMS - Monitoring · 2min
- **DMS monitoring**: метрики task (`CDCLatencySource`, `CDCLatencyTarget`), table statistics, CloudWatch Logs, EventBridge-події DMS.

<a id="l151"></a>
## ⬜ 151. [SAA/DVA/SOA] Amazon S3 - Replication · 1min
- **S3 Replication** — **CRR** / **SRR**; потрібне **versioning**; асинхронно; лише нові об'єкти (існуючі — **S3 Batch Replication**). → [D3-002](../questiones/d3-resilient-cloud-solutions/D3-002.md)
- **Delete markers** — опційно; видалення версій не реплікуються.
- **RTC** — 99.99% об'єктів за 15 хв. → [D3-003](../questiones/d3-resilient-cloud-solutions/D3-003.md)

<a id="l152"></a>
## ⬜ 152. [SAA/DVA/SOA] Amazon S3 - Replication Hands On · 6min
Практика реплікації.

<a id="l153"></a>
## ⬜ 153. AWS Storage Gateway - Overview · 3min
- **AWS Storage Gateway** — гібридний доступ до AWS сховищ: **S3 File Gateway** (NFS/SMB → S3), **FSx File Gateway**, **Volume Gateway** (iSCSI), **Tape Gateway**.

<a id="l154"></a>
## ⬜ 154. AWS Storage Gateway - File Gateway Cache Refresh · 2min
- **RefreshCache** API — File Gateway оновлює список об'єктів, якщо S3 змінили поза шлюзом; **automated cache refresh** з TTL; через EventBridge/Lambda.

<a id="l155"></a>
## ⬜ 155. [SAA/DVA/SOA] Auto Scaling Groups - Scaling Policies · 4min
- **Scaling policies ASG**: **target tracking**, **step**, **simple**, **scheduled**, **predictive**.
- Хороші метрики: CPU, RequestCountPerTarget, network, кастомні (backlog per instance). → [D3-031](../questiones/d3-resilient-cloud-solutions/D3-031.md)
- **Cooldown** (default 300 с) і **instance warmup**.

<a id="l156"></a>
## ⬜ 156. [SAA/DVA/SOA] Auto Scaling Groups - Scaling Policies Hands On · 9min
Практика scaling policies.

<a id="l157"></a>
## ⬜ 157. Auto Scaling Groups - Lifecycle Hooks · 3min
- **Lifecycle hooks** — `Pending:Wait` (налаштування перед InService), `Terminating:Wait` (збір логів, бекап) → `CompleteLifecycleAction`; інтеграція з EventBridge, SNS, SQS. → [D5-014](../questiones/d5-incident-event-response/D5-014.md)

<a id="l158"></a>
## ⬜ 158. Auto Scaling Groups - Event Notifications · 2min
- **ASG notifications** (SNS): launch, terminate, fail to launch, fail to terminate; або події EventBridge.

<a id="l159"></a>
## ⬜ 159. Auto Scaling Groups - Termination Policies · 3min
- **Termination policies**: Default (баланс AZ → найстаріший launch template → найближче до наступної години оплати), OldestInstance, NewestInstance, OldestLaunchConfiguration/Template, ClosestToNextInstanceHour, AllocationStrategy, custom Lambda.
- **Instance scale-in protection**. → [D5-023](../questiones/d5-incident-event-response/D5-023.md)

<a id="l160"></a>
## ⬜ 160. Auto Scaling Groups - Warm Pools · 10min
- **Warm pool** — заздалегідь ініціалізовані інстанси (**Stopped**, **Running**, **Hibernated**) для швидкого scale-out; **reuse on scale-in**; lifecycle hooks у warm pool. → [D3-019](../questiones/d3-resilient-cloud-solutions/D3-019.md)

<a id="l161"></a>
## ⬜ 161. Application Auto Scaling - Overview · 2min
- **Application Auto Scaling** — масштабування не-EC2: ECS services, DynamoDB, Aurora replicas, Lambda provisioned concurrency, Spot Fleet, EMR, SageMaker…

<a id="l162"></a>
## ⬜ 162. [SOA] Elastic Load Balancer - ALB Rules Deep Dive · 3min
- **ALB listener rules**: умови host header, path, HTTP header, method, query string, source IP; дії forward (з **weighted target groups**), redirect, fixed-response, authenticate (Cognito/OIDC). → [D1-025](../questiones/d1-sdlc-automation/D1-025.md)

<a id="l163"></a>
## ⬜ 163. Elastic Load Balancer - Extras · 3min
- **Cross-zone load balancing** — ALB увімкнено завжди (можна вимкнути на рівні TG), NLB/GWLB вимкнено за замовчуванням.
- **Deregistration delay (connection draining)** — 300 с за замовчуванням.
- **Slow start**, **sticky sessions**, **health checks**, **access logs**. → [D4-003](../questiones/d4-monitoring-logging/D4-003.md)

<a id="l164"></a>
## ⬜ 164. [SAA/SOA] NAT Gateway · 4min
- **NAT Gateway** — вихід в інтернет з private subnet; керований, в одній AZ (HA — по одному в кожній AZ); не для вхідних з'єднань. → [D5-022](../questiones/d5-incident-event-response/D5-022.md)

<a id="l165"></a>
## ⬜ 165. Multi-AZ Architectures · 2min
- **Multi-AZ сервіси**: ELB, ASG, RDS Multi-AZ, Aurora, EFS, ElastiCache, DynamoDB/S3 (вбудовано).
- Single-AZ (EBS, EC2 instance store) → треба архітектура (snapshots, ASG). 

<a id="l166"></a>
## ⬜ 166. Blue-Green Architectures · 3min
- **Blue/Green архітектури**: ALB + 2 target groups (weighted), Route 53 weighted, API Gateway stage/canary, Lambda alias. → [D1-001](../questiones/d1-sdlc-automation/D1-001.md), [D3-040](../questiones/d3-resilient-cloud-solutions/D3-040.md)

<a id="l167"></a>
## ⬜ 167. Multi-Region Architectures · 3min
- **Multi-region**: Route 53 latency/failover + health checks, DynamoDB global tables, Aurora Global, S3 CRR, CloudFront origin groups, Global Accelerator. → [D3-036](../questiones/d3-resilient-cloud-solutions/D3-036.md)

<a id="l168"></a>
## ⬜ 168. [SAA] Disaster Recovery in AWS · 11min
- **RPO** — максимально допустима втрата даних; **RTO** — максимально допустимий простій.
- Стратегії: **Backup & Restore** → **Pilot Light** → **Warm Standby** → **Multi-site / active-active**. → [D3-008](../questiones/d3-resilient-cloud-solutions/D3-008.md)
- Сервіси: AWS Backup, Elastic Disaster Recovery, snapshots, реплікація.


---
⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)
