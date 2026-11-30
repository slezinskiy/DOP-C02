# 🪤 Трюкові питання: як AWS намагається вас заплутати

Питання DOP-C02 рідко перевіряють, чи **знаєте** ви сервіс. Зазвичай усі чотири варіанти побудовані зі справжніх сервісів, і 2–3 з них навіть **працювали б**. Перевіряють, чи вмієте ви **відсіяти** варіант, у якому є одна неправильна деталь.

⬅️ [Головна](README.md) · 📂 [Питання](questiones/README.md) · 📚 [Глосарій](glossary.md) · 💡 [Поради](exam-tips.md)

## Алгоритм розбору будь-якого питання

1. **Прочитайте останнє речення першим** — там справжнє питання і критерій: *LEAST operational overhead*, *MOST cost-effective*, *minimum downtime*, *fewest changes*, *most secure*.
2. **Випишіть жорсткі вимоги** з тексту (цифри, «without», «must not», «existing», «regardless of»). Кожна — це фільтр.
3. **Відкиньте варіанти, що порушують хоча б одну вимогу.** Навіть якщо решта ідеальна.
4. **Між тими, що лишились, обирайте за критерієм** з кроку 1 (керований > кастомний; event > polling; нативна інтеграція > Lambda-клей).
5. **Для «Select two/three»** — кожен варіант оцінюється окремо; правильні часто є **частинами одного рішення** (наприклад, «створити роль» + «додати trust»).

## Найпідступніші питання з дампів (почніть з них)

| Питання | У чому підступ |
|---|---|
| [D2-009](questiones/d2-configuration-management-iac/D2-009.md) | `Retain` здається захистом від заміни, але насправді лише лишає стару БД; справжній захист — stack policy |
| [D2-002](questiones/d2-configuration-management-iac/D2-002.md) | service-managed StackSet «на всю організацію» не охоплює management-акаунт |
| [D6-009](questiones/d6-security-compliance/D6-009.md) | SCP, прикріплений до root, не діє на management-акаунт |
| [D6-027](questiones/d6-security-compliance/D6-027.md) | Allow-SCP поруч з FullAWSAccess нічого не обмежує |
| [D6-012](questiones/d6-security-compliance/D6-012.md) | `aws:RequestTag` vs `ec2:ResourceTag` |
| [D6-002](questiones/d6-security-compliance/D6-002.md) | умова лише на `aud` пускає будь-який репозиторій організації |
| [D3-012](questiones/d3-resilient-cloud-solutions/D3-012.md) | zonal **shift** vs zonal **autoshift** |
| [D3-004](questiones/d3-resilient-cloud-solutions/D3-004.md) | managed termination protection потребує scale-in protection на ASG |
| [D3-020](questiones/d3-resilient-cloud-solutions/D3-020.md) | reserved vs provisioned concurrency |
| [D1-021](questiones/d1-sdlc-automation/D1-021.md) | QUEUED vs SUPERSEDED vs PARALLEL, V1 vs V2 |
| [D1-028](questiones/d1-sdlc-automation/D1-028.md) | report group retention не налаштовується (30 днів) |
| [D1-029](questiones/d1-sdlc-automation/D1-029.md) | змішані версії при «успішному» деплої = scale-out |
| [D4-012](questiones/d4-monitoring-logging/D4-012.md) | «native» метрики пам'яті EC2 не існує |
| [D4-020](questiones/d4-monitoring-logging/D4-020.md) | CloudTrail не бачить запити з невалідними креденшелами |
| [D5-006](questiones/d5-incident-event-response/D5-006.md) | reboot не переносить інстанс з хоста, лише stop/start |
| [D5-016](questiones/d5-incident-event-response/D5-016.md) | `AWS_RISK_CREDENTIALS_EXPOSED` — подія Health, не CloudTrail |
| [D6-044](questiones/d6-security-compliance/D6-044.md) | single-user rotation має вікно недоступності |
| [D3-035](questiones/d3-resilient-cloud-solutions/D3-035.md) | weighted 100/0 (а не 99/1) для active-passive |

## Каталог пасток

