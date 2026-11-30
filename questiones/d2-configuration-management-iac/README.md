# Domain 2: Configuration Management and IaC

**Керування конфігурацією та IaC** · вага на іспиті DOP-C02: **17%** · питань у цій добірці: **52**

📖 Теорія та шпаргалка: [guides/d2-configuration-management-iac.md](../../guides/d2-configuration-management-iac.md) · ⬅️ [Усі домени](../README.md)

| # | Тема (суть) | Тип | Пастка |
|---|---|---|---|
| [D2-001](D2-001.md) | щоб зареєструвати новий акаунт у Control Tower програмно: (1) у новому акаунті створити роль AWSControlTowe… | select 2 | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D2-002](D2-002.md) | service-managed StackSet з auto-deployment на root OU розгортає ресурси в усі member-акаунти, включаючи нов… | single | [limits](../../tricky-questions.md#trap-limits) |
| [D2-003](D2-003.md) | чистка ECR | single | [overhead](../../tricky-questions.md#trap-overhead) |
| [D2-004](D2-004.md) | реєстрація on-prem серверів у SSM (hybrid activation): IAM service role для SSM + activation code/ID з лімі… | single | — |
| [D2-005](D2-005.md) | швидкий деплой + швидкий rollback Lambda | single | — |
| [D2-006](D2-006.md) | CDK: L1 = Cfn* (сирий CloudFormation), L2 = зручні конструкції з дефолтами, L3 = patterns (композиція кільк… | single | — |
| [D2-007](D2-007.md) | AWS Config managed rule cloudformation-stack-drift-detection-check | single | [polling](../../tricky-questions.md#trap-polling) |
| [D2-008](D2-008.md) | Patch Manager (baselines + scheduled patching) | single | — |
| [D2-009](D2-009.md) | захист БД від заміни: (1) Stack policy з Deny на Update:Replace і Update:Delete для logical ID БД — блокує … | select 2 | [order](../../tricky-questions.md#trap-order) |
| [D2-010](D2-010.md) | центральний DevOps-акаунт деплоїть в акаунти застосунків | single | [direction](../../tricky-questions.md#trap-direction) |
| [D2-011](D2-011.md) | перенести Lambda, що створює акаунти, з management-акаунту в automation-акаунт | single | [direction](../../tricky-questions.md#trap-direction) |
| [D2-012](D2-012.md) | багато команд, різна готовність | single | — |
| [D2-013](D2-013.md) | Default Host Management Configuration (DHMC) — SSM автоматично керує всіма EC2 в акаунті/регіоні без instan… | single | — |
| [D2-014](D2-014.md) | версіонований S3-бакет не видаляється, поки є версії і delete markers. Custom resource має видаляти всі obj… | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D2-015](D2-015.md) | незалежні стеки, які ділять значення, з захистом від видалення | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D2-016](D2-016.md) | заблокувати створення S3 без KMS до того, як ресурс з'явиться, незалежно від способу (консоль/CLI/пайплайн) | single | [scope](../../tricky-questions.md#trap-scope) |
| [D2-017](D2-017.md) | Image Builder distribution settings можуть автоматично створювати нову версію launch template з AMI ID; ASG… | single | — |
| [D2-018](D2-018.md) | перевірка на cdk synth, локально і в CI, з ім'ям construct | single | — |
| [D2-019](D2-019.md) | розгортання ізольованих копій у різні регіони → StackSets з admin-акаунту (cross-region). | single | — |
| [D2-020](D2-020.md) | CDK Pipelines cross-account: cdk bootstrap у цільовому (production) акаунті з --trust <tooling-account> та … | single | [direction](../../tricky-questions.md#trap-direction) |
| [D2-021](D2-021.md) | кастомізація Config recorders у Control Tower: EventBridge у management-акаунті на події lifecycle (CreateM… | select 3 | — |
| [D2-022](D2-022.md) | Step Functions Distributed Map: ToleratedFailurePercentage (2%) + ResultWriter у S3 (результати мільйонів д… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D2-023](D2-023.md) | EC2 Image Builder: pipeline (патчі + тести) + schedule + distribution з launch permissions для організації … | single | [scope](../../tricky-questions.md#trap-scope) |
| [D2-024](D2-024.md) | EC2 у ECS-кластері реєструється в кластер, вказаний у /etc/ecs/ecs.config | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D2-025](D2-025.md) | попереднє завантаження (pre-pull/cache) великих образів на worker-ноди EKS | single | [scope](../../tricky-questions.md#trap-scope) |
| [D2-026](D2-026.md) | перевикористовуваний блок ресурсів, що стає частиною стека команди, без коду | single | — |
| [D2-027](D2-027.md) | AWS License Manager — self-managed license, vCPU, hard limit 800, асоціація з AMI на всю організацію | single | [almost](../../tricky-questions.md#trap-almost) |
| [D2-028](D2-028.md) | «перейменувати» стек: DeletionPolicy: Retain на всі ресурси → видалити стек → новий стек + resource import. | single | [almost](../../tricky-questions.md#trap-almost) |
| [D2-029](D2-029.md) | розклад + послідовність + email на помилку + мінімум коду | single | [almost](../../tricky-questions.md#trap-almost) |
| [D2-030](D2-030.md) | Control Tower Account Factory Customization (AFC) — «blueprint» = Service Catalog product у hub-акаунті. Од… | single | [limits](../../tricky-questions.md#trap-limits) |
| [D2-031](D2-031.md) | State Manager association з таргетом по тегах — нові managed nodes отримують конфігурацію одразу (apply on … | single | — |
| [D2-032](D2-032.md) | CDK construct → CDK app з CfnStackSet (service-managed, OU targets, regional concurrency/failure tolerance). | single | [overhead](../../tricky-questions.md#trap-overhead) |
| [D2-033](D2-033.md) | переміщення акаунтів між OU поза Control Tower | select 2 | [scope](../../tricky-questions.md#trap-scope) |
| [D2-034](D2-034.md) | у різних акаунтах GuardDuty може бути вже ввімкнений | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D2-035](D2-035.md) | міграція БД у Beanstalk лише один раз → .ebextensions container_commands з leader_only: true. | single | [almost](../../tricky-questions.md#trap-almost) |
| [D2-036](D2-036.md) | один custom patch baseline з кількома джерелами (Sources — внутрішній yum repo + стандартні) + AWS-RunPatch… | single | [limits](../../tricky-questions.md#trap-limits) |
| [D2-037](D2-037.md) | гібридний флот (on-prem через hybrid activation + EC2) | single | [overhead](../../tricky-questions.md#trap-overhead) |
| [D2-038](D2-038.md) | те саме, що D2-023: Image Builder + distribution з launch permissions акаунтам. | single | [scope](../../tricky-questions.md#trap-scope) |
| [D2-039](D2-039.md) | VPA у режимі рекомендацій (updateMode: Off) дає рекомендації requests; HPA лишається для масштабування за т… | single | — |
| [D2-040](D2-040.md) | Beanstalk deployment policies: All at once (простій), Rolling (без нових ресурсів, менша ємність), Rolling … | single | [almost](../../tricky-questions.md#trap-almost) |
| [D2-041](D2-041.md) | тег latest — mutable; інстанси використовують закешований образ. Рішення — посилатись на digest (@sha256:..… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D2-042](D2-042.md) | OpsWorks lifecycle events: Setup, Configure (запускається на всіх інстансах стека при вході/виході будь-яко… | single | [legacy](../../tricky-questions.md#trap-legacy) |
| [D2-043](D2-043.md) | непідтримувані мови в Beanstalk → Docker платформа (образи в ECR). | single | [legacy](../../tricky-questions.md#trap-legacy) |
| [D2-044](D2-044.md) | CloudFormation параметр типу AWS::SSM::Parameter::Value<AWS::EC2::Image::Id> читає AMI ID з Parameter Store… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D2-045](D2-045.md) | CloudFormation не видаляє непорожній S3 → custom resource (Lambda) очищає бакет на Delete. | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D2-046](D2-046.md) | одна Lambda для старих і нових клієнтів | single | [almost](../../tricky-questions.md#trap-almost) |
| [D2-047](D2-047.md) | InsufficientCapabilitiesException | single | — |
| [D2-048](D2-048.md) | «малий трафік 10 хв, потім усе» = LambdaCanary10Percent10Minutes; авто-rollback = CloudWatch alarm на метри… | select 2 | [almost](../../tricky-questions.md#trap-almost) |
| [D2-049](D2-049.md) | змінити ALB Beanstalk через код | single | — |
| [D2-050](D2-050.md) | 3+ години | single | [limits](../../tricky-questions.md#trap-limits) |
| [D2-051](D2-051.md) | CloudFormation оновлює Lambda код тільки якщо змінився S3Bucket, S3Key або S3ObjectVersion. Отже: новий бак… | select 3 | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D2-052](D2-052.md) | CPU-важка обробка | single | [limits](../../tricky-questions.md#trap-limits) |
