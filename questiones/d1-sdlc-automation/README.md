# Domain 1: SDLC Automation

**Автоматизація SDLC (CI/CD)** · вага на іспиті DOP-C02: **22%** · питань у цій добірці: **58**

📖 Теорія та шпаргалка: [guides/d1-sdlc-automation.md](../../guides/d1-sdlc-automation.md) · ⬅️ [Усі домени](../README.md)

| # | Тема (суть) | Тип | Пастка |
|---|---|---|---|
| [D1-001](D1-001.md) | класичний blue/green на одному ALB з двома target group. Спершу треба повністю підготувати green (instance … | single | [order](../../tricky-questions.md#trap-order) |
| [D1-002](D1-002.md) | ECS blue/green через CloudFormation робиться за допомогою AWS::CodeDeployBlueGreen transform + hook. Тип зс… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D1-003](D1-003.md) | ECS native blue/green має тестовий маршрут (test listener) для green ревізії. CloudWatch Synthetics canarie… | single | [scope](../../tricky-questions.md#trap-scope) |
| [D1-004](D1-004.md) | замінити «CodeBuild + Run Command» на правильний CI/CD: CodePipeline (source | select 2 | [order](../../tricky-questions.md#trap-order) |
| [D1-005](D1-005.md) | потрібен повний контроль хоста (конкретні версії Tomcat/HAProxy/Varnish, kernel settings) + автоскейлінг | single | — |
| [D1-006](D1-006.md) | CodeDeploy blue/green падає на AllowTraffic, а в логах помилок немає | single | — |
| [D1-007](D1-007.md) | після деплою API треба автоматично експортувати SDK з API Gateway (GetSdk) і покласти в S3 + інвалідувати C… | single | [polling](../../tricky-questions.md#trap-polling) |
| [D1-008](D1-008.md) | unit tests + code coverage + «fail if < 75%» | single | [overhead](../../tricky-questions.md#trap-overhead) |
| [D1-009](D1-009.md) | заборона push у main для групи з AWS managed policy AWSCodeCommitPowerUser | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D1-010](D1-010.md) | CodePipeline в акаунті A деплоїть CloudFormation в акаунт B. Потрібно: (1) у A — customer-managed KMS key +… | select 3 | [direction](../../tricky-questions.md#trap-direction) |
| [D1-011](D1-011.md) | на кожен push | single | [polling](../../tricky-questions.md#trap-polling) |
| [D1-012](D1-012.md) | ECR replication діє лише на нові push після налаштування. Для вже існуючих образів — ECR replication backfi… | single | [existing-data](../../tricky-questions.md#trap-existing-data) |
| [D1-013](D1-013.md) | тестування мобільних застосунків на реальних пристроях → AWS Device Farm test action у CodePipeline. | single | [overhead](../../tricky-questions.md#trap-overhead) |
| [D1-014](D1-014.md) | публікація версіонованих пакетів + кешування сторонніх залежностей | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D1-015](D1-015.md) | Git-колаборація, PR, історія ревізій, гілки integration/production | single | — |
| [D1-016](D1-016.md) | CodeBuild клонує репозиторій через CodeConnections (full clone) | single | [scope](../../tricky-questions.md#trap-scope) |
| [D1-017](D1-017.md) | dev | single | [almost](../../tricky-questions.md#trap-almost) |
| [D1-018](D1-018.md) | нова копія флоту + без простою + перемикання після готовності + 2 години на тестування до знищення старого | single | [almost](../../tricky-questions.md#trap-almost) |
| [D1-019](D1-019.md) | Beanstalk + RDS, що живе окремо від середовища, immutable deployments (новий флот перевіряється до заміни),… | select 3 | — |
| [D1-020](D1-020.md) | артефакти CodeBuild → S3 як artifacts output + секція artifacts у buildspec. | single | [overhead](../../tricky-questions.md#trap-overhead) |
| [D1-021](D1-021.md) | CodePipeline V2 підтримує execution modes: SUPERSEDED (новий запуск витісняє старий, дефолт), QUEUED (по че… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D1-022](D1-022.md) | CodePipeline має нативну EKS deploy action (Helm/kubectl), яка доступна лише у V2 пайплайнах і може працюва… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D1-023](D1-023.md) | EC2 має автентифікуватись у CodeArtifact | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D1-024](D1-024.md) | єдиний підхід до Lambda і ECS | single | [overhead](../../tricky-questions.md#trap-overhead) |
| [D1-025](D1-025.md) | 15% трафіку на beta з мінімальними змінами → ALB weighted target groups (85/15) у тому ж listener rule. | single | — |
| [D1-026](D1-026.md) | load-тести в пайплайні | single | — |
| [D1-027](D1-027.md) | один buildspec для всіх гілок; ім'я артефакту з змінної CODEBUILD_SOURCE_VERSION (або CODEBUILD_WEBHOOK_HEA… | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D1-028](D1-028.md) | CodeBuild report groups зберігають результати тестів лише 30 днів (не налаштовується!). Для 120 днів | single | [limits](../../tricky-questions.md#trap-limits) |
| [D1-029](D1-029.md) | під час деплою ASG запустив 3 нові інстанси | single | [asg-scale](../../tricky-questions.md#trap-asg-scale) |
| [D1-030](D1-030.md) | щоденний hardened container image у 3 регіони | single | — |
| [D1-031](D1-031.md) | те саме, що D1-004: CodePipeline (build | select 2 | [order](../../tricky-questions.md#trap-order) |
| [D1-032](D1-032.md) | unit-тести CDK | select 2 | — |
| [D1-033](D1-033.md) | API на EC2 + статичний UI в S3, незалежні релізи | single | — |
| [D1-034](D1-034.md) | окремі пайплайни на кожну гілку (validation і live), live має manual approval, Lambda+API Gateway деплоятьс… | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D1-035](D1-035.md) | EC2 для CodeDeploy: IAM role (instance profile) з доступом до S3-бакета з ревізіями + встановлений CodeDepl… | single | [scope](../../tricky-questions.md#trap-scope) |
| [D1-036](D1-036.md) | 10% трафіку | select 2 | [almost](../../tricky-questions.md#trap-almost) |
| [D1-037](D1-037.md) | приватний гібридний доступ за 9 днів без приватних маршрутів | single | [limits](../../tricky-questions.md#trap-limits) |
| [D1-038](D1-038.md) | тільки схвалені версії npm | single | — |
| [D1-039](D1-039.md) | manual approval перед продом + права codepipeline:PutApprovalResult лише офіцерам безпеки; доказ «хто і кол… | select 2 | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D1-040](D1-040.md) | Beanstalk blue/green через CodePipeline: деплой у нове середовище → Lambda робить SwapEnvironmentCNAMEs. | single | — |
| [D1-041](D1-041.md) | Lambda, викликана CodePipeline, зобов'язана викликати PutJobSuccessResult або PutJobFailureResult. Інакше д… | single | — |
| [D1-042](D1-042.md) | CodeCommit | select 2 | — |
| [D1-043](D1-043.md) | ECS rolling deploy в CodePipeline: ECS (standard) deploy action + артефакт imagedefinitions.json (ім'я конт… | select 3 | — |
| [D1-044](D1-044.md) | cross-region дія в CodePipeline: для кожного регіону потрібен свій artifact bucket (у artifactStores), а ді… | select 2 | [direction](../../tricky-questions.md#trap-direction) |
| [D1-045](D1-045.md) | безпека buildspec: (1) AWS ключі | select 3 | — |
| [D1-046](D1-046.md) | протестувати новий маршрут API на малій частці трафіку | single | [scope](../../tricky-questions.md#trap-scope) |
| [D1-047](D1-047.md) | master → dev+staging одним пайплайном, production-гілка → prod другим пайплайном. Один репозиторій. | single | [almost](../../tricky-questions.md#trap-almost) |
| [D1-048](D1-048.md) | валідація PR: EventBridge на pullRequestCreated/SourceBranchUpdated | single | [polling](../../tricky-questions.md#trap-polling) |
| [D1-049](D1-049.md) | провали пайплайна | select 2 | [almost](../../tricky-questions.md#trap-almost) |
| [D1-050](D1-050.md) | автоматичний rollback за CPU | single | [scope](../../tricky-questions.md#trap-scope) |
| [D1-051](D1-051.md) | Lambda deployment hooks у CodeDeploy: BeforeAllowTraffic і AfterAllowTraffic. Перевірка готовності до перем… | single | [hook](../../tricky-questions.md#trap-hook) |
| [D1-052](D1-052.md) | один репозиторій, пайплайн на master, feature-гілки + PR, IAM-policy забороняє прямий push у master. | single | [almost](../../tricky-questions.md#trap-almost) |
| [D1-053](D1-053.md) | CodeBuild логіниться в ECR (aws ecr get-login-password), збирає/пушить образ; далі CodeDeploy ECS blue/gree… | single | — |
| [D1-054](D1-054.md) | дубль D1-017 (master замість main) — 4 deployment groups + manual approval. | single | [almost](../../tricky-questions.md#trap-almost) |
| [D1-055](D1-055.md) | дії в одній стадії CodePipeline з однаковим runOrder виконуються паралельно. | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D1-056](D1-056.md) | Jenkins HA + еластичні збірки дешево | single | — |
| [D1-057](D1-057.md) | тести 2+ години | single | [limits](../../tricky-questions.md#trap-limits) |
| [D1-058](D1-058.md) | health-перевірка в ValidateService (останній хук EC2/on-prem) + rollback on failure. | single | [hook](../../tricky-questions.md#trap-hook) |