| Пастка | Питань |
|---|---|
| [Правильні кроки — неправильний порядок](#trap-order) | 4 |
| [Майже однакові відповіді (різниця в одному слові)](#trap-almost) | 52 |
| [«LEAST operational overhead» — керований сервіс замість власного коду](#trap-overhead) | 9 |
| [Polling / розклад замість подій](#trap-polling) | 7 |
| [Вигадані функції та неіснуючі параметри](#trap-nonexistent) | 25 |
| [Правильний інструмент — не той об'єкт / рівень](#trap-scope) | 18 |
| [Напрямок довіри / акаунт / регіон](#trap-direction) | 10 |
| [Жорсткі ліміти сервісів](#trap-limits) | 22 |
| [Неправильний lifecycle hook](#trap-hook) | 2 |
| [Scale-out під час деплою CodeDeploy](#trap-asg-scale) | 3 |
| [Нове правило не діє на вже існуючі дані](#trap-existing-data) | 2 |
| [Логіка оцінки IAM / SCP / умов](#trap-iam-logic) | 11 |
| [Застарілі сервіси й формулювання](#trap-legacy) | 6 |

<a id="trap-order"></a>
## Правильні кроки — неправильний порядок

**Як виглядає:** Варіанти містять однакові компоненти, але різниться **послідовність**: перемкнути трафік до готовності green, тестувати до збірки/деплою, approval після продакшн-деплою.

**Як не попастися:** Прочитайте кожен варіант як інструкцію і запитайте: «що станеться з користувачем у момент між кроком 1 і кроком 2?»

**Питання з цією пасткою:**

- [D1-001](questiones/d1-sdlc-automation/D1-001.md) — класичний blue/green на одному ALB з двома target group. Спершу треба повністю підготувати green (instance …
- [D1-004](questiones/d1-sdlc-automation/D1-004.md) — замінити «CodeBuild + Run Command» на правильний CI/CD: CodePipeline (source
- [D1-031](questiones/d1-sdlc-automation/D1-031.md) — те саме, що D1-004: CodePipeline (build
- [D2-009](questiones/d2-configuration-management-iac/D2-009.md) — захист БД від заміни: (1) Stack policy з Deny на Update:Replace і Update:Delete для logical ID БД — блокує …

<a id="trap-almost"></a>
## Майже однакові відповіді (різниця в одному слові)

**Як виглядає:** Два-три варіанти відрізняються одним параметром: Canary vs Linear, Max vs Average, `Pipeline` vs `Stage` Execution State Change, 100/0 vs 99/1, hard vs soft limit, switchover vs failover, provisioned vs reserved concurrency.

**Як не попастися:** Підкресліть цифри та ключові слова умови ("10 minutes then all", "peak", "no data loss") і шукайте варіант, де **кожне** слово відповідає умові.

**Питання з цією пасткою:**

- [D1-002](questiones/d1-sdlc-automation/D1-002.md) — ECS blue/green через CloudFormation робиться за допомогою AWS::CodeDeployBlueGreen transform + hook. Тип зс…
- [D1-017](questiones/d1-sdlc-automation/D1-017.md) — dev
- [D1-018](questiones/d1-sdlc-automation/D1-018.md) — нова копія флоту + без простою + перемикання після готовності + 2 години на тестування до знищення старого
- [D1-021](questiones/d1-sdlc-automation/D1-021.md) — CodePipeline V2 підтримує execution modes: SUPERSEDED (новий запуск витісняє старий, дефолт), QUEUED (по че…
- [D1-022](questiones/d1-sdlc-automation/D1-022.md) — CodePipeline має нативну EKS deploy action (Helm/kubectl), яка доступна лише у V2 пайплайнах і може працюва…
- [D1-036](questiones/d1-sdlc-automation/D1-036.md) — 10% трафіку
- [D1-047](questiones/d1-sdlc-automation/D1-047.md) — master → dev+staging одним пайплайном, production-гілка → prod другим пайплайном. Один репозиторій.
- [D1-049](questiones/d1-sdlc-automation/D1-049.md) — провали пайплайна
- [D1-052](questiones/d1-sdlc-automation/D1-052.md) — один репозиторій, пайплайн на master, feature-гілки + PR, IAM-policy забороняє прямий push у master.
- [D1-054](questiones/d1-sdlc-automation/D1-054.md) — дубль D1-017 (master замість main) — 4 deployment groups + manual approval.
- [D2-022](questiones/d2-configuration-management-iac/D2-022.md) — Step Functions Distributed Map: ToleratedFailurePercentage (2%) + ResultWriter у S3 (результати мільйонів д…
- [D2-027](questiones/d2-configuration-management-iac/D2-027.md) — AWS License Manager — self-managed license, vCPU, hard limit 800, асоціація з AMI на всю організацію
- [D2-028](questiones/d2-configuration-management-iac/D2-028.md) — «перейменувати» стек: DeletionPolicy: Retain на всі ресурси → видалити стек → новий стек + resource import.
- [D2-029](questiones/d2-configuration-management-iac/D2-029.md) — розклад + послідовність + email на помилку + мінімум коду
- [D2-035](questiones/d2-configuration-management-iac/D2-035.md) — міграція БД у Beanstalk лише один раз → .ebextensions container_commands з leader_only: true.
- [D2-040](questiones/d2-configuration-management-iac/D2-040.md) — Beanstalk deployment policies: All at once (простій), Rolling (без нових ресурсів, менша ємність), Rolling …
- [D2-041](questiones/d2-configuration-management-iac/D2-041.md) — тег latest — mutable; інстанси використовують закешований образ. Рішення — посилатись на digest (@sha256:..…
- [D2-044](questiones/d2-configuration-management-iac/D2-044.md) — CloudFormation параметр типу AWS::SSM::Parameter::Value<AWS::EC2::Image::Id> читає AMI ID з Parameter Store…
- [D2-046](questiones/d2-configuration-management-iac/D2-046.md) — одна Lambda для старих і нових клієнтів
- [D2-048](questiones/d2-configuration-management-iac/D2-048.md) — «малий трафік 10 хв, потім усе» = LambdaCanary10Percent10Minutes; авто-rollback = CloudWatch alarm на метри…
- [D3-003](questiones/d3-resilient-cloud-solutions/D3-003.md) — active-passive S3 з однією точкою доступу
- [D3-004](questiones/d3-resilient-cloud-solutions/D3-004.md) — ECS on EC2: capacity provider з managed scaling (ємність слідує за потребою задач, метрика CapacityProvider…
- [D3-006](questiones/d3-resilient-cloud-solutions/D3-006.md) — Aurora Global Database: switchover (раніше managed planned failover) — без втрати даних, для планових перен…
- [D3-009](questiones/d3-resilient-cloud-solutions/D3-009.md) — ASG за замовчуванням використовує EC2 health checks (стан інстансу, а не застосунку). Треба (1) увімкнути E…
- [D3-011](questiones/d3-resilient-cloud-solutions/D3-011.md) — AWS Backup Vault Lock: без ChangeableForDays — governance mode (можна видалити з правами); з ChangeableForD…
- [D3-012](questiones/d3-resilient-cloud-solutions/D3-012.md) — ARC zonal shift — тимчасово (з expiration) відводить трафік від AZ на ALB/NLB, сам повертається після закін…
- [D3-020](questiones/d3-resilient-cloud-solutions/D3-020.md) — cold starts
- [D3-027](questiones/d3-resilient-cloud-solutions/D3-027.md) — латентність першого сплеску (init)
- [D3-029](questiones/d3-resilient-cloud-solutions/D3-029.md) — pilot light з RTO/RPO 25 хв: CloudFront origin failover на ALB DR-регіону, ASG з desired=0, OpenSearch DR-д…
- [D3-031](questiones/d3-resilient-cloud-solutions/D3-031.md) — backlog per instance: допустима черга на інстанс = 10 хв × 60 / 2 с = 300 повідомлень. Target tracking на A…
- [D3-032](questiones/d3-resilient-cloud-solutions/D3-032.md) — апаратна проблема хоста → alarm на StatusCheckFailed_System + дія EC2 recover (зберігає instance ID, IP, EBS).
- [D3-035](questiones/d3-resilient-cloud-solutions/D3-035.md) — Route 53 weighted 100 / 0 + health check: запис з вагою 0 отримує трафік лише коли всі ненульові записи нез…
- [D3-036](questiones/d3-resilient-cloud-solutions/D3-036.md) — розширення в us-west-2: S3 MRAP + двостороння реплікація; ECR replication + NLB + ECS у новому регіоні + Ro…
- [D4-001](questiones/d4-monitoring-logging/D4-001.md) — «пікове» значення за період
- [D4-008](questiones/d4-monitoring-logging/D4-008.md) — AWS Config rule s3-bucket-logging-enabled + auto remediation з AWS managed runbook AWS-ConfigureS3BucketLog…
- [D4-015](questiones/d4-monitoring-logging/D4-015.md) — composite alarm з ALARM(A) AND ALARM(B) + actions suppressor = DeploymentInProgress.
- [D4-024](questiones/d4-monitoring-logging/D4-024.md) — CloudWatch cross-account observability (monitoring account + source accounts через Organizations — автомати…
- [D4-030](questiones/d4-monitoring-logging/D4-030.md) — логи контейнерів ECS
- [D4-035](questiones/d4-monitoring-logging/D4-035.md) — дубль D4-030 — awslogs + IAM instance role.
- [D4-038](questiones/d4-monitoring-logging/D4-038.md) — metric filter → метрика → alarm → SNS email. Metric filter не має «target».
- [D5-006](questiones/d5-incident-event-response/D5-006.md) — retirement EBS-backed інстансу
- [D5-016](questiones/d5-incident-event-response/D5-016.md) — AWS_RISK_CREDENTIALS_EXPOSED — це подія AWS Health (не CloudTrail). Аудитований workflow
- [D5-020](questiones/d5-incident-event-response/D5-020.md) — ECS: healthCheckGracePeriodSeconds (ігнорувати ELB health checks перші N секунд) + deployment circuit break…
- [D5-021](questiones/d5-incident-event-response/D5-021.md) — ізолювати інстанс для дебагу → Standby (ASG не перевіряє здоров'я, ELB дерегіструє).
- [D5-024](questiones/d5-incident-event-response/D5-024.md) — те саме, що D5-006: Health retirement → SSM Automation stop/start.
- [D6-002](questiones/d6-security-compliance/D6-002.md) — GitHub Actions без ключів
- [D6-005](questiones/d6-security-compliance/D6-005.md) — cross-account pull з ECR приватно: у production VPC — ECR interface endpoints (api + dkr) + S3 gateway endp…
- [D6-011](questiones/d6-security-compliance/D6-011.md) — делегування IAM Identity Center: organization instance у management-акаунті
- [D6-015](questiones/d6-security-compliance/D6-015.md) — Config conformance pack з s3-bucket-ssl-requests-only по організації + автоматична remediation (SSM), що до…
- [D6-036](questiones/d6-security-compliance/D6-036.md) — те саме, що D6-011: organization instance
- [D6-044](questiones/d6-security-compliance/D6-044.md) — Secrets Manager rotation: single user — короткий проміжок, коли старий пароль вже не діє; alternating users…
- [D6-049](questiones/d6-security-compliance/D6-049.md) — Config managed rule encrypted-volumes + EventBridge (Config Rules Compliance Change) для сповіщень.

<a id="trap-overhead"></a>
## «LEAST operational overhead» — керований сервіс замість власного коду

**Як виглядає:** Робочими є кілька варіантів, але правильний — той, де менше коду/серверів: нативна інтеграція, managed rule, вбудована функція сервісу.

**Як не попастися:** Порядок переваги: вбудована функція сервісу → managed rule/runbook → EventBridge + Lambda → Step Functions → EC2/скрипти/cron.

**Питання з цією пасткою:**

- [D1-008](questiones/d1-sdlc-automation/D1-008.md) — unit tests + code coverage + «fail if < 75%»
- [D1-013](questiones/d1-sdlc-automation/D1-013.md) — тестування мобільних застосунків на реальних пристроях → AWS Device Farm test action у CodePipeline.
- [D1-020](questiones/d1-sdlc-automation/D1-020.md) — артефакти CodeBuild → S3 як artifacts output + секція artifacts у buildspec.
- [D1-024](questiones/d1-sdlc-automation/D1-024.md) — єдиний підхід до Lambda і ECS
- [D2-003](questiones/d2-configuration-management-iac/D2-003.md) — чистка ECR
- [D2-032](questiones/d2-configuration-management-iac/D2-032.md) — CDK construct → CDK app з CfnStackSet (service-managed, OU targets, regional concurrency/failure tolerance).
- [D2-037](questiones/d2-configuration-management-iac/D2-037.md) — гібридний флот (on-prem через hybrid activation + EC2)
- [D4-042](questiones/d4-monitoring-logging/D4-042.md) — централізація логів: CloudWatch Logs destination у центральному акаунті + subscription filters у source-ака…
- [D6-034](questiones/d6-security-compliance/D6-034.md) — Config alb-waf-enabled + auto-remediation SSM Automation (асоціювати web ACL).

<a id="trap-polling"></a>
## Polling / розклад замість подій

**Як виглядає:** «Кожні 5 хвилин Lambda перевіряє…» майже завжди неправильно, коли є подія (EventBridge, S3 notification, Config change trigger, CloudTrail API call event).

**Як не попастися:** Якщо в умові "near real-time", "as soon as", "automatically when" — шукайте event-driven рішення.

**Питання з цією пасткою:**

- [D1-007](questiones/d1-sdlc-automation/D1-007.md) — після деплою API треба автоматично експортувати SDK з API Gateway (GetSdk) і покласти в S3 + інвалідувати C…
- [D1-011](questiones/d1-sdlc-automation/D1-011.md) — на кожен push
- [D1-048](questiones/d1-sdlc-automation/D1-048.md) — валідація PR: EventBridge на pullRequestCreated/SourceBranchUpdated
- [D2-007](questiones/d2-configuration-management-iac/D2-007.md) — AWS Config managed rule cloudformation-stack-drift-detection-check
- [D4-040](questiones/d4-monitoring-logging/D4-040.md) — Config rule cloudtrail-enabled + EventBridge на NON_COMPLIANT
- [D5-011](questiones/d5-incident-event-response/D5-011.md) — auto-tagging
- [D6-020](questiones/d6-security-compliance/D6-020.md) — Config restricted-ssh з тригером configuration change (не periodic) у кожному workload-акаунті + auto-remed…

<a id="trap-nonexistent"></a>
## Вигадані функції та неіснуючі параметри

**Як виглядає:** Дистрактори вигадують: `DeletionPolicy: Empty`, `Delete: Force`, Lambda cache, CodeCommit repository policy, `Fn::GetStackOutput`, `BRANCH_NAME` у CodeBuild, `Terminating:Pending`, Extended Retention метрик, «native MemoryBytesUsed».

**Як не попастися:** Якщо назва звучить «надто зручно» і ви її ніколи не бачили в консолі/доках — швидше за все її немає.

**Питання з цією пасткою:**

- [D1-009](questiones/d1-sdlc-automation/D1-009.md) — заборона push у main для групи з AWS managed policy AWSCodeCommitPowerUser
- [D1-014](questiones/d1-sdlc-automation/D1-014.md) — публікація версіонованих пакетів + кешування сторонніх залежностей
- [D1-023](questiones/d1-sdlc-automation/D1-023.md) — EC2 має автентифікуватись у CodeArtifact
- [D1-027](questiones/d1-sdlc-automation/D1-027.md) — один buildspec для всіх гілок; ім'я артефакту з змінної CODEBUILD_SOURCE_VERSION (або CODEBUILD_WEBHOOK_HEA…
- [D1-034](questiones/d1-sdlc-automation/D1-034.md) — окремі пайплайни на кожну гілку (validation і live), live має manual approval, Lambda+API Gateway деплоятьс…
- [D1-039](questiones/d1-sdlc-automation/D1-039.md) — manual approval перед продом + права codepipeline:PutApprovalResult лише офіцерам безпеки; доказ «хто і кол…
- [D1-055](questiones/d1-sdlc-automation/D1-055.md) — дії в одній стадії CodePipeline з однаковим runOrder виконуються паралельно.
- [D2-001](questiones/d2-configuration-management-iac/D2-001.md) — щоб зареєструвати новий акаунт у Control Tower програмно: (1) у новому акаунті створити роль AWSControlTowe…
- [D2-014](questiones/d2-configuration-management-iac/D2-014.md) — версіонований S3-бакет не видаляється, поки є версії і delete markers. Custom resource має видаляти всі obj…
- [D2-015](questiones/d2-configuration-management-iac/D2-015.md) — незалежні стеки, які ділять значення, з захистом від видалення
- [D2-024](questiones/d2-configuration-management-iac/D2-024.md) — EC2 у ECS-кластері реєструється в кластер, вказаний у /etc/ecs/ecs.config
- [D2-034](questiones/d2-configuration-management-iac/D2-034.md) — у різних акаунтах GuardDuty може бути вже ввімкнений
- [D2-045](questiones/d2-configuration-management-iac/D2-045.md) — CloudFormation не видаляє непорожній S3 → custom resource (Lambda) очищає бакет на Delete.
- [D2-051](questiones/d2-configuration-management-iac/D2-051.md) — CloudFormation оновлює Lambda код тільки якщо змінився S3Bucket, S3Key або S3ObjectVersion. Отже: новий бак…
- [D3-037](questiones/d3-resilient-cloud-solutions/D3-037.md) — CloudFormation UpdatePolicy: AutoScalingRollingUpdate (батчами, MinInstancesInService=4), AutoScalingReplac…
- [D3-041](questiones/d3-resilient-cloud-solutions/D3-041.md) — health check має перевіряти залежності (БД) і повертати відповідний HTTP-код — ALB перевіряє лише статус-код.
- [D4-002](questiones/d4-monitoring-logging/D4-002.md) — «один інстанс дає > 50% помилок»
- [D4-012](questiones/d4-monitoring-logging/D4-012.md) — EC2 не бачить пам'ять ОС (гіпервізор)
- [D4-022](questiones/d4-monitoring-logging/D4-022.md) — CloudWatch metrics зберігаються максимум 15 місяців (1-хв дані — 15 днів, 5-хв — 63 дні, 1-год — 455 днів).…
- [D5-002](questiones/d5-incident-event-response/D5-002.md) — UPDATE_ROLLBACK_FAILED
- [D5-014](questiones/d5-incident-event-response/D5-014.md) — дії перед термінацією
- [D5-030](questiones/d5-incident-event-response/D5-030.md) — дубль D1-009: нова IAM policy з Deny GitPush на master.
- [D5-032](questiones/d5-incident-event-response/D5-032.md) — мінімальний простій при major upgrade RDS MySQL
- [D6-003](questiones/d6-security-compliance/D6-003.md) — VPC Flow Logs default format показує IP інтерфейсу; для secondary IP (поди VPC CNI) — custom format з pkt-s…
- [D6-052](questiones/d6-security-compliance/D6-052.md) — RDS паролі — в Secrets Manager; DynamoDB — через IAM role (окремих «креденшелів DynamoDB» не існує).

<a id="trap-scope"></a>
## Правильний інструмент — не той об'єкт / рівень

**Як виглядає:** Сервіс вірний, але застосований не туди: CPU ALB замість CPU EC2, access logs на target group замість LB, canaries на production-маршрут замість test-маршруту, права ролі CodePipeline замість CodeBuild, детективний Config замість превентивного hook/SCP.

**Як не попастися:** Перевірте: де саме виникає подія/помилка і хто саме виконує дію.

**Питання з цією пасткою:**

- [D1-003](questiones/d1-sdlc-automation/D1-003.md) — ECS native blue/green має тестовий маршрут (test listener) для green ревізії. CloudWatch Synthetics canarie…
- [D1-016](questiones/d1-sdlc-automation/D1-016.md) — CodeBuild клонує репозиторій через CodeConnections (full clone)
- [D1-035](questiones/d1-sdlc-automation/D1-035.md) — EC2 для CodeDeploy: IAM role (instance profile) з доступом до S3-бакета з ревізіями + встановлений CodeDepl…
- [D1-046](questiones/d1-sdlc-automation/D1-046.md) — протестувати новий маршрут API на малій частці трафіку
- [D1-050](questiones/d1-sdlc-automation/D1-050.md) — автоматичний rollback за CPU
- [D2-016](questiones/d2-configuration-management-iac/D2-016.md) — заблокувати створення S3 без KMS до того, як ресурс з'явиться, незалежно від способу (консоль/CLI/пайплайн)
- [D2-023](questiones/d2-configuration-management-iac/D2-023.md) — EC2 Image Builder: pipeline (патчі + тести) + schedule + distribution з launch permissions для організації …
- [D2-025](questiones/d2-configuration-management-iac/D2-025.md) — попереднє завантаження (pre-pull/cache) великих образів на worker-ноди EKS
- [D2-033](questiones/d2-configuration-management-iac/D2-033.md) — переміщення акаунтів між OU поза Control Tower
- [D2-038](questiones/d2-configuration-management-iac/D2-038.md) — те саме, що D2-023: Image Builder + distribution з launch permissions акаунтам.
- [D4-003](questiones/d4-monitoring-logging/D4-003.md) — логи перед термінацією
- [D4-010](questiones/d4-monitoring-logging/D4-010.md) — organization trail
- [D4-021](questiones/d4-monitoring-logging/D4-021.md) — незалежно від способу створення VPC → AWS Config rule vpc-flow-logs-enabled + auto-remediation.
- [D6-010](questiones/d6-security-compliance/D6-010.md) — IAM Access Analyzer — регіональний: аналізатор з zone of trust = organization у кожному з 4 регіонів (з del…
- [D6-016](questiones/d6-security-compliance/D6-016.md) — Security Hub CSPM: central configuration / declarative policy на root (однакові стандарти, нові акаунти/рег…
- [D6-029](questiones/d6-security-compliance/D6-029.md) — превентивно незалежно від інструменту
- [D6-040](questiones/d6-security-compliance/D6-040.md) — фільтрація за доменами + захист від hard-coded IP
- [D6-053](questiones/d6-security-compliance/D6-053.md) — AMI — регіональний ресурс: SSM Automation створює AMI

<a id="trap-direction"></a>
## Напрямок довіри / акаунт / регіон

**Як виглядає:** Дзеркальні варіанти: роль у акаунті A довіряє B чи навпаки; resource policy на відправнику чи отримувачі; execution role vs resource-based policy Lambda; bootstrap не в тому акаунті.

**Як не попастися:** Правило: роль створюється **там, де ресурси**, і довіряє **тому, хто приходить**. Хто **викликає** Lambda — у resource policy функції; що **робить** Lambda — у execution role.

**Питання з цією пасткою:**

- [D1-010](questiones/d1-sdlc-automation/D1-010.md) — CodePipeline в акаунті A деплоїть CloudFormation в акаунт B. Потрібно: (1) у A — customer-managed KMS key +…
- [D1-044](questiones/d1-sdlc-automation/D1-044.md) — cross-region дія в CodePipeline: для кожного регіону потрібен свій artifact bucket (у artifactStores), а ді…
- [D2-010](questiones/d2-configuration-management-iac/D2-010.md) — центральний DevOps-акаунт деплоїть в акаунти застосунків
- [D2-011](questiones/d2-configuration-management-iac/D2-011.md) — перенести Lambda, що створює акаунти, з management-акаунту в automation-акаунт
- [D2-020](questiones/d2-configuration-management-iac/D2-020.md) — CDK Pipelines cross-account: cdk bootstrap у цільовому (production) акаунті з --trust <tooling-account> та …
- [D4-025](questiones/d4-monitoring-logging/D4-025.md) — cross-account EventBridge: resource policy на шині-отримувачі (monitoring) дозволяє PutEvents; у source-ака…
- [D5-005](questiones/d5-incident-event-response/D5-005.md) — S3
- [D5-009](questiones/d5-incident-event-response/D5-009.md) — CloudTrail-події management-акаунта в інші акаунти
- [D6-018](questiones/d6-security-compliance/D6-018.md) — cross-account AWS Backup copy: (1) source KMS key policy дозволяє акаунту-отримувачу; (2) destination vault…
- [D6-031](questiones/d6-security-compliance/D6-031.md) — Config custom Lambda rule: resource policy Lambda має дозволяти config.amazonaws.com викликати функцію.

<a id="trap-limits"></a>
## Жорсткі ліміти сервісів

**Як виглядає:** Відповідь вирішує число: Lambda 15 хв, API Gateway ~29 с, SQS 256 KB, CodeBuild report 30 днів, CloudWatch metrics 15 міс., DynamoDB Streams ≤2 споживачі на шард, SCP не діє на management-акаунт, EFS не для Windows, Direct Connect — тижні.

**Як не попастися:** Тримайте в голові таблицю лімітів з [exam-tips.md](exam-tips.md#ліміти-які-вирішують-питання).

**Питання з цією пасткою:**

- [D1-028](questiones/d1-sdlc-automation/D1-028.md) — CodeBuild report groups зберігають результати тестів лише 30 днів (не налаштовується!). Для 120 днів
- [D1-037](questiones/d1-sdlc-automation/D1-037.md) — приватний гібридний доступ за 9 днів без приватних маршрутів
- [D1-057](questiones/d1-sdlc-automation/D1-057.md) — тести 2+ години
- [D2-002](questiones/d2-configuration-management-iac/D2-002.md) — service-managed StackSet з auto-deployment на root OU розгортає ресурси в усі member-акаунти, включаючи нов…
- [D2-030](questiones/d2-configuration-management-iac/D2-030.md) — Control Tower Account Factory Customization (AFC) — «blueprint» = Service Catalog product у hub-акаунті. Од…
- [D2-036](questiones/d2-configuration-management-iac/D2-036.md) — один custom patch baseline з кількома джерелами (Sources — внутрішній yum repo + стандартні) + AWS-RunPatch…
- [D2-050](questiones/d2-configuration-management-iac/D2-050.md) — 3+ години
- [D2-052](questiones/d2-configuration-management-iac/D2-052.md) — CPU-важка обробка
- [D3-001](questiones/d3-resilient-cloud-solutions/D3-001.md) — SMB (Windows) і NFS (Linux) одночасно + реплікація в інший регіон
- [D3-019](questiones/d3-resilient-cloud-solutions/D3-019.md) — (1) warm pool (Stopped) — заздалегідь ініціалізовані інстанси для швидкого scale-out; (2) окрема Spot ASG д…
- [D3-023](questiones/d3-resilient-cloud-solutions/D3-023.md) — SMB+NFS, SSD, sub-ms
- [D3-042](questiones/d3-resilient-cloud-solutions/D3-042.md) — шифрування in transit
- [D4-004](questiones/d4-monitoring-logging/D4-004.md) — без змін коду: (1) DLQ для таргету EventBridge — лише SQS standard (FIFO не підтримується); (2) CloudTrail …
- [D4-011](questiones/d4-monitoring-logging/D4-011.md) — CloudWatch agent config у Parameter Store, метрика mem_used_percent з aggregation_dimensions: AutoScalingGr…
- [D4-014](questiones/d4-monitoring-logging/D4-014.md) — EKS Fargate + Container Insights через ADOT: на Fargate немає DaemonSet
- [D4-020](questiones/d4-monitoring-logging/D4-020.md) — записи запитів, включно з невдалою автентифікацією → S3 server access logs (best effort).
- [D5-008](questiones/d5-incident-event-response/D5-008.md) — DynamoDB Streams: не більше 2 споживачів на шард одночасно, інакше throttling. Fan-out: одна Lambda читає с…
- [D5-022](questiones/d5-incident-event-response/D5-022.md) — CodeBuild у VPC не отримує публічних IP → потрібні private subnets + NAT gateway.
- [D5-034](questiones/d5-incident-event-response/D5-034.md) — KCL: один worker на шард максимум
- [D6-009](questiones/d6-security-compliance/D6-009.md) — SCP не діють на management-акаунт! Тому для обмеження в management-акаунті — окремий permission set з expli…
- [D6-033](questiones/d6-security-compliance/D6-033.md) — cross-account Parameter Store: параметр advanced tier (лише advanced можна шарити), спільний доступ через A…
- [D6-037](questiones/d6-security-compliance/D6-037.md) — SCIM access token в IAM Identity Center діє 1 рік

<a id="trap-hook"></a>
## Неправильний lifecycle hook

**Як виглядає:** AfterInstall vs ValidateService, BeforeAllowTraffic vs AfterAllowTraffic, setup vs configure (OpsWorks).

**Як не попастися:** Запам'ятайте порядок хуків і що в кожному вже доступно (сервіс запущено? трафік іде?).

**Питання з цією пасткою:**

- [D1-051](questiones/d1-sdlc-automation/D1-051.md) — Lambda deployment hooks у CodeDeploy: BeforeAllowTraffic і AfterAllowTraffic. Перевірка готовності до перем…
- [D1-058](questiones/d1-sdlc-automation/D1-058.md) — health-перевірка в ValidateService (останній хук EC2/on-prem) + rollback on failure.

<a id="trap-asg-scale"></a>
## Scale-out під час деплою CodeDeploy

**Як виглядає:** Частина інстансів на старій версії, а деплой «успішний» → ASG запустив нові інстанси під час деплою, і вони отримали останню **успішну** ревізію.

**Як не попастися:** Рішення: залишити автооновлення outdated instances (UPDATE) або перезапустити деплой; призупинити scale-in/out під час деплою.

**Питання з цією пасткою:**

- [D1-029](questiones/d1-sdlc-automation/D1-029.md) — під час деплою ASG запустив 3 нові інстанси
- [D5-004](questiones/d5-incident-event-response/D5-004.md) — дубль D1-029: ASG scale-out під час деплою; нові інстанси отримали останню успішну ревізію; автооновлення o…
- [D5-033](questiones/d5-incident-event-response/D5-033.md) — дубль D1-029/D5-004.

<a id="trap-existing-data"></a>
## Нове правило не діє на вже існуючі дані

**Як виглядає:** Реплікація S3/ECR діє лише на нові об'єкти; FAILED не повторюються автоматично. Потрібні Batch Replication / backfill.

**Як не попастися:** Шукайте слова "existing", "already", "before replication was configured".

**Питання з цією пасткою:**

- [D1-012](questiones/d1-sdlc-automation/D1-012.md) — ECR replication діє лише на нові push після налаштування. Для вже існуючих образів — ECR replication backfi…
- [D3-002](questiones/d3-resilient-cloud-solutions/D3-002.md) — повторна реплікація об'єктів зі статусом FAILED

<a id="trap-iam-logic"></a>
## Логіка оцінки IAM / SCP / умов

**Як виглядає:** Explicit Deny перемагає; Allow-SCP поруч з FullAWSAccess нічого не обмежує; boundary — це межа, а не дозвіл; `aws:RequestTag` ≠ `aws:ResourceTag`; Allow у SCP не забороняє.

**Як не попастися:** Для заборон використовуйте **Deny з умовою**; для allow-list — приберіть FullAWSAccess на цьому рівні.

**Питання з цією пасткою:**

- [D6-001](questiones/d6-security-compliance/D6-001.md) — effective permissions = перетин SCP (на всіх рівнях: root
- [D6-004](questiones/d6-security-compliance/D6-004.md) — делегування створення ролей без ескалації
- [D6-007](questiones/d6-security-compliance/D6-007.md) — prod — ReadOnly для групи; аварійний доступ — окремий permission set для призначеного інженера (assume pipe…
- [D6-012](questiones/d6-security-compliance/D6-012.md) — least privilege: Action: ec2:StopInstances, Resource: arn:aws:ec2:*:*:instance/*, Condition ec2:ResourceTag…
- [D6-014](questiones/d6-security-compliance/D6-014.md) — CloudWatch Logs data protection policy з custom data identifier (regex) маскує значення; щоб бачити оригіна…
- [D6-017](questiones/d6-security-compliance/D6-017.md) — ABAC: ec2:ResourceTag/costCenter == ${aws:PrincipalTag/costCenter}.
- [D6-021](questiones/d6-security-compliance/D6-021.md) — класичний патерн permissions boundary: дозволити iam:CreateRole/PutRolePolicy/... лише з умовою iam:Permiss…
- [D6-027](questiones/d6-security-compliance/D6-027.md) — SCP allow-list: SCP Allow не додаються, а перетинаються по ієрархії. Треба: на новій OU замінити FullAWSAcc…
- [D6-030](questiones/d6-security-compliance/D6-030.md) — захист від крадіжки креденшелів інстансу: SCP Deny, якщо aws:Ec2InstanceSourceVpc ≠ aws:SourceVpc або aws:E…
- [D6-038](questiones/d6-security-compliance/D6-038.md) — обмеження регіонів
- [D6-041](questiones/d6-security-compliance/D6-041.md) — SCP Deny s3:PutObject при StringNotEquals s3:x-amz-server-side-encryption = aws:kms.

<a id="trap-legacy"></a>
## Застарілі сервіси й формулювання

**Як виглядає:** Старі питання згадують OpsWorks, Inspector Classic, CloudWatch Events, Multi-container Docker Beanstalk, «EFS через S3». У відповідях іспиту 2025-2026 частіше нові: EventBridge, Inspector v2, EFS Replication, DataSync, cross-region actions CodePipeline.

**Як не попастися:** Якщо серед варіантів є і старий, і сучасний нативний спосіб — обирайте нативний.

**Питання з цією пасткою:**

- [D2-042](questiones/d2-configuration-management-iac/D2-042.md) — OpsWorks lifecycle events: Setup, Configure (запускається на всіх інстансах стека при вході/виході будь-яко…
- [D2-043](questiones/d2-configuration-management-iac/D2-043.md) — непідтримувані мови в Beanstalk → Docker платформа (образи в ECR).
- [D3-045](questiones/d3-resilient-cloud-solutions/D3-045.md) — (застаріле питання) EFS DR без peering
- [D5-025](questiones/d5-incident-event-response/D5-025.md) — (OpsWorks, legacy) — подія aws.opsworks з initiated_by: auto-healing → Lambda → Slack.
- [D5-029](questiones/d5-incident-event-response/D5-029.md) — (старий підхід) копіювати артефакти в S3 іншого регіону, де інший пайплайн має S3 source. Сьогодні — cross-…
- [D6-046](questiones/d6-security-compliance/D6-046.md) — (Inspector Classic, legacy) — створити EC2 з AMI, тегувати, запустити assessment, термінувати; оркестрація …
