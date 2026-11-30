# 📚 Глосарій DOP-C02 (українською)

Визначення ключових сервісів і понять. Під кожним терміном — питання з дампів, де він зустрічається (знайдено автоматично за ключовими словами).

**Розділи:** [CI/CD](#cat-ci-cd) · [Стратегії](#cat--) · [Compute](#cat-compute) · [IaC](#cat-iac) · [Ops](#cat-ops) · [Governance](#cat-governance) · [Resilience](#cat-resilience) · [Monitoring](#cat-monitoring) · [Security](#cat-security)

<a id="cat-ci-cd"></a>
## CI/CD

<a id="codepipeline"></a>
### AWS CodePipeline

Оркестратор CI/CD: стадії (stages) → дії (actions). Дії в одній стадії з однаковим `runOrder` йдуть паралельно. V2 пайплайни мають тригери з фільтрами (гілки, теги, шляхи) та execution modes QUEUED / SUPERSEDED / PARALLEL. Lambda-дія мусить викликати `PutJobSuccessResult`/`PutJobFailureResult`.

<details><summary>Питання (43)</summary>

[D1-004](questiones/d1-sdlc-automation/D1-004.md), [D1-005](questiones/d1-sdlc-automation/D1-005.md), [D1-007](questiones/d1-sdlc-automation/D1-007.md), [D1-008](questiones/d1-sdlc-automation/D1-008.md), [D1-010](questiones/d1-sdlc-automation/D1-010.md), [D1-013](questiones/d1-sdlc-automation/D1-013.md), [D1-016](questiones/d1-sdlc-automation/D1-016.md), [D1-017](questiones/d1-sdlc-automation/D1-017.md), [D1-022](questiones/d1-sdlc-automation/D1-022.md), [D1-026](questiones/d1-sdlc-automation/D1-026.md), [D1-028](questiones/d1-sdlc-automation/D1-028.md), [D1-030](questiones/d1-sdlc-automation/D1-030.md), [D1-031](questiones/d1-sdlc-automation/D1-031.md), [D1-032](questiones/d1-sdlc-automation/D1-032.md), [D1-033](questiones/d1-sdlc-automation/D1-033.md), [D1-034](questiones/d1-sdlc-automation/D1-034.md), [D1-035](questiones/d1-sdlc-automation/D1-035.md), [D1-038](questiones/d1-sdlc-automation/D1-038.md), [D1-039](questiones/d1-sdlc-automation/D1-039.md), [D1-040](questiones/d1-sdlc-automation/D1-040.md), [D1-041](questiones/d1-sdlc-automation/D1-041.md), [D1-042](questiones/d1-sdlc-automation/D1-042.md), [D1-043](questiones/d1-sdlc-automation/D1-043.md), [D1-044](questiones/d1-sdlc-automation/D1-044.md), [D1-047](questiones/d1-sdlc-automation/D1-047.md), [D1-049](questiones/d1-sdlc-automation/D1-049.md), [D1-051](questiones/d1-sdlc-automation/D1-051.md), [D1-053](questiones/d1-sdlc-automation/D1-053.md), [D1-054](questiones/d1-sdlc-automation/D1-054.md), [D1-055](questiones/d1-sdlc-automation/D1-055.md), [D1-057](questiones/d1-sdlc-automation/D1-057.md), [D2-009](questiones/d2-configuration-management-iac/D2-009.md), [D2-023](questiones/d2-configuration-management-iac/D2-023.md), [D2-041](questiones/d2-configuration-management-iac/D2-041.md), [D2-047](questiones/d2-configuration-management-iac/D2-047.md), [D2-048](questiones/d2-configuration-management-iac/D2-048.md), [D2-049](questiones/d2-configuration-management-iac/D2-049.md), [D2-051](questiones/d2-configuration-management-iac/D2-051.md), [D3-014](questiones/d3-resilient-cloud-solutions/D3-014.md), [D5-029](questiones/d5-incident-event-response/D5-029.md), [D6-005](questiones/d6-security-compliance/D6-005.md), [D6-007](questiones/d6-security-compliance/D6-007.md), [D6-026](questiones/d6-security-compliance/D6-026.md)

</details>

<a id="codebuild"></a>
### AWS CodeBuild

Керований сервіс збірки: `buildspec.yml` (phases install/pre_build/build/post_build, artifacts, reports, cache, env.parameter-store/secrets-manager). Таймаут до 8 год. Report groups тримають результати тестів 30 днів. У VPC не має публічного IP — потрібен NAT.

<details><summary>Питання (30)</summary>

[D1-004](questiones/d1-sdlc-automation/D1-004.md), [D1-008](questiones/d1-sdlc-automation/D1-008.md), [D1-014](questiones/d1-sdlc-automation/D1-014.md), [D1-016](questiones/d1-sdlc-automation/D1-016.md), [D1-020](questiones/d1-sdlc-automation/D1-020.md), [D1-022](questiones/d1-sdlc-automation/D1-022.md), [D1-024](questiones/d1-sdlc-automation/D1-024.md), [D1-026](questiones/d1-sdlc-automation/D1-026.md), [D1-027](questiones/d1-sdlc-automation/D1-027.md), [D1-028](questiones/d1-sdlc-automation/D1-028.md), [D1-030](questiones/d1-sdlc-automation/D1-030.md), [D1-031](questiones/d1-sdlc-automation/D1-031.md), [D1-032](questiones/d1-sdlc-automation/D1-032.md), [D1-033](questiones/d1-sdlc-automation/D1-033.md), [D1-034](questiones/d1-sdlc-automation/D1-034.md), [D1-038](questiones/d1-sdlc-automation/D1-038.md), [D1-040](questiones/d1-sdlc-automation/D1-040.md), [D1-042](questiones/d1-sdlc-automation/D1-042.md), [D1-045](questiones/d1-sdlc-automation/D1-045.md), [D1-048](questiones/d1-sdlc-automation/D1-048.md), [D1-051](questiones/d1-sdlc-automation/D1-051.md), [D1-053](questiones/d1-sdlc-automation/D1-053.md), [D1-055](questiones/d1-sdlc-automation/D1-055.md), [D1-056](questiones/d1-sdlc-automation/D1-056.md), [D1-057](questiones/d1-sdlc-automation/D1-057.md), [D2-010](questiones/d2-configuration-management-iac/D2-010.md), [D2-041](questiones/d2-configuration-management-iac/D2-041.md), [D5-022](questiones/d5-incident-event-response/D5-022.md), [D5-029](questiones/d5-incident-event-response/D5-029.md), [D6-026](questiones/d6-security-compliance/D6-026.md)

</details>

<a id="codedeploy"></a>
### AWS CodeDeploy

Деплой на EC2/on-prem, Lambda, ECS. Конфігурації: AllAtOnce, HalfAtATime, OneAtATime, Canary, Linear. Rollback за провалом деплою або CloudWatch alarm. Для EC2 потрібен CodeDeploy agent та instance profile з доступом до S3.

<details><summary>Питання (32)</summary>

[D1-002](questiones/d1-sdlc-automation/D1-002.md), [D1-004](questiones/d1-sdlc-automation/D1-004.md), [D1-005](questiones/d1-sdlc-automation/D1-005.md), [D1-006](questiones/d1-sdlc-automation/D1-006.md), [D1-014](questiones/d1-sdlc-automation/D1-014.md), [D1-017](questiones/d1-sdlc-automation/D1-017.md), [D1-018](questiones/d1-sdlc-automation/D1-018.md), [D1-023](questiones/d1-sdlc-automation/D1-023.md), [D1-024](questiones/d1-sdlc-automation/D1-024.md), [D1-029](questiones/d1-sdlc-automation/D1-029.md), [D1-030](questiones/d1-sdlc-automation/D1-030.md), [D1-031](questiones/d1-sdlc-automation/D1-031.md), [D1-033](questiones/d1-sdlc-automation/D1-033.md), [D1-035](questiones/d1-sdlc-automation/D1-035.md), [D1-036](questiones/d1-sdlc-automation/D1-036.md), [D1-040](questiones/d1-sdlc-automation/D1-040.md), [D1-041](questiones/d1-sdlc-automation/D1-041.md), [D1-043](questiones/d1-sdlc-automation/D1-043.md), [D1-050](questiones/d1-sdlc-automation/D1-050.md), [D1-051](questiones/d1-sdlc-automation/D1-051.md), [D1-053](questiones/d1-sdlc-automation/D1-053.md), [D1-054](questiones/d1-sdlc-automation/D1-054.md), [D1-057](questiones/d1-sdlc-automation/D1-057.md), [D1-058](questiones/d1-sdlc-automation/D1-058.md), [D2-005](questiones/d2-configuration-management-iac/D2-005.md), [D2-048](questiones/d2-configuration-management-iac/D2-048.md), [D5-004](questiones/d5-incident-event-response/D5-004.md), [D5-007](questiones/d5-incident-event-response/D5-007.md), [D5-012](questiones/d5-incident-event-response/D5-012.md), [D5-029](questiones/d5-incident-event-response/D5-029.md), [D5-033](questiones/d5-incident-event-response/D5-033.md), [D6-052](questiones/d6-security-compliance/D6-052.md)

</details>

<a id="appspec"></a>
### AppSpec / lifecycle hooks

EC2: ApplicationStop → DownloadBundle → BeforeInstall → Install → AfterInstall → ApplicationStart → ValidateService (+ BeforeBlockTraffic/BlockTraffic/AfterBlockTraffic/BeforeAllowTraffic/AllowTraffic/AfterAllowTraffic з ELB). Lambda/ECS: BeforeAllowTraffic, AfterAllowTraffic (ECS ще BeforeInstall/AfterInstall/AfterAllowTestTraffic).

<details><summary>Питання (10)</summary>

[D1-002](questiones/d1-sdlc-automation/D1-002.md), [D1-005](questiones/d1-sdlc-automation/D1-005.md), [D1-006](questiones/d1-sdlc-automation/D1-006.md), [D1-023](questiones/d1-sdlc-automation/D1-023.md), [D1-029](questiones/d1-sdlc-automation/D1-029.md), [D1-043](questiones/d1-sdlc-automation/D1-043.md), [D1-050](questiones/d1-sdlc-automation/D1-050.md), [D1-051](questiones/d1-sdlc-automation/D1-051.md), [D1-058](questiones/d1-sdlc-automation/D1-058.md), [D5-007](questiones/d5-incident-event-response/D5-007.md)

</details>

<a id="codecommit"></a>
### AWS CodeCommit

Керований Git (для нових клієнтів доступ обмежено з 2024, але в іспиті ще трапляється). Немає resource-based policies — доступ лише через IAM (умова `codecommit:References` для гілок). Події → EventBridge; triggers → SNS/Lambda.

<details><summary>Питання (22)</summary>

[D1-005](questiones/d1-sdlc-automation/D1-005.md), [D1-009](questiones/d1-sdlc-automation/D1-009.md), [D1-011](questiones/d1-sdlc-automation/D1-011.md), [D1-015](questiones/d1-sdlc-automation/D1-015.md), [D1-017](questiones/d1-sdlc-automation/D1-017.md), [D1-026](questiones/d1-sdlc-automation/D1-026.md), [D1-031](questiones/d1-sdlc-automation/D1-031.md), [D1-034](questiones/d1-sdlc-automation/D1-034.md), [D1-035](questiones/d1-sdlc-automation/D1-035.md), [D1-038](questiones/d1-sdlc-automation/D1-038.md), [D1-040](questiones/d1-sdlc-automation/D1-040.md), [D1-042](questiones/d1-sdlc-automation/D1-042.md), [D1-043](questiones/d1-sdlc-automation/D1-043.md), [D1-047](questiones/d1-sdlc-automation/D1-047.md), [D1-048](questiones/d1-sdlc-automation/D1-048.md), [D1-052](questiones/d1-sdlc-automation/D1-052.md), [D1-053](questiones/d1-sdlc-automation/D1-053.md), [D1-054](questiones/d1-sdlc-automation/D1-054.md), [D1-057](questiones/d1-sdlc-automation/D1-057.md), [D2-041](questiones/d2-configuration-management-iac/D2-041.md), [D5-029](questiones/d5-incident-event-response/D5-029.md), [D5-030](questiones/d5-incident-event-response/D5-030.md)

</details>

<a id="codeartifact"></a>
### AWS CodeArtifact

Керований репозиторій пакетів (npm, PyPI, Maven, NuGet…). Upstream repositories + external connection до публічних реєстрів (кешування). Токен через `aws codeartifact login` (до 12 год). Не плутати з AWS Artifact (compliance-звіти).

<details><summary>Питання (7)</summary>

[D1-004](questiones/d1-sdlc-automation/D1-004.md), [D1-014](questiones/d1-sdlc-automation/D1-014.md), [D1-020](questiones/d1-sdlc-automation/D1-020.md), [D1-023](questiones/d1-sdlc-automation/D1-023.md), [D1-031](questiones/d1-sdlc-automation/D1-031.md), [D1-037](questiones/d1-sdlc-automation/D1-037.md), [D1-038](questiones/d1-sdlc-automation/D1-038.md)

</details>

<a id="codeconnections"></a>
### AWS CodeConnections

З'єднання з GitHub/GitLab/Bitbucket (раніше CodeStar Connections). Кожна роль, що використовує з'єднання (CodePipeline, CodeBuild), потребує `codeconnections:UseConnection`.

<details><summary>Питання (3)</summary>

[D1-004](questiones/d1-sdlc-automation/D1-004.md), [D1-016](questiones/d1-sdlc-automation/D1-016.md), [D1-021](questiones/d1-sdlc-automation/D1-021.md)

</details>

<a id="devicefarm"></a>
### AWS Device Farm

Тестування мобільних і веб-застосунків на реальних пристроях/браузерах; є дія в CodePipeline.

<details><summary>Питання (2)</summary>

[D1-013](questiones/d1-sdlc-automation/D1-013.md), [D1-026](questiones/d1-sdlc-automation/D1-026.md)

</details>

<a id="ecr"></a>
### Amazon ECR

Приватний реєстр образів: lifecycle policies, tag immutability, replication (cross-region/account) + backfill, basic scanning vs enhanced scanning (Inspector, continuous).

<details><summary>Питання (20)</summary>

[D1-005](questiones/d1-sdlc-automation/D1-005.md), [D1-012](questiones/d1-sdlc-automation/D1-012.md), [D1-021](questiones/d1-sdlc-automation/D1-021.md), [D1-030](questiones/d1-sdlc-automation/D1-030.md), [D1-037](questiones/d1-sdlc-automation/D1-037.md), [D1-042](questiones/d1-sdlc-automation/D1-042.md), [D1-043](questiones/d1-sdlc-automation/D1-043.md), [D1-053](questiones/d1-sdlc-automation/D1-053.md), [D2-003](questiones/d2-configuration-management-iac/D2-003.md), [D2-025](questiones/d2-configuration-management-iac/D2-025.md), [D2-041](questiones/d2-configuration-management-iac/D2-041.md), [D2-043](questiones/d2-configuration-management-iac/D2-043.md), [D3-036](questiones/d3-resilient-cloud-solutions/D3-036.md), [D4-030](questiones/d4-monitoring-logging/D4-030.md), [D4-035](questiones/d4-monitoring-logging/D4-035.md), [D6-005](questiones/d6-security-compliance/D6-005.md), [D6-008](questiones/d6-security-compliance/D6-008.md), [D6-023](questiones/d6-security-compliance/D6-023.md), [D6-026](questiones/d6-security-compliance/D6-026.md), [D6-031](questiones/d6-security-compliance/D6-031.md)

</details>

<a id="cat--"></a>
## Стратегії

<a id="blue-green"></a>
### Blue/Green deployment

Дві повні копії середовища; трафік перемикається цілком (ALB listener, target groups, DNS, CNAME swap у Beanstalk). Швидкий rollback — повернути трафік назад.

<details><summary>Питання (11)</summary>

[D1-001](questiones/d1-sdlc-automation/D1-001.md), [D1-002](questiones/d1-sdlc-automation/D1-002.md), [D1-003](questiones/d1-sdlc-automation/D1-003.md), [D1-006](questiones/d1-sdlc-automation/D1-006.md), [D1-018](questiones/d1-sdlc-automation/D1-018.md), [D1-024](questiones/d1-sdlc-automation/D1-024.md), [D1-036](questiones/d1-sdlc-automation/D1-036.md), [D1-040](questiones/d1-sdlc-automation/D1-040.md), [D1-043](questiones/d1-sdlc-automation/D1-043.md), [D1-053](questiones/d1-sdlc-automation/D1-053.md), [D2-040](questiones/d2-configuration-management-iac/D2-040.md)

</details>

<a id="canary-linear"></a>
### Canary vs Linear

Canary — два кроки (X% → почекати → 100%). Linear — рівні кроки через рівні інтервали (X% кожні N хв). Приклади: `LambdaCanary10Percent5Minutes`, `ECSLinear10PercentEvery1Minutes`.

<details><summary>Питання (12)</summary>

[D1-002](questiones/d1-sdlc-automation/D1-002.md), [D1-003](questiones/d1-sdlc-automation/D1-003.md), [D1-017](questiones/d1-sdlc-automation/D1-017.md), [D1-024](questiones/d1-sdlc-automation/D1-024.md), [D1-036](questiones/d1-sdlc-automation/D1-036.md), [D1-041](questiones/d1-sdlc-automation/D1-041.md), [D1-046](questiones/d1-sdlc-automation/D1-046.md), [D1-051](questiones/d1-sdlc-automation/D1-051.md), [D1-054](questiones/d1-sdlc-automation/D1-054.md), [D2-005](questiones/d2-configuration-management-iac/D2-005.md), [D2-048](questiones/d2-configuration-management-iac/D2-048.md), [D3-026](questiones/d3-resilient-cloud-solutions/D3-026.md)

</details>

<a id="cat-compute"></a>
## Compute

<a id="beanstalk"></a>
### AWS Elastic Beanstalk

PaaS. Deployment policies: All at once, Rolling, Rolling with additional batch, Immutable, Traffic splitting; blue/green = нове середовище + swap CNAME. `.ebextensions`: option_settings, commands (до розпакування), container_commands (після, з `leader_only`). Worker environment + `cron.yaml`.

<details><summary>Питання (14)</summary>

[D1-005](questiones/d1-sdlc-automation/D1-005.md), [D1-018](questiones/d1-sdlc-automation/D1-018.md), [D1-019](questiones/d1-sdlc-automation/D1-019.md), [D1-026](questiones/d1-sdlc-automation/D1-026.md), [D1-040](questiones/d1-sdlc-automation/D1-040.md), [D2-035](questiones/d2-configuration-management-iac/D2-035.md), [D2-040](questiones/d2-configuration-management-iac/D2-040.md), [D2-043](questiones/d2-configuration-management-iac/D2-043.md), [D2-044](questiones/d2-configuration-management-iac/D2-044.md), [D2-049](questiones/d2-configuration-management-iac/D2-049.md), [D2-052](questiones/d2-configuration-management-iac/D2-052.md), [D3-040](questiones/d3-resilient-cloud-solutions/D3-040.md), [D3-041](questiones/d3-resilient-cloud-solutions/D3-041.md), [D4-038](questiones/d4-monitoring-logging/D4-038.md)

</details>

<a id="ecs"></a>
### Amazon ECS

Task definitions, services, capacity providers (managed scaling + managed termination protection), deployment circuit breaker, health check grace period, rolling / blue-green (CodeDeploy або native). Логи — awslogs driver.

<details><summary>Питання (25)</summary>

[D1-002](questiones/d1-sdlc-automation/D1-002.md), [D1-003](questiones/d1-sdlc-automation/D1-003.md), [D1-013](questiones/d1-sdlc-automation/D1-013.md), [D1-024](questiones/d1-sdlc-automation/D1-024.md), [D1-036](questiones/d1-sdlc-automation/D1-036.md), [D1-037](questiones/d1-sdlc-automation/D1-037.md), [D1-043](questiones/d1-sdlc-automation/D1-043.md), [D1-051](questiones/d1-sdlc-automation/D1-051.md), [D1-053](questiones/d1-sdlc-automation/D1-053.md), [D1-055](questiones/d1-sdlc-automation/D1-055.md), [D2-024](questiones/d2-configuration-management-iac/D2-024.md), [D2-041](questiones/d2-configuration-management-iac/D2-041.md), [D3-004](questiones/d3-resilient-cloud-solutions/D3-004.md), [D3-007](questiones/d3-resilient-cloud-solutions/D3-007.md), [D3-013](questiones/d3-resilient-cloud-solutions/D3-013.md), [D3-022](questiones/d3-resilient-cloud-solutions/D3-022.md), [D3-034](questiones/d3-resilient-cloud-solutions/D3-034.md), [D3-036](questiones/d3-resilient-cloud-solutions/D3-036.md), [D4-014](questiones/d4-monitoring-logging/D4-014.md), [D4-023](questiones/d4-monitoring-logging/D4-023.md), [D4-030](questiones/d4-monitoring-logging/D4-030.md), [D4-035](questiones/d4-monitoring-logging/D4-035.md), [D5-020](questiones/d5-incident-event-response/D5-020.md), [D6-005](questiones/d6-security-compliance/D6-005.md), [D6-044](questiones/d6-security-compliance/D6-044.md)

</details>

<a id="cat-iac"></a>
## IaC

<a id="sam"></a>
### AWS SAM

Розширення CloudFormation для serverless (`Transform: AWS::Serverless-2016-10-31`). `AutoPublishAlias` + `DeploymentPreference` дає canary/linear через CodeDeploy з PreTraffic/PostTraffic хуками й alarms.

<details><summary>Питання (2)</summary>

[D2-005](questiones/d2-configuration-management-iac/D2-005.md), [D2-051](questiones/d2-configuration-management-iac/D2-051.md)

</details>

<a id="cloudformation"></a>
### AWS CloudFormation

IaC: шаблони → стеки. Change sets (попередній перегляд), stack policies (захист ресурсів від update), DeletionPolicy/UpdateReplacePolicy, drift detection, resource import, Outputs/Export + Fn::ImportValue, custom resources, hooks, modules.

<details><summary>Питання (50)</summary>

[D1-002](questiones/d1-sdlc-automation/D1-002.md), [D1-010](questiones/d1-sdlc-automation/D1-010.md), [D1-024](questiones/d1-sdlc-automation/D1-024.md), [D1-032](questiones/d1-sdlc-automation/D1-032.md), [D1-034](questiones/d1-sdlc-automation/D1-034.md), [D1-040](questiones/d1-sdlc-automation/D1-040.md), [D1-044](questiones/d1-sdlc-automation/D1-044.md), [D1-053](questiones/d1-sdlc-automation/D1-053.md), [D1-055](questiones/d1-sdlc-automation/D1-055.md), [D2-002](questiones/d2-configuration-management-iac/D2-002.md), [D2-005](questiones/d2-configuration-management-iac/D2-005.md), [D2-007](questiones/d2-configuration-management-iac/D2-007.md), [D2-008](questiones/d2-configuration-management-iac/D2-008.md), [D2-009](questiones/d2-configuration-management-iac/D2-009.md), [D2-012](questiones/d2-configuration-management-iac/D2-012.md), [D2-014](questiones/d2-configuration-management-iac/D2-014.md), [D2-015](questiones/d2-configuration-management-iac/D2-015.md), [D2-016](questiones/d2-configuration-management-iac/D2-016.md), [D2-018](questiones/d2-configuration-management-iac/D2-018.md), [D2-019](questiones/d2-configuration-management-iac/D2-019.md), [D2-020](questiones/d2-configuration-management-iac/D2-020.md), [D2-024](questiones/d2-configuration-management-iac/D2-024.md), [D2-026](questiones/d2-configuration-management-iac/D2-026.md), [D2-028](questiones/d2-configuration-management-iac/D2-028.md), [D2-032](questiones/d2-configuration-management-iac/D2-032.md), [D2-033](questiones/d2-configuration-management-iac/D2-033.md), [D2-034](questiones/d2-configuration-management-iac/D2-034.md), [D2-044](questiones/d2-configuration-management-iac/D2-044.md), [D2-045](questiones/d2-configuration-management-iac/D2-045.md), [D2-047](questiones/d2-configuration-management-iac/D2-047.md), [D2-051](questiones/d2-configuration-management-iac/D2-051.md), [D3-014](questiones/d3-resilient-cloud-solutions/D3-014.md), [D3-033](questiones/d3-resilient-cloud-solutions/D3-033.md), [D3-037](questiones/d3-resilient-cloud-solutions/D3-037.md), [D3-039](questiones/d3-resilient-cloud-solutions/D3-039.md), [D4-002](questiones/d4-monitoring-logging/D4-002.md), [D4-021](questiones/d4-monitoring-logging/D4-021.md), [D4-039](questiones/d4-monitoring-logging/D4-039.md), [D5-002](questiones/d5-incident-event-response/D5-002.md), [D5-003](questiones/d5-incident-event-response/D5-003.md), [D5-018](questiones/d5-incident-event-response/D5-018.md), [D5-026](questiones/d5-incident-event-response/D5-026.md), [D5-027](questiones/d5-incident-event-response/D5-027.md), [D5-032](questiones/d5-incident-event-response/D5-032.md), [D6-010](questiones/d6-security-compliance/D6-010.md), [D6-013](questiones/d6-security-compliance/D6-013.md), [D6-015](questiones/d6-security-compliance/D6-015.md), [D6-034](questiones/d6-security-compliance/D6-034.md), [D6-041](questiones/d6-security-compliance/D6-041.md), [D6-048](questiones/d6-security-compliance/D6-048.md)

</details>

<a id="stacksets"></a>
### CloudFormation StackSets

Деплой стека в багато акаунтів/регіонів. Self-managed (свої ролі) або service-managed (Organizations, auto-deployment у нові акаунти OU). Service-managed **не** деплоїть у management-акаунт.

<details><summary>Питання (15)</summary>

[D1-055](questiones/d1-sdlc-automation/D1-055.md), [D2-002](questiones/d2-configuration-management-iac/D2-002.md), [D2-016](questiones/d2-configuration-management-iac/D2-016.md), [D2-019](questiones/d2-configuration-management-iac/D2-019.md), [D2-030](questiones/d2-configuration-management-iac/D2-030.md), [D2-032](questiones/d2-configuration-management-iac/D2-032.md), [D2-033](questiones/d2-configuration-management-iac/D2-033.md), [D2-034](questiones/d2-configuration-management-iac/D2-034.md), [D3-011](questiones/d3-resilient-cloud-solutions/D3-011.md), [D3-039](questiones/d3-resilient-cloud-solutions/D3-039.md), [D4-039](questiones/d4-monitoring-logging/D4-039.md), [D6-010](questiones/d6-security-compliance/D6-010.md), [D6-015](questiones/d6-security-compliance/D6-015.md), [D6-016](questiones/d6-security-compliance/D6-016.md), [D6-041](questiones/d6-security-compliance/D6-041.md)

</details>

<a id="custom-resource"></a>
### Custom resource

Ресурс CloudFormation, який обробляє Lambda/SNS. Обробник **мусить** відправити SUCCESS/FAILED на pre-signed S3 `ResponseURL`, інакше стек висить до 1 год.

<details><summary>Питання (6)</summary>

[D2-014](questiones/d2-configuration-management-iac/D2-014.md), [D2-019](questiones/d2-configuration-management-iac/D2-019.md), [D2-024](questiones/d2-configuration-management-iac/D2-024.md), [D2-034](questiones/d2-configuration-management-iac/D2-034.md), [D2-045](questiones/d2-configuration-management-iac/D2-045.md), [D5-018](questiones/d5-incident-event-response/D5-018.md)

</details>

<a id="stack-policy"></a>
### Stack policy / change set

Stack policy — JSON, що дозволяє/забороняє `Update:Modify/Replace/Delete` для логічних ресурсів. Change set — попередній перегляд змін (видно Replacement: True).

<details><summary>Питання (4)</summary>

[D2-005](questiones/d2-configuration-management-iac/D2-005.md), [D2-009](questiones/d2-configuration-management-iac/D2-009.md), [D2-015](questiones/d2-configuration-management-iac/D2-015.md), [D2-045](questiones/d2-configuration-management-iac/D2-045.md)

</details>

<a id="cfn-hooks"></a>
### CloudFormation Hooks / Guard

Hooks перевіряють ресурси **до** створення/оновлення (FailureMode FAIL/WARN). Guard — DSL для правил політик (policy-as-code).

<details><summary>Питання (2)</summary>

[D2-016](questiones/d2-configuration-management-iac/D2-016.md), [D2-018](questiones/d2-configuration-management-iac/D2-018.md)

</details>

<a id="cdk"></a>
### AWS CDK

IaC на мовах програмування. L1 (Cfn*), L2 (high-level), L3 (patterns). Aspects — обхід дерева конструкцій для перевірок. Модуль assertions для unit-тестів. `cdk bootstrap --trust --cloudformation-execution-policies` для cross-account.

<details><summary>Питання (6)</summary>

[D1-032](questiones/d1-sdlc-automation/D1-032.md), [D2-006](questiones/d2-configuration-management-iac/D2-006.md), [D2-018](questiones/d2-configuration-management-iac/D2-018.md), [D2-020](questiones/d2-configuration-management-iac/D2-020.md), [D2-032](questiones/d2-configuration-management-iac/D2-032.md), [D6-004](questiones/d6-security-compliance/D6-004.md)

</details>

<a id="imagebuilder"></a>
### EC2 Image Builder

Конвеєр побудови AMI / контейнерних образів: recipe + components + тести + distribution (регіони, акаунти, launch permissions, launch template versions, ECR) + розклад.

<details><summary>Питання (4)</summary>

[D1-030](questiones/d1-sdlc-automation/D1-030.md), [D2-017](questiones/d2-configuration-management-iac/D2-017.md), [D2-023](questiones/d2-configuration-management-iac/D2-023.md), [D2-038](questiones/d2-configuration-management-iac/D2-038.md)

</details>

<a id="cat-ops"></a>
## Ops

<a id="ssm"></a>
### AWS Systems Manager

Набір інструментів: Run Command (разові команди), State Manager (associations — бажаний стан), Automation (runbooks), Patch Manager, Maintenance Windows, Inventory, Parameter Store, Session Manager, Distributor, hybrid activations (`mi-` інстанси), DHMC.

<details><summary>Питання (48)</summary>

[D1-004](questiones/d1-sdlc-automation/D1-004.md), [D1-023](questiones/d1-sdlc-automation/D1-023.md), [D1-024](questiones/d1-sdlc-automation/D1-024.md), [D1-031](questiones/d1-sdlc-automation/D1-031.md), [D1-045](questiones/d1-sdlc-automation/D1-045.md), [D2-003](questiones/d2-configuration-management-iac/D2-003.md), [D2-004](questiones/d2-configuration-management-iac/D2-004.md), [D2-008](questiones/d2-configuration-management-iac/D2-008.md), [D2-013](questiones/d2-configuration-management-iac/D2-013.md), [D2-017](questiones/d2-configuration-management-iac/D2-017.md), [D2-023](questiones/d2-configuration-management-iac/D2-023.md), [D2-025](questiones/d2-configuration-management-iac/D2-025.md), [D2-029](questiones/d2-configuration-management-iac/D2-029.md), [D2-031](questiones/d2-configuration-management-iac/D2-031.md), [D2-036](questiones/d2-configuration-management-iac/D2-036.md), [D2-037](questiones/d2-configuration-management-iac/D2-037.md), [D2-038](questiones/d2-configuration-management-iac/D2-038.md), [D2-041](questiones/d2-configuration-management-iac/D2-041.md), [D2-044](questiones/d2-configuration-management-iac/D2-044.md), [D3-045](questiones/d3-resilient-cloud-solutions/D3-045.md), [D4-003](questiones/d4-monitoring-logging/D4-003.md), [D4-008](questiones/d4-monitoring-logging/D4-008.md), [D4-011](questiones/d4-monitoring-logging/D4-011.md), [D4-034](questiones/d4-monitoring-logging/D4-034.md), [D4-036](questiones/d4-monitoring-logging/D4-036.md), [D4-041](questiones/d4-monitoring-logging/D4-041.md), [D5-001](questiones/d5-incident-event-response/D5-001.md), [D5-003](questiones/d5-incident-event-response/D5-003.md), [D5-006](questiones/d5-incident-event-response/D5-006.md), [D5-007](questiones/d5-incident-event-response/D5-007.md), [D5-012](questiones/d5-incident-event-response/D5-012.md), [D5-013](questiones/d5-incident-event-response/D5-013.md), [D5-014](questiones/d5-incident-event-response/D5-014.md), [D5-015](questiones/d5-incident-event-response/D5-015.md), [D5-019](questiones/d5-incident-event-response/D5-019.md), [D5-024](questiones/d5-incident-event-response/D5-024.md), [D5-031](questiones/d5-incident-event-response/D5-031.md), [D6-008](questiones/d6-security-compliance/D6-008.md), [D6-015](questiones/d6-security-compliance/D6-015.md), [D6-016](questiones/d6-security-compliance/D6-016.md), [D6-020](questiones/d6-security-compliance/D6-020.md), [D6-028](questiones/d6-security-compliance/D6-028.md), [D6-033](questiones/d6-security-compliance/D6-033.md), [D6-034](questiones/d6-security-compliance/D6-034.md), [D6-042](questiones/d6-security-compliance/D6-042.md), [D6-047](questiones/d6-security-compliance/D6-047.md), [D6-051](questiones/d6-security-compliance/D6-051.md), [D6-053](questiones/d6-security-compliance/D6-053.md)

</details>

<a id="parameter-store"></a>
### SSM Parameter Store

Зберігання конфігурації/секретів (String, StringList, SecureString з KMS). Standard (4 KB, безкоштовно) vs Advanced (8 KB, policies, cross-account sharing через RAM). Тип CFN-параметра `AWS::SSM::Parameter::Value<...>`.

<details><summary>Питання (10)</summary>

[D1-023](questiones/d1-sdlc-automation/D1-023.md), [D1-024](questiones/d1-sdlc-automation/D1-024.md), [D1-045](questiones/d1-sdlc-automation/D1-045.md), [D2-017](questiones/d2-configuration-management-iac/D2-017.md), [D2-038](questiones/d2-configuration-management-iac/D2-038.md), [D2-044](questiones/d2-configuration-management-iac/D2-044.md), [D4-011](questiones/d4-monitoring-logging/D4-011.md), [D6-033](questiones/d6-security-compliance/D6-033.md), [D6-047](questiones/d6-security-compliance/D6-047.md), [D6-053](questiones/d6-security-compliance/D6-053.md)

</details>

<a id="patch-manager"></a>
### Patch Manager

Patch baselines (правила схвалення, джерела-репозиторії), patch groups (тег `Patch Group`, один baseline на групу), `AWS-RunPatchBaseline` (Scan/Install).

<details><summary>Питання (5)</summary>

[D2-008](questiones/d2-configuration-management-iac/D2-008.md), [D2-031](questiones/d2-configuration-management-iac/D2-031.md), [D2-036](questiones/d2-configuration-management-iac/D2-036.md), [D5-014](questiones/d5-incident-event-response/D5-014.md), [D6-047](questiones/d6-security-compliance/D6-047.md)

</details>

<a id="opsworks"></a>
### AWS OpsWorks (legacy)

Chef/Puppet керування. Lifecycle events: Setup, Configure (на всіх інстансах при зміні складу), Deploy, Undeploy, Shutdown. **Закритий у 2024** — у нових питаннях майже не буває.

<details><summary>Питання (4)</summary>

[D2-042](questiones/d2-configuration-management-iac/D2-042.md), [D2-043](questiones/d2-configuration-management-iac/D2-043.md), [D5-025](questiones/d5-incident-event-response/D5-025.md), [D6-047](questiones/d6-security-compliance/D6-047.md)

</details>

<a id="cat-governance"></a>
## Governance

<a id="service-catalog"></a>
### AWS Service Catalog

Портфелі схвалених продуктів (CloudFormation) для self-service; launch constraints (роль), template constraints, tag options. Основа Account Factory у Control Tower.

<details><summary>Питання (7)</summary>

[D2-001](questiones/d2-configuration-management-iac/D2-001.md), [D2-026](questiones/d2-configuration-management-iac/D2-026.md), [D2-030](questiones/d2-configuration-management-iac/D2-030.md), [D2-032](questiones/d2-configuration-management-iac/D2-032.md), [D4-036](questiones/d4-monitoring-logging/D4-036.md), [D6-048](questiones/d6-security-compliance/D6-048.md), [D6-050](questiones/d6-security-compliance/D6-050.md)

</details>

<a id="control-tower"></a>
### AWS Control Tower

Landing zone поверх Organizations: Account Factory, controls (guardrails: preventive = SCP, detective = Config, proactive = CFN hooks), drift, AWSControlTowerExecution роль, Account Factory Customization (blueprints).

<details><summary>Питання (8)</summary>

[D2-001](questiones/d2-configuration-management-iac/D2-001.md), [D2-010](questiones/d2-configuration-management-iac/D2-010.md), [D2-021](questiones/d2-configuration-management-iac/D2-021.md), [D2-030](questiones/d2-configuration-management-iac/D2-030.md), [D2-032](questiones/d2-configuration-management-iac/D2-032.md), [D2-033](questiones/d2-configuration-management-iac/D2-033.md), [D2-034](questiones/d2-configuration-management-iac/D2-034.md), [D6-029](questiones/d6-security-compliance/D6-029.md)

</details>

<a id="organizations"></a>
### AWS Organizations

Керування акаунтами: OU, SCP/RCP, consolidated billing, delegated administrator, trusted access. SCP не діють на management-акаунт.

<details><summary>Питання (41)</summary>

[D2-001](questiones/d2-configuration-management-iac/D2-001.md), [D2-002](questiones/d2-configuration-management-iac/D2-002.md), [D2-010](questiones/d2-configuration-management-iac/D2-010.md), [D2-011](questiones/d2-configuration-management-iac/D2-011.md), [D2-016](questiones/d2-configuration-management-iac/D2-016.md), [D2-021](questiones/d2-configuration-management-iac/D2-021.md), [D2-023](questiones/d2-configuration-management-iac/D2-023.md), [D2-030](questiones/d2-configuration-management-iac/D2-030.md), [D2-032](questiones/d2-configuration-management-iac/D2-032.md), [D2-033](questiones/d2-configuration-management-iac/D2-033.md), [D2-038](questiones/d2-configuration-management-iac/D2-038.md), [D3-005](questiones/d3-resilient-cloud-solutions/D3-005.md), [D3-011](questiones/d3-resilient-cloud-solutions/D3-011.md), [D3-039](questiones/d3-resilient-cloud-solutions/D3-039.md), [D4-006](questiones/d4-monitoring-logging/D4-006.md), [D4-010](questiones/d4-monitoring-logging/D4-010.md), [D4-021](questiones/d4-monitoring-logging/D4-021.md), [D4-024](questiones/d4-monitoring-logging/D4-024.md), [D4-028](questiones/d4-monitoring-logging/D4-028.md), [D4-033](questiones/d4-monitoring-logging/D4-033.md), [D4-039](questiones/d4-monitoring-logging/D4-039.md), [D4-042](questiones/d4-monitoring-logging/D4-042.md), [D5-009](questiones/d5-incident-event-response/D5-009.md), [D6-001](questiones/d6-security-compliance/D6-001.md), [D6-004](questiones/d6-security-compliance/D6-004.md), [D6-007](questiones/d6-security-compliance/D6-007.md), [D6-009](questiones/d6-security-compliance/D6-009.md), [D6-010](questiones/d6-security-compliance/D6-010.md), [D6-011](questiones/d6-security-compliance/D6-011.md), [D6-015](questiones/d6-security-compliance/D6-015.md), [D6-016](questiones/d6-security-compliance/D6-016.md), [D6-018](questiones/d6-security-compliance/D6-018.md), [D6-020](questiones/d6-security-compliance/D6-020.md), [D6-026](questiones/d6-security-compliance/D6-026.md), [D6-027](questiones/d6-security-compliance/D6-027.md), [D6-029](questiones/d6-security-compliance/D6-029.md), [D6-030](questiones/d6-security-compliance/D6-030.md), [D6-035](questiones/d6-security-compliance/D6-035.md), [D6-036](questiones/d6-security-compliance/D6-036.md), [D6-038](questiones/d6-security-compliance/D6-038.md), [D6-041](questiones/d6-security-compliance/D6-041.md)

</details>

<a id="config"></a>
### AWS Config

Запис конфігурацій і комплаєнс: managed/custom rules (тригер — зміна конфігурації або періодично), auto-remediation через SSM Automation, conformance packs, aggregators. Детективний контроль.

<details><summary>Питання (33)</summary>

[D2-001](questiones/d2-configuration-management-iac/D2-001.md), [D2-007](questiones/d2-configuration-management-iac/D2-007.md), [D2-008](questiones/d2-configuration-management-iac/D2-008.md), [D2-013](questiones/d2-configuration-management-iac/D2-013.md), [D2-016](questiones/d2-configuration-management-iac/D2-016.md), [D2-021](questiones/d2-configuration-management-iac/D2-021.md), [D2-027](questiones/d2-configuration-management-iac/D2-027.md), [D2-037](questiones/d2-configuration-management-iac/D2-037.md), [D3-026](questiones/d3-resilient-cloud-solutions/D3-026.md), [D3-039](questiones/d3-resilient-cloud-solutions/D3-039.md), [D4-008](questiones/d4-monitoring-logging/D4-008.md), [D4-021](questiones/d4-monitoring-logging/D4-021.md), [D4-022](questiones/d4-monitoring-logging/D4-022.md), [D4-036](questiones/d4-monitoring-logging/D4-036.md), [D4-037](questiones/d4-monitoring-logging/D4-037.md), [D4-039](questiones/d4-monitoring-logging/D4-039.md), [D4-040](questiones/d4-monitoring-logging/D4-040.md), [D5-024](questiones/d5-incident-event-response/D5-024.md), [D5-031](questiones/d5-incident-event-response/D5-031.md), [D6-011](questiones/d6-security-compliance/D6-011.md), [D6-015](questiones/d6-security-compliance/D6-015.md), [D6-020](questiones/d6-security-compliance/D6-020.md), [D6-028](questiones/d6-security-compliance/D6-028.md), [D6-029](questiones/d6-security-compliance/D6-029.md), [D6-031](questiones/d6-security-compliance/D6-031.md), [D6-034](questiones/d6-security-compliance/D6-034.md), [D6-038](questiones/d6-security-compliance/D6-038.md), [D6-039](questiones/d6-security-compliance/D6-039.md), [D6-041](questiones/d6-security-compliance/D6-041.md), [D6-042](questiones/d6-security-compliance/D6-042.md), [D6-048](questiones/d6-security-compliance/D6-048.md), [D6-049](questiones/d6-security-compliance/D6-049.md), [D6-050](questiones/d6-security-compliance/D6-050.md)

</details>

<a id="license-manager"></a>
### AWS License Manager

Облік ліцензій (vCPU, cores, sockets, instances), hard/soft limits, асоціація з AMI, cross-account через Organizations.

<details><summary>Питання (1)</summary>

[D2-027](questiones/d2-configuration-management-iac/D2-027.md)

</details>

<a id="trusted-advisor"></a>
### AWS Trusted Advisor

Перевірки cost, security, fault tolerance, performance, service limits; події в EventBridge.

<details><summary>Питання (3)</summary>

[D4-027](questiones/d4-monitoring-logging/D4-027.md), [D5-019](questiones/d5-incident-event-response/D5-019.md), [D6-051](questiones/d6-security-compliance/D6-051.md)

</details>

<a id="cat-resilience"></a>
## Resilience

<a id="asg"></a>
### EC2 Auto Scaling

Target tracking, step, simple, scheduled, predictive scaling. Health checks: EC2 (за замовчуванням) / ELB. Grace period, warm pools, lifecycle hooks (Pending:Wait, Terminating:Wait), Standby, instance refresh, mixed instances policy, scale-in protection.

<details><summary>Питання (51)</summary>

[D1-001](questiones/d1-sdlc-automation/D1-001.md), [D1-005](questiones/d1-sdlc-automation/D1-005.md), [D1-006](questiones/d1-sdlc-automation/D1-006.md), [D1-013](questiones/d1-sdlc-automation/D1-013.md), [D1-018](questiones/d1-sdlc-automation/D1-018.md), [D1-029](questiones/d1-sdlc-automation/D1-029.md), [D1-056](questiones/d1-sdlc-automation/D1-056.md), [D2-008](questiones/d2-configuration-management-iac/D2-008.md), [D2-017](questiones/d2-configuration-management-iac/D2-017.md), [D2-024](questiones/d2-configuration-management-iac/D2-024.md), [D2-031](questiones/d2-configuration-management-iac/D2-031.md), [D2-040](questiones/d2-configuration-management-iac/D2-040.md), [D2-042](questiones/d2-configuration-management-iac/D2-042.md), [D3-004](questiones/d3-resilient-cloud-solutions/D3-004.md), [D3-007](questiones/d3-resilient-cloud-solutions/D3-007.md), [D3-008](questiones/d3-resilient-cloud-solutions/D3-008.md), [D3-009](questiones/d3-resilient-cloud-solutions/D3-009.md), [D3-010](questiones/d3-resilient-cloud-solutions/D3-010.md), [D3-012](questiones/d3-resilient-cloud-solutions/D3-012.md), [D3-015](questiones/d3-resilient-cloud-solutions/D3-015.md), [D3-019](questiones/d3-resilient-cloud-solutions/D3-019.md), [D3-020](questiones/d3-resilient-cloud-solutions/D3-020.md), [D3-022](questiones/d3-resilient-cloud-solutions/D3-022.md), [D3-023](questiones/d3-resilient-cloud-solutions/D3-023.md), [D3-026](questiones/d3-resilient-cloud-solutions/D3-026.md), [D3-027](questiones/d3-resilient-cloud-solutions/D3-027.md), [D3-029](questiones/d3-resilient-cloud-solutions/D3-029.md), [D3-031](questiones/d3-resilient-cloud-solutions/D3-031.md), [D3-032](questiones/d3-resilient-cloud-solutions/D3-032.md), [D3-037](questiones/d3-resilient-cloud-solutions/D3-037.md), [D3-040](questiones/d3-resilient-cloud-solutions/D3-040.md), [D3-041](questiones/d3-resilient-cloud-solutions/D3-041.md), [D3-043](questiones/d3-resilient-cloud-solutions/D3-043.md), [D3-044](questiones/d3-resilient-cloud-solutions/D3-044.md), [D3-045](questiones/d3-resilient-cloud-solutions/D3-045.md), [D4-001](questiones/d4-monitoring-logging/D4-001.md), [D4-002](questiones/d4-monitoring-logging/D4-002.md), [D4-003](questiones/d4-monitoring-logging/D4-003.md), [D4-011](questiones/d4-monitoring-logging/D4-011.md), [D4-017](questiones/d4-monitoring-logging/D4-017.md), [D4-027](questiones/d4-monitoring-logging/D4-027.md), [D4-034](questiones/d4-monitoring-logging/D4-034.md), [D5-004](questiones/d5-incident-event-response/D5-004.md), [D5-014](questiones/d5-incident-event-response/D5-014.md), [D5-021](questiones/d5-incident-event-response/D5-021.md), [D5-023](questiones/d5-incident-event-response/D5-023.md), [D5-026](questiones/d5-incident-event-response/D5-026.md), [D5-027](questiones/d5-incident-event-response/D5-027.md), [D5-033](questiones/d5-incident-event-response/D5-033.md), [D5-034](questiones/d5-incident-event-response/D5-034.md), [D6-046](questiones/d6-security-compliance/D6-046.md)

</details>

<a id="lifecycle-hook"></a>
### ASG lifecycle hooks

Пауза перед InService або Terminated (до 2 год за замовчуванням таймаут 1 год, можна heartbeat). Події в EventBridge. Завершення — `CompleteLifecycleAction`.

<details><summary>Питання (9)</summary>

[D1-023](questiones/d1-sdlc-automation/D1-023.md), [D2-042](questiones/d2-configuration-management-iac/D2-042.md), [D3-019](questiones/d3-resilient-cloud-solutions/D3-019.md), [D3-032](questiones/d3-resilient-cloud-solutions/D3-032.md), [D4-003](questiones/d4-monitoring-logging/D4-003.md), [D5-007](questiones/d5-incident-event-response/D5-007.md), [D5-014](questiones/d5-incident-event-response/D5-014.md), [D5-021](questiones/d5-incident-event-response/D5-021.md), [D6-047](questiones/d6-security-compliance/D6-047.md)

</details>

<a id="warm-pool"></a>
### Warm pool

Пул заздалегідь ініціалізованих інстансів (Stopped/Running/Hibernated) для швидкого scale-out.

<details><summary>Питання (1)</summary>

[D3-019](questiones/d3-resilient-cloud-solutions/D3-019.md)

</details>

<a id="alb"></a>
### Application Load Balancer

L7: path/host rules, weighted target groups, cookie stickiness, WebSocket, health checks на HTTP-код, access logs (на рівні LB), cross-zone (вкл. за замовчуванням).

<details><summary>Питання (31)</summary>

[D1-001](questiones/d1-sdlc-automation/D1-001.md), [D1-004](questiones/d1-sdlc-automation/D1-004.md), [D1-006](questiones/d1-sdlc-automation/D1-006.md), [D1-018](questiones/d1-sdlc-automation/D1-018.md), [D1-025](questiones/d1-sdlc-automation/D1-025.md), [D1-031](questiones/d1-sdlc-automation/D1-031.md), [D1-036](questiones/d1-sdlc-automation/D1-036.md), [D1-050](questiones/d1-sdlc-automation/D1-050.md), [D1-058](questiones/d1-sdlc-automation/D1-058.md), [D2-039](questiones/d2-configuration-management-iac/D2-039.md), [D2-040](questiones/d2-configuration-management-iac/D2-040.md), [D2-049](questiones/d2-configuration-management-iac/D2-049.md), [D3-008](questiones/d3-resilient-cloud-solutions/D3-008.md), [D3-009](questiones/d3-resilient-cloud-solutions/D3-009.md), [D3-012](questiones/d3-resilient-cloud-solutions/D3-012.md), [D3-016](questiones/d3-resilient-cloud-solutions/D3-016.md), [D3-019](questiones/d3-resilient-cloud-solutions/D3-019.md), [D3-021](questiones/d3-resilient-cloud-solutions/D3-021.md), [D3-022](questiones/d3-resilient-cloud-solutions/D3-022.md), [D3-026](questiones/d3-resilient-cloud-solutions/D3-026.md), [D3-029](questiones/d3-resilient-cloud-solutions/D3-029.md), [D3-030](questiones/d3-resilient-cloud-solutions/D3-030.md), [D3-035](questiones/d3-resilient-cloud-solutions/D3-035.md), [D3-040](questiones/d3-resilient-cloud-solutions/D3-040.md), [D3-041](questiones/d3-resilient-cloud-solutions/D3-041.md), [D3-044](questiones/d3-resilient-cloud-solutions/D3-044.md), [D4-003](questiones/d4-monitoring-logging/D4-003.md), [D4-014](questiones/d4-monitoring-logging/D4-014.md), [D5-020](questiones/d5-incident-event-response/D5-020.md), [D5-021](questiones/d5-incident-event-response/D5-021.md), [D6-034](questiones/d6-security-compliance/D6-034.md)

</details>

<a id="nlb"></a>
### Network Load Balancer

L4 TCP/UDP/TLS, статичні IP, дуже низька латентність, source-IP stickiness.

<details><summary>Питання (4)</summary>

[D3-021](questiones/d3-resilient-cloud-solutions/D3-021.md), [D3-030](questiones/d3-resilient-cloud-solutions/D3-030.md), [D3-035](questiones/d3-resilient-cloud-solutions/D3-035.md), [D3-036](questiones/d3-resilient-cloud-solutions/D3-036.md)

</details>

<a id="route53"></a>
### Amazon Route 53

DNS. Routing: simple, weighted (вага 0 = лише при відмові інших), latency, failover, geolocation, geoproximity, multivalue. Health checks, alias records.

<details><summary>Питання (13)</summary>

[D1-001](questiones/d1-sdlc-automation/D1-001.md), [D1-025](questiones/d1-sdlc-automation/D1-025.md), [D3-008](questiones/d3-resilient-cloud-solutions/D3-008.md), [D3-017](questiones/d3-resilient-cloud-solutions/D3-017.md), [D3-021](questiones/d3-resilient-cloud-solutions/D3-021.md), [D3-024](questiones/d3-resilient-cloud-solutions/D3-024.md), [D3-029](questiones/d3-resilient-cloud-solutions/D3-029.md), [D3-030](questiones/d3-resilient-cloud-solutions/D3-030.md), [D3-035](questiones/d3-resilient-cloud-solutions/D3-035.md), [D3-036](questiones/d3-resilient-cloud-solutions/D3-036.md), [D3-040](questiones/d3-resilient-cloud-solutions/D3-040.md), [D3-041](questiones/d3-resilient-cloud-solutions/D3-041.md), [D6-040](questiones/d6-security-compliance/D6-040.md)

</details>

<a id="global-accelerator"></a>
### AWS Global Accelerator

Anycast статичні IP, трафік через мережу AWS до найближчого здорового регіону; для TCP/UDP і не-кешованого трафіку; швидкий failover без DNS TTL.

<details><summary>Питання (1)</summary>

[D3-030](questiones/d3-resilient-cloud-solutions/D3-030.md)

</details>

<a id="cloudfront"></a>
### Amazon CloudFront

CDN. Origin groups (failover), Origin Shield (додатковий шар кешу), OAC для S3, Lambda@Edge/Functions.

<details><summary>Питання (9)</summary>

[D1-007](questiones/d1-sdlc-automation/D1-007.md), [D2-005](questiones/d2-configuration-management-iac/D2-005.md), [D3-017](questiones/d3-resilient-cloud-solutions/D3-017.md), [D3-027](questiones/d3-resilient-cloud-solutions/D3-027.md), [D3-029](questiones/d3-resilient-cloud-solutions/D3-029.md), [D3-030](questiones/d3-resilient-cloud-solutions/D3-030.md), [D3-044](questiones/d3-resilient-cloud-solutions/D3-044.md), [D4-027](questiones/d4-monitoring-logging/D4-027.md), [D6-045](questiones/d6-security-compliance/D6-045.md)

</details>

<a id="arc"></a>
### Route 53 ARC / zonal shift

Zonal shift — тимчасово відвести трафік від AZ (ALB/NLB) з expiration. Zonal autoshift — AWS робить це сам при своїх інцидентах. Routing controls — ручні перемикачі failover.

<details><summary>Питання (2)</summary>

[D3-012](questiones/d3-resilient-cloud-solutions/D3-012.md), [D3-016](questiones/d3-resilient-cloud-solutions/D3-016.md)

</details>

<a id="aurora-global"></a>
### Aurora Global Database

Реплікація кластера в до 5 (тепер до 10) secondary регіонів, лаг < 1 с. Switchover (без втрати даних) vs failover (allow data loss). Global writer endpoint. Write forwarding.

<details><summary>Питання (6)</summary>

[D3-006](questiones/d3-resilient-cloud-solutions/D3-006.md), [D3-022](questiones/d3-resilient-cloud-solutions/D3-022.md), [D3-025](questiones/d3-resilient-cloud-solutions/D3-025.md), [D3-027](questiones/d3-resilient-cloud-solutions/D3-027.md), [D3-034](questiones/d3-resilient-cloud-solutions/D3-034.md), [D3-038](questiones/d3-resilient-cloud-solutions/D3-038.md)

</details>

<a id="dynamodb-global"></a>
### DynamoDB Global Tables

Multi-active реплікація таблиці між регіонами; кожен регіон пише локально.

<details><summary>Питання (4)</summary>

[D3-024](questiones/d3-resilient-cloud-solutions/D3-024.md), [D3-036](questiones/d3-resilient-cloud-solutions/D3-036.md), [D3-038](questiones/d3-resilient-cloud-solutions/D3-038.md), [D6-024](questiones/d6-security-compliance/D6-024.md)

</details>

<a id="dax"></a>
### DynamoDB Accelerator (DAX)

In-memory кеш перед DynamoDB (мікросекунди), сумісний API.

<details><summary>Питання (2)</summary>

[D3-020](questiones/d3-resilient-cloud-solutions/D3-020.md), [D3-044](questiones/d3-resilient-cloud-solutions/D3-044.md)

</details>

<a id="s3-replication"></a>
### S3 Replication (CRR/SRR, RTC, Batch)

Потребує versioning. Реплікує лише нові об'єкти; існуючі/FAILED — S3 Batch Replication. RTC — SLA 99.99% за 15 хв. Двостороння реплікація + replica modification sync.

<details><summary>Питання (11)</summary>

[D1-012](questiones/d1-sdlc-automation/D1-012.md), [D1-037](questiones/d1-sdlc-automation/D1-037.md), [D3-001](questiones/d3-resilient-cloud-solutions/D3-001.md), [D3-002](questiones/d3-resilient-cloud-solutions/D3-002.md), [D3-003](questiones/d3-resilient-cloud-solutions/D3-003.md), [D3-017](questiones/d3-resilient-cloud-solutions/D3-017.md), [D3-018](questiones/d3-resilient-cloud-solutions/D3-018.md), [D3-033](questiones/d3-resilient-cloud-solutions/D3-033.md), [D3-036](questiones/d3-resilient-cloud-solutions/D3-036.md), [D3-042](questiones/d3-resilient-cloud-solutions/D3-042.md), [D6-013](questiones/d6-security-compliance/D6-013.md)

</details>

<a id="mrap"></a>
### S3 Multi-Region Access Point

Глобальний endpoint над бакетами в кількох регіонах; active-active або active-passive (routing states, `SubmitMultiRegionAccessPointRoutes`).

<details><summary>Питання (2)</summary>

[D3-003](questiones/d3-resilient-cloud-solutions/D3-003.md), [D3-036](questiones/d3-resilient-cloud-solutions/D3-036.md)

</details>

<a id="fsx-ontap"></a>
### FSx for NetApp ONTAP

Керований ONTAP: NFS + SMB + iSCSI, SSD tier, SnapMirror (реплікація між регіонами/з on-prem), FlexCache.

<details><summary>Питання (4)</summary>

[D3-001](questiones/d3-resilient-cloud-solutions/D3-001.md), [D3-018](questiones/d3-resilient-cloud-solutions/D3-018.md), [D3-023](questiones/d3-resilient-cloud-solutions/D3-023.md), [D3-033](questiones/d3-resilient-cloud-solutions/D3-033.md)

</details>

<a id="efs"></a>
### Amazon EFS

Керований NFS (лише Linux). Multi-AZ, EFS Replication в інший регіон, access points, file system policy.

<details><summary>Питання (8)</summary>

[D1-014](questiones/d1-sdlc-automation/D1-014.md), [D1-020](questiones/d1-sdlc-automation/D1-020.md), [D3-001](questiones/d3-resilient-cloud-solutions/D3-001.md), [D3-005](questiones/d3-resilient-cloud-solutions/D3-005.md), [D3-018](questiones/d3-resilient-cloud-solutions/D3-018.md), [D3-023](questiones/d3-resilient-cloud-solutions/D3-023.md), [D3-035](questiones/d3-resilient-cloud-solutions/D3-035.md), [D3-045](questiones/d3-resilient-cloud-solutions/D3-045.md)

</details>

<a id="drs"></a>
### AWS Elastic Disaster Recovery

Безперервна блочна реплікація серверів у staging area іншого регіону; RPO секунди, RTO хвилини; drill instances для тестів.

<details><summary>Питання (1)</summary>

[D3-028](questiones/d3-resilient-cloud-solutions/D3-028.md)

</details>

<a id="dr-strategies"></a>
### DR стратегії

Backup&Restore (RPO/RTO години, дешево) → Pilot Light (ядро/дані реплікуються, compute вимкнено) → Warm Standby (зменшена працююча копія) → Multi-site active/active (≈0, дорого).

<details><summary>Питання (3)</summary>

[D3-001](questiones/d3-resilient-cloud-solutions/D3-001.md), [D3-008](questiones/d3-resilient-cloud-solutions/D3-008.md), [D3-035](questiones/d3-resilient-cloud-solutions/D3-035.md)

</details>

<a id="backup"></a>
### AWS Backup

Централізовані плани бекапів, cross-region/cross-account copy, Vault Lock (governance / compliance mode з ChangeableForDays).

<details><summary>Питання (5)</summary>

[D3-001](questiones/d3-resilient-cloud-solutions/D3-001.md), [D3-028](questiones/d3-resilient-cloud-solutions/D3-028.md), [D3-033](questiones/d3-resilient-cloud-solutions/D3-033.md), [D4-037](questiones/d4-monitoring-logging/D4-037.md), [D6-018](questiones/d6-security-compliance/D6-018.md)

</details>

<a id="fis"></a>
### AWS Fault Injection Service

Chaos engineering: експерименти з діями (failover Aurora, network latency, stop instances), stop conditions = CloudWatch alarms.

<details><summary>Питання (2)</summary>

[D3-014](questiones/d3-resilient-cloud-solutions/D3-014.md), [D3-034](questiones/d3-resilient-cloud-solutions/D3-034.md)

</details>

<a id="resilience-hub"></a>
### AWS Resilience Hub

Оцінка застосунку на відповідність resiliency policy (RTO/RPO): статус PolicyMet / PolicyBreached, рекомендації, інтеграція з CI/CD.

<details><summary>Питання (1)</summary>

[D3-014](questiones/d3-resilient-cloud-solutions/D3-014.md)

</details>

<a id="lambda-concurrency"></a>
### Lambda concurrency

Reserved concurrency — резерв і **ліміт** для функції. Provisioned concurrency — **прогріті** середовища (немає cold start), на version/alias, можна масштабувати Application Auto Scaling.

<details><summary>Питання (4)</summary>

[D1-031](questiones/d1-sdlc-automation/D1-031.md), [D2-032](questiones/d2-configuration-management-iac/D2-032.md), [D3-020](questiones/d3-resilient-cloud-solutions/D3-020.md), [D3-027](questiones/d3-resilient-cloud-solutions/D3-027.md)

</details>

<a id="sqs"></a>
### Amazon SQS

Черги: standard / FIFO. Повідомлення до 256 KB (більше — S3 + посилання). Метрики ApproximateNumberOfMessagesVisible, ApproximateAgeOfOldestMessage. Масштабування за backlog per instance.

<details><summary>Питання (11)</summary>

[D2-052](questiones/d2-configuration-management-iac/D2-052.md), [D3-002](questiones/d3-resilient-cloud-solutions/D3-002.md), [D3-007](questiones/d3-resilient-cloud-solutions/D3-007.md), [D3-031](questiones/d3-resilient-cloud-solutions/D3-031.md), [D4-001](questiones/d4-monitoring-logging/D4-001.md), [D4-004](questiones/d4-monitoring-logging/D4-004.md), [D4-006](questiones/d4-monitoring-logging/D4-006.md), [D4-039](questiones/d4-monitoring-logging/D4-039.md), [D5-005](questiones/d5-incident-event-response/D5-005.md), [D5-010](questiones/d5-incident-event-response/D5-010.md), [D5-013](questiones/d5-incident-event-response/D5-013.md)

</details>

<a id="step-functions"></a>
### AWS Step Functions

Оркестрація: Standard (до 1 року, аудит історії) / Express (до 5 хв, sync/async). Retry/Catch, Choice, Parallel, Map (Distributed Map з ToleratedFailurePercentage, ResultWriter), `.waitForTaskToken`.

<details><summary>Питання (18)</summary>

[D1-003](questiones/d1-sdlc-automation/D1-003.md), [D1-008](questiones/d1-sdlc-automation/D1-008.md), [D1-024](questiones/d1-sdlc-automation/D1-024.md), [D1-026](questiones/d1-sdlc-automation/D1-026.md), [D1-051](questiones/d1-sdlc-automation/D1-051.md), [D1-057](questiones/d1-sdlc-automation/D1-057.md), [D2-001](questiones/d2-configuration-management-iac/D2-001.md), [D2-022](questiones/d2-configuration-management-iac/D2-022.md), [D2-029](questiones/d2-configuration-management-iac/D2-029.md), [D2-050](questiones/d2-configuration-management-iac/D2-050.md), [D4-007](questiones/d4-monitoring-logging/D4-007.md), [D4-017](questiones/d4-monitoring-logging/D4-017.md), [D5-010](questiones/d5-incident-event-response/D5-010.md), [D5-016](questiones/d5-incident-event-response/D5-016.md), [D5-031](questiones/d5-incident-event-response/D5-031.md), [D6-013](questiones/d6-security-compliance/D6-013.md), [D6-046](questiones/d6-security-compliance/D6-046.md), [D6-053](questiones/d6-security-compliance/D6-053.md)

</details>

<a id="kinesis"></a>
### Amazon Kinesis Data Streams / KCL

Шарди; KCL — один worker на шард, координація через DynamoDB, метрика MillisBehindLatest. Retention 24 год за замовчуванням, до 365 днів.

<details><summary>Питання (3)</summary>

[D4-010](questiones/d4-monitoring-logging/D4-010.md), [D4-042](questiones/d4-monitoring-logging/D4-042.md), [D5-034](questiones/d5-incident-event-response/D5-034.md)

</details>

<a id="eks-scaling"></a>
### EKS scaling (HPA/VPA/CA/Karpenter)

HPA — кількість подів за метриками (потребує requests і Metrics Server). VPA — розмір requests. Cluster Autoscaler — ноди для Pending подів (через ASG). Karpenter — швидкий провізінг нод без node groups і консолідація.

<details><summary>Питання (4)</summary>

[D2-039](questiones/d2-configuration-management-iac/D2-039.md), [D3-010](questiones/d3-resilient-cloud-solutions/D3-010.md), [D3-015](questiones/d3-resilient-cloud-solutions/D3-015.md), [D4-018](questiones/d4-monitoring-logging/D4-018.md)

</details>

<a id="cat-monitoring"></a>
## Monitoring

<a id="cloudwatch-alarms"></a>
### CloudWatch alarms

Метрика + статистика (Average/Max/Sum/p99) + period + threshold. Composite alarms (AND/OR, actions suppressor). Дії: SNS, ASG, EC2 (stop/terminate/reboot/recover), SSM OpsItem.

<details><summary>Питання (32)</summary>

[D1-003](questiones/d1-sdlc-automation/D1-003.md), [D1-026](questiones/d1-sdlc-automation/D1-026.md), [D1-036](questiones/d1-sdlc-automation/D1-036.md), [D1-050](questiones/d1-sdlc-automation/D1-050.md), [D2-005](questiones/d2-configuration-management-iac/D2-005.md), [D2-007](questiones/d2-configuration-management-iac/D2-007.md), [D2-048](questiones/d2-configuration-management-iac/D2-048.md), [D3-013](questiones/d3-resilient-cloud-solutions/D3-013.md), [D3-026](questiones/d3-resilient-cloud-solutions/D3-026.md), [D3-032](questiones/d3-resilient-cloud-solutions/D3-032.md), [D3-034](questiones/d3-resilient-cloud-solutions/D3-034.md), [D4-001](questiones/d4-monitoring-logging/D4-001.md), [D4-002](questiones/d4-monitoring-logging/D4-002.md), [D4-009](questiones/d4-monitoring-logging/D4-009.md), [D4-010](questiones/d4-monitoring-logging/D4-010.md), [D4-015](questiones/d4-monitoring-logging/D4-015.md), [D4-016](questiones/d4-monitoring-logging/D4-016.md), [D4-017](questiones/d4-monitoring-logging/D4-017.md), [D4-018](questiones/d4-monitoring-logging/D4-018.md), [D4-024](questiones/d4-monitoring-logging/D4-024.md), [D4-027](questiones/d4-monitoring-logging/D4-027.md), [D4-038](questiones/d4-monitoring-logging/D4-038.md), [D5-004](questiones/d5-incident-event-response/D5-004.md), [D5-006](questiones/d5-incident-event-response/D5-006.md), [D5-013](questiones/d5-incident-event-response/D5-013.md), [D5-019](questiones/d5-incident-event-response/D5-019.md), [D5-024](questiones/d5-incident-event-response/D5-024.md), [D5-028](questiones/d5-incident-event-response/D5-028.md), [D5-033](questiones/d5-incident-event-response/D5-033.md), [D6-028](questiones/d6-security-compliance/D6-028.md), [D6-038](questiones/d6-security-compliance/D6-038.md), [D6-051](questiones/d6-security-compliance/D6-051.md)

</details>

<a id="metric-filter"></a>
### CloudWatch Logs metric filter

Перетворює логи в метрику (кількість збігів/значення). Сповіщення — лише через alarm на цій метриці.

<details><summary>Питання (10)</summary>

[D3-013](questiones/d3-resilient-cloud-solutions/D3-013.md), [D4-002](questiones/d4-monitoring-logging/D4-002.md), [D4-005](questiones/d4-monitoring-logging/D4-005.md), [D4-010](questiones/d4-monitoring-logging/D4-010.md), [D4-016](questiones/d4-monitoring-logging/D4-016.md), [D4-017](questiones/d4-monitoring-logging/D4-017.md), [D4-018](questiones/d4-monitoring-logging/D4-018.md), [D4-033](questiones/d4-monitoring-logging/D4-033.md), [D4-038](questiones/d4-monitoring-logging/D4-038.md), [D6-038](questiones/d6-security-compliance/D6-038.md)

</details>

<a id="subscription-filter"></a>
### Subscription filter / log destination

Потокова доставка логів у Lambda, Kinesis, Firehose, OpenSearch; cross-account через destination.

<details><summary>Питання (6)</summary>

[D2-007](questiones/d2-configuration-management-iac/D2-007.md), [D4-002](questiones/d4-monitoring-logging/D4-002.md), [D4-013](questiones/d4-monitoring-logging/D4-013.md), [D4-017](questiones/d4-monitoring-logging/D4-017.md), [D4-034](questiones/d4-monitoring-logging/D4-034.md), [D4-042](questiones/d4-monitoring-logging/D4-042.md)

</details>

<a id="logs-insights"></a>
### CloudWatch Logs Insights

Мова запитів по логах, візуалізація (bar/line/pie), додавання на дашборд.

<details><summary>Питання (7)</summary>

[D4-002](questiones/d4-monitoring-logging/D4-002.md), [D4-019](questiones/d4-monitoring-logging/D4-019.md), [D4-023](questiones/d4-monitoring-logging/D4-023.md), [D4-027](questiones/d4-monitoring-logging/D4-027.md), [D4-029](questiones/d4-monitoring-logging/D4-029.md), [D4-032](questiones/d4-monitoring-logging/D4-032.md), [D5-007](questiones/d5-incident-event-response/D5-007.md)

</details>

<a id="contributor-insights"></a>
### Contributor Insights

Правила, що рахують «топ-N» контриб'юторів у логах (IP, user, instance). Функція INSIGHT_RULE_METRIC для alarms.

<details><summary>Питання (3)</summary>

[D4-002](questiones/d4-monitoring-logging/D4-002.md), [D4-019](questiones/d4-monitoring-logging/D4-019.md), [D4-028](questiones/d4-monitoring-logging/D4-028.md)

</details>

<a id="cw-agent"></a>
### CloudWatch agent

Збирає метрики ОС (пам'ять, диск), логи, StatsD/collectd, Prometheus. Конфіг у Parameter Store, розкатка через SSM. aggregation_dimensions (AutoScalingGroupName).

<details><summary>Питання (12)</summary>

[D3-013](questiones/d3-resilient-cloud-solutions/D3-013.md), [D3-019](questiones/d3-resilient-cloud-solutions/D3-019.md), [D4-003](questiones/d4-monitoring-logging/D4-003.md), [D4-006](questiones/d4-monitoring-logging/D4-006.md), [D4-011](questiones/d4-monitoring-logging/D4-011.md), [D4-012](questiones/d4-monitoring-logging/D4-012.md), [D4-017](questiones/d4-monitoring-logging/D4-017.md), [D4-018](questiones/d4-monitoring-logging/D4-018.md), [D4-029](questiones/d4-monitoring-logging/D4-029.md), [D4-030](questiones/d4-monitoring-logging/D4-030.md), [D4-035](questiones/d4-monitoring-logging/D4-035.md), [D5-007](questiones/d5-incident-event-response/D5-007.md)

</details>

<a id="metric-streams"></a>
### CloudWatch Metric Streams

Безперервний потік метрик (namespace include/exclude) у Firehose → S3/партнери. Метрики CloudWatch зберігаються лише 15 міс.

<details><summary>Питання (4)</summary>

[D4-013](questiones/d4-monitoring-logging/D4-013.md), [D4-016](questiones/d4-monitoring-logging/D4-016.md), [D4-022](questiones/d4-monitoring-logging/D4-022.md), [D4-024](questiones/d4-monitoring-logging/D4-024.md)

</details>

<a id="cross-account-obs"></a>
### CloudWatch cross-account observability

Monitoring account бачить метрики, логи, трейси source-акаунтів; онбординг через Organizations.

<details><summary>Питання (2)</summary>

[D4-006](questiones/d4-monitoring-logging/D4-006.md), [D4-024](questiones/d4-monitoring-logging/D4-024.md)

</details>

<a id="container-insights"></a>
### Container Insights / ADOT

Метрики та логи контейнерів (ECS/EKS). На EKS — CloudWatch agent/ADOT DaemonSet (на Fargate — StatefulSet/sidecar) + Fluent Bit; права через IRSA/Pod Identity.

<details><summary>Питання (8)</summary>

[D1-036](questiones/d1-sdlc-automation/D1-036.md), [D3-013](questiones/d3-resilient-cloud-solutions/D3-013.md), [D4-009](questiones/d4-monitoring-logging/D4-009.md), [D4-014](questiones/d4-monitoring-logging/D4-014.md), [D4-018](questiones/d4-monitoring-logging/D4-018.md), [D4-023](questiones/d4-monitoring-logging/D4-023.md), [D4-031](questiones/d4-monitoring-logging/D4-031.md), [D6-039](questiones/d6-security-compliance/D6-039.md)

</details>

<a id="xray"></a>
### AWS X-Ray

Розподілений трейсинг: trace map, сегменти, анотації, групи, sampling.

<details><summary>Питання (5)</summary>

[D1-003](questiones/d1-sdlc-automation/D1-003.md), [D4-004](questiones/d4-monitoring-logging/D4-004.md), [D4-023](questiones/d4-monitoring-logging/D4-023.md), [D4-024](questiones/d4-monitoring-logging/D4-024.md), [D5-012](questiones/d5-incident-event-response/D5-012.md)

</details>

<a id="synthetics"></a>
### CloudWatch Synthetics

Canaries — скрипти, що імітують користувацькі сценарії за розкладом (API, UI).

<details><summary>Питання (4)</summary>

[D1-003](questiones/d1-sdlc-automation/D1-003.md), [D1-041](questiones/d1-sdlc-automation/D1-041.md), [D3-026](questiones/d3-resilient-cloud-solutions/D3-026.md), [D5-013](questiones/d5-incident-event-response/D5-013.md)

</details>

<a id="amp-amg"></a>
### Amazon Managed Prometheus / Grafana

AMP — керований Prometheus (PromQL, alert manager → SNS, agentless collectors для EKS). AMG — керована Grafana з IAM Identity Center SSO.

<details><summary>Питання (3)</summary>

[D3-013](questiones/d3-resilient-cloud-solutions/D3-013.md), [D4-009](questiones/d4-monitoring-logging/D4-009.md), [D5-013](questiones/d5-incident-event-response/D5-013.md)

</details>

<a id="firehose"></a>
### Amazon Data Firehose

Доставка потоків у S3, Redshift, OpenSearch, Splunk… без провізіювання; Lambda трансформація, буферизація, конвертація формату.

<details><summary>Питання (11)</summary>

[D4-006](questiones/d4-monitoring-logging/D4-006.md), [D4-007](questiones/d4-monitoring-logging/D4-007.md), [D4-013](questiones/d4-monitoring-logging/D4-013.md), [D4-016](questiones/d4-monitoring-logging/D4-016.md), [D4-022](questiones/d4-monitoring-logging/D4-022.md), [D4-024](questiones/d4-monitoring-logging/D4-024.md), [D4-026](questiones/d4-monitoring-logging/D4-026.md), [D4-027](questiones/d4-monitoring-logging/D4-027.md), [D4-034](questiones/d4-monitoring-logging/D4-034.md), [D4-042](questiones/d4-monitoring-logging/D4-042.md), [D6-014](questiones/d6-security-compliance/D6-014.md)

</details>

<a id="athena"></a>
### Amazon Athena / QuickSight

Athena — SQL по S3 (оплата за скановані дані), Glue Data Catalog. QuickSight (Quick Sight) — BI дашборди.

<details><summary>Питання (15)</summary>

[D4-003](questiones/d4-monitoring-logging/D4-003.md), [D4-005](questiones/d4-monitoring-logging/D4-005.md), [D4-007](questiones/d4-monitoring-logging/D4-007.md), [D4-022](questiones/d4-monitoring-logging/D4-022.md), [D4-023](questiones/d4-monitoring-logging/D4-023.md), [D4-024](questiones/d4-monitoring-logging/D4-024.md), [D4-026](questiones/d4-monitoring-logging/D4-026.md), [D4-027](questiones/d4-monitoring-logging/D4-027.md), [D4-028](questiones/d4-monitoring-logging/D4-028.md), [D4-032](questiones/d4-monitoring-logging/D4-032.md), [D4-033](questiones/d4-monitoring-logging/D4-033.md), [D4-036](questiones/d4-monitoring-logging/D4-036.md), [D5-007](questiones/d5-incident-event-response/D5-007.md), [D5-013](questiones/d5-incident-event-response/D5-013.md), [D6-039](questiones/d6-security-compliance/D6-039.md)

</details>

<a id="cloudtrail"></a>
### AWS CloudTrail

Журнал API-викликів. Management events (за замовчуванням), data events (S3 object, Lambda invoke — окремо), Insights events. Organization trail, log file integrity validation, доставка в S3/CloudWatch Logs, події в EventBridge.

<details><summary>Питання (24)</summary>

[D1-039](questiones/d1-sdlc-automation/D1-039.md), [D2-008](questiones/d2-configuration-management-iac/D2-008.md), [D4-004](questiones/d4-monitoring-logging/D4-004.md), [D4-010](questiones/d4-monitoring-logging/D4-010.md), [D4-020](questiones/d4-monitoring-logging/D4-020.md), [D4-027](questiones/d4-monitoring-logging/D4-027.md), [D4-028](questiones/d4-monitoring-logging/D4-028.md), [D4-033](questiones/d4-monitoring-logging/D4-033.md), [D4-036](questiones/d4-monitoring-logging/D4-036.md), [D4-037](questiones/d4-monitoring-logging/D4-037.md), [D4-039](questiones/d4-monitoring-logging/D4-039.md), [D4-040](questiones/d4-monitoring-logging/D4-040.md), [D5-003](questiones/d5-incident-event-response/D5-003.md), [D5-007](questiones/d5-incident-event-response/D5-007.md), [D5-009](questiones/d5-incident-event-response/D5-009.md), [D5-011](questiones/d5-incident-event-response/D5-011.md), [D5-012](questiones/d5-incident-event-response/D5-012.md), [D5-013](questiones/d5-incident-event-response/D5-013.md), [D5-016](questiones/d5-incident-event-response/D5-016.md), [D5-017](questiones/d5-incident-event-response/D5-017.md), [D6-027](questiones/d6-security-compliance/D6-027.md), [D6-032](questiones/d6-security-compliance/D6-032.md), [D6-039](questiones/d6-security-compliance/D6-039.md), [D6-043](questiones/d6-security-compliance/D6-043.md)

</details>

<a id="eventbridge"></a>
### Amazon EventBridge (CloudWatch Events)

Шина подій: rules (pattern або schedule), targets, cross-account (resource policy на шині), archive/replay, DLQ (SQS standard), Pipes, Scheduler. CloudWatch Events — стара назва.

<details><summary>Питання (74)</summary>

[D1-003](questiones/d1-sdlc-automation/D1-003.md), [D1-007](questiones/d1-sdlc-automation/D1-007.md), [D1-011](questiones/d1-sdlc-automation/D1-011.md), [D1-019](questiones/d1-sdlc-automation/D1-019.md), [D1-021](questiones/d1-sdlc-automation/D1-021.md), [D1-024](questiones/d1-sdlc-automation/D1-024.md), [D1-026](questiones/d1-sdlc-automation/D1-026.md), [D1-028](questiones/d1-sdlc-automation/D1-028.md), [D1-042](questiones/d1-sdlc-automation/D1-042.md), [D1-048](questiones/d1-sdlc-automation/D1-048.md), [D1-049](questiones/d1-sdlc-automation/D1-049.md), [D1-053](questiones/d1-sdlc-automation/D1-053.md), [D1-057](questiones/d1-sdlc-automation/D1-057.md), [D1-058](questiones/d1-sdlc-automation/D1-058.md), [D2-001](questiones/d2-configuration-management-iac/D2-001.md), [D2-007](questiones/d2-configuration-management-iac/D2-007.md), [D2-017](questiones/d2-configuration-management-iac/D2-017.md), [D2-021](questiones/d2-configuration-management-iac/D2-021.md), [D2-023](questiones/d2-configuration-management-iac/D2-023.md), [D2-025](questiones/d2-configuration-management-iac/D2-025.md), [D2-029](questiones/d2-configuration-management-iac/D2-029.md), [D2-032](questiones/d2-configuration-management-iac/D2-032.md), [D2-036](questiones/d2-configuration-management-iac/D2-036.md), [D2-037](questiones/d2-configuration-management-iac/D2-037.md), [D2-044](questiones/d2-configuration-management-iac/D2-044.md), [D2-048](questiones/d2-configuration-management-iac/D2-048.md), [D3-002](questiones/d3-resilient-cloud-solutions/D3-002.md), [D3-026](questiones/d3-resilient-cloud-solutions/D3-026.md), [D3-045](questiones/d3-resilient-cloud-solutions/D3-045.md), [D4-003](questiones/d4-monitoring-logging/D4-003.md), [D4-004](questiones/d4-monitoring-logging/D4-004.md), [D4-005](questiones/d4-monitoring-logging/D4-005.md), [D4-007](questiones/d4-monitoring-logging/D4-007.md), [D4-010](questiones/d4-monitoring-logging/D4-010.md), [D4-017](questiones/d4-monitoring-logging/D4-017.md), [D4-022](questiones/d4-monitoring-logging/D4-022.md), [D4-024](questiones/d4-monitoring-logging/D4-024.md), [D4-025](questiones/d4-monitoring-logging/D4-025.md), [D4-034](questiones/d4-monitoring-logging/D4-034.md), [D4-039](questiones/d4-monitoring-logging/D4-039.md), [D4-040](questiones/d4-monitoring-logging/D4-040.md), [D4-041](questiones/d4-monitoring-logging/D4-041.md), [D5-006](questiones/d5-incident-event-response/D5-006.md), [D5-008](questiones/d5-incident-event-response/D5-008.md), [D5-009](questiones/d5-incident-event-response/D5-009.md), [D5-010](questiones/d5-incident-event-response/D5-010.md), [D5-011](questiones/d5-incident-event-response/D5-011.md), [D5-013](questiones/d5-incident-event-response/D5-013.md), [D5-014](questiones/d5-incident-event-response/D5-014.md), [D5-015](questiones/d5-incident-event-response/D5-015.md), [D5-016](questiones/d5-incident-event-response/D5-016.md), [D5-017](questiones/d5-incident-event-response/D5-017.md), [D5-019](questiones/d5-incident-event-response/D5-019.md), [D5-024](questiones/d5-incident-event-response/D5-024.md), [D5-025](questiones/d5-incident-event-response/D5-025.md), [D5-026](questiones/d5-incident-event-response/D5-026.md), [D5-028](questiones/d5-incident-event-response/D5-028.md), [D5-031](questiones/d5-incident-event-response/D5-031.md), [D6-006](questiones/d6-security-compliance/D6-006.md), [D6-008](questiones/d6-security-compliance/D6-008.md), [D6-013](questiones/d6-security-compliance/D6-013.md), [D6-016](questiones/d6-security-compliance/D6-016.md), [D6-020](questiones/d6-security-compliance/D6-020.md), [D6-026](questiones/d6-security-compliance/D6-026.md), [D6-028](questiones/d6-security-compliance/D6-028.md), [D6-031](questiones/d6-security-compliance/D6-031.md), [D6-033](questiones/d6-security-compliance/D6-033.md), [D6-034](questiones/d6-security-compliance/D6-034.md), [D6-038](questiones/d6-security-compliance/D6-038.md), [D6-042](questiones/d6-security-compliance/D6-042.md), [D6-043](questiones/d6-security-compliance/D6-043.md), [D6-046](questiones/d6-security-compliance/D6-046.md), [D6-049](questiones/d6-security-compliance/D6-049.md), [D6-051](questiones/d6-security-compliance/D6-051.md)

</details>

<a id="health"></a>
### AWS Health

Події про ваш акаунт: scheduled retirement, maintenance, AWS_RISK_CREDENTIALS_EXPOSED. Доставляються в EventBridge (`aws.health`).

<details><summary>Питання (6)</summary>

[D1-019](questiones/d1-sdlc-automation/D1-019.md), [D5-006](questiones/d5-incident-event-response/D5-006.md), [D5-013](questiones/d5-incident-event-response/D5-013.md), [D5-015](questiones/d5-incident-event-response/D5-015.md), [D5-016](questiones/d5-incident-event-response/D5-016.md), [D5-024](questiones/d5-incident-event-response/D5-024.md)

</details>

<a id="cat-security"></a>
## Security

<a id="iam-eval"></a>
### IAM policy evaluation

Explicit Deny > Allow > implicit deny. Ефективні права = перетин SCP/RCP, permissions boundary, session policy та identity/resource policies.

<details><summary>Питання (9)</summary>

[D1-009](questiones/d1-sdlc-automation/D1-009.md), [D1-023](questiones/d1-sdlc-automation/D1-023.md), [D1-052](questiones/d1-sdlc-automation/D1-052.md), [D5-030](questiones/d5-incident-event-response/D5-030.md), [D6-004](questiones/d6-security-compliance/D6-004.md), [D6-009](questiones/d6-security-compliance/D6-009.md), [D6-014](questiones/d6-security-compliance/D6-014.md), [D6-018](questiones/d6-security-compliance/D6-018.md), [D6-048](questiones/d6-security-compliance/D6-048.md)

</details>

<a id="scp"></a>
### Service Control Policies

Максимальні межі прав для акаунтів OU (не надають прав). Не діють на management-акаунт і service-linked roles. Allow-list вимагає прибрати FullAWSAccess на цьому рівні.

<details><summary>Питання (15)</summary>

[D1-045](questiones/d1-sdlc-automation/D1-045.md), [D2-033](questiones/d2-configuration-management-iac/D2-033.md), [D3-005](questiones/d3-resilient-cloud-solutions/D3-005.md), [D4-021](questiones/d4-monitoring-logging/D4-021.md), [D6-001](questiones/d6-security-compliance/D6-001.md), [D6-004](questiones/d6-security-compliance/D6-004.md), [D6-007](questiones/d6-security-compliance/D6-007.md), [D6-009](questiones/d6-security-compliance/D6-009.md), [D6-018](questiones/d6-security-compliance/D6-018.md), [D6-021](questiones/d6-security-compliance/D6-021.md), [D6-027](questiones/d6-security-compliance/D6-027.md), [D6-029](questiones/d6-security-compliance/D6-029.md), [D6-030](questiones/d6-security-compliance/D6-030.md), [D6-038](questiones/d6-security-compliance/D6-038.md), [D6-041](questiones/d6-security-compliance/D6-041.md)

</details>

<a id="boundary"></a>
### Permissions boundary

Межа максимальних прав для IAM user/role. Делегування: дозволяти CreateRole лише з умовою `iam:PermissionsBoundary`.

<details><summary>Питання (6)</summary>

[D3-011](questiones/d3-resilient-cloud-solutions/D3-011.md), [D6-004](questiones/d6-security-compliance/D6-004.md), [D6-018](questiones/d6-security-compliance/D6-018.md), [D6-021](questiones/d6-security-compliance/D6-021.md), [D6-028](questiones/d6-security-compliance/D6-028.md), [D6-038](questiones/d6-security-compliance/D6-038.md)

</details>

<a id="abac"></a>
### ABAC (теги)

`aws:PrincipalTag` (тег того, хто викликає), `aws:ResourceTag` / `ec2:ResourceTag` (тег існуючого ресурсу), `aws:RequestTag` (тег, що передається в запиті), `aws:TagKeys`.

<details><summary>Питання (2)</summary>

[D6-012](questiones/d6-security-compliance/D6-012.md), [D6-017](questiones/d6-security-compliance/D6-017.md)

</details>

<a id="identity-center"></a>
### IAM Identity Center

SSO для акаунтів організації: permission sets, assignments, delegated admin (AWSSSOMemberAccountAdministrator), зовнішній IdP (SAML + SCIM, токен SCIM діє 1 рік), attributes for access control (ABAC).

<details><summary>Питання (8)</summary>

[D4-009](questiones/d4-monitoring-logging/D4-009.md), [D6-007](questiones/d6-security-compliance/D6-007.md), [D6-009](questiones/d6-security-compliance/D6-009.md), [D6-011](questiones/d6-security-compliance/D6-011.md), [D6-014](questiones/d6-security-compliance/D6-014.md), [D6-017](questiones/d6-security-compliance/D6-017.md), [D6-036](questiones/d6-security-compliance/D6-036.md), [D6-037](questiones/d6-security-compliance/D6-037.md)

</details>

<a id="oidc"></a>
### IAM OIDC federation

Федерація без ключів: GitHub Actions, EKS IRSA (OIDC provider кластера). Обмеження через claims `sub`/`aud`. EKS Pod Identity — новіший механізм (агент на нодах).

<details><summary>Питання (5)</summary>

[D4-014](questiones/d4-monitoring-logging/D4-014.md), [D4-031](questiones/d4-monitoring-logging/D4-031.md), [D5-001](questiones/d5-incident-event-response/D5-001.md), [D6-002](questiones/d6-security-compliance/D6-002.md), [D6-023](questiones/d6-security-compliance/D6-023.md)

</details>

<a id="kms"></a>
### AWS KMS

Ключі: AWS managed (не шаряться cross-account) vs customer managed (key policy). Multi-Region keys. Cross-account — key policy + IAM.

<details><summary>Питання (11)</summary>

[D1-010](questiones/d1-sdlc-automation/D1-010.md), [D2-016](questiones/d2-configuration-management-iac/D2-016.md), [D3-042](questiones/d3-resilient-cloud-solutions/D3-042.md), [D4-006](questiones/d4-monitoring-logging/D4-006.md), [D6-010](questiones/d6-security-compliance/D6-010.md), [D6-013](questiones/d6-security-compliance/D6-013.md), [D6-015](questiones/d6-security-compliance/D6-015.md), [D6-018](questiones/d6-security-compliance/D6-018.md), [D6-024](questiones/d6-security-compliance/D6-024.md), [D6-033](questiones/d6-security-compliance/D6-033.md), [D6-041](questiones/d6-security-compliance/D6-041.md)

</details>

<a id="secrets-manager"></a>
### AWS Secrets Manager

Секрети з автоматичною ротацією (Lambda): single user vs alternating users. Нативна інтеграція з RDS.

<details><summary>Питання (4)</summary>

[D1-024](questiones/d1-sdlc-automation/D1-024.md), [D6-002](questiones/d6-security-compliance/D6-002.md), [D6-044](questiones/d6-security-compliance/D6-044.md), [D6-052](questiones/d6-security-compliance/D6-052.md)

</details>

<a id="guardduty"></a>
### Amazon GuardDuty

Виявлення загроз (VPC Flow Logs, DNS, CloudTrail, EKS audit, Lambda network, S3, Runtime). Findings → EventBridge.

<details><summary>Питання (7)</summary>

[D2-034](questiones/d2-configuration-management-iac/D2-034.md), [D4-027](questiones/d4-monitoring-logging/D4-027.md), [D4-028](questiones/d4-monitoring-logging/D4-028.md), [D5-028](questiones/d5-incident-event-response/D5-028.md), [D6-006](questiones/d6-security-compliance/D6-006.md), [D6-039](questiones/d6-security-compliance/D6-039.md), [D6-043](questiones/d6-security-compliance/D6-043.md)

</details>

<a id="inspector"></a>
### Amazon Inspector

Сканування вразливостей EC2, ECR образів (enhanced scanning), Lambda. v2 — безперервне, без агента-аналізатора (через SSM). Classic (legacy) — assessment templates.

<details><summary>Питання (8)</summary>

[D1-030](questiones/d1-sdlc-automation/D1-030.md), [D1-042](questiones/d1-sdlc-automation/D1-042.md), [D2-008](questiones/d2-configuration-management-iac/D2-008.md), [D4-041](questiones/d4-monitoring-logging/D4-041.md), [D5-012](questiones/d5-incident-event-response/D5-012.md), [D6-043](questiones/d6-security-compliance/D6-043.md), [D6-046](questiones/d6-security-compliance/D6-046.md), [D6-053](questiones/d6-security-compliance/D6-053.md)

</details>

<a id="macie"></a>
### Amazon Macie

Виявлення чутливих даних (PII) в S3: managed і custom data identifiers, discovery jobs, automated discovery.

<details><summary>Питання (5)</summary>

[D5-028](questiones/d5-incident-event-response/D5-028.md), [D6-013](questiones/d6-security-compliance/D6-013.md), [D6-014](questiones/d6-security-compliance/D6-014.md), [D6-019](questiones/d6-security-compliance/D6-019.md), [D6-032](questiones/d6-security-compliance/D6-032.md)

</details>

<a id="security-hub"></a>
### AWS Security Hub

Агрегатор знахідок і стандарти (CIS, FSBP). Central configuration, cross-region aggregation, automation rules (лише оновлюють знахідки), custom actions.

<details><summary>Питання (2)</summary>

[D2-008](questiones/d2-configuration-management-iac/D2-008.md), [D6-016](questiones/d6-security-compliance/D6-016.md)

</details>

<a id="access-analyzer"></a>
### IAM Access Analyzer

External access analyzer (регіональний, zone of trust = account/organization), unused access, policy generation з CloudTrail, custom policy checks (check-no-new-access, check-no-public-access, check-access-not-granted).

<details><summary>Питання (5)</summary>

[D4-028](questiones/d4-monitoring-logging/D4-028.md), [D6-004](questiones/d6-security-compliance/D6-004.md), [D6-010](questiones/d6-security-compliance/D6-010.md), [D6-021](questiones/d6-security-compliance/D6-021.md), [D6-027](questiones/d6-security-compliance/D6-027.md)

</details>

<a id="detective"></a>
### Amazon Detective

Розслідування: behavior graph з CloudTrail, VPC Flow Logs, GuardDuty, EKS audit logs.

<details><summary>Питання (3)</summary>

[D5-012](questiones/d5-incident-event-response/D5-012.md), [D6-034](questiones/d6-security-compliance/D6-034.md), [D6-039](questiones/d6-security-compliance/D6-039.md)

</details>

<a id="waf"></a>
### AWS WAF / Shield / Firewall Manager / Network Firewall

WAF — L7 правила (rate-based, managed groups, Bot Control, Anti-DDoS). Network Firewall — stateful фільтрація VPC (domain lists). Firewall Manager — централізоване застосування по організації.

<details><summary>Питання (7)</summary>

[D3-017](questiones/d3-resilient-cloud-solutions/D3-017.md), [D4-007](questiones/d4-monitoring-logging/D4-007.md), [D6-006](questiones/d6-security-compliance/D6-006.md), [D6-015](questiones/d6-security-compliance/D6-015.md), [D6-034](questiones/d6-security-compliance/D6-034.md), [D6-040](questiones/d6-security-compliance/D6-040.md), [D6-045](questiones/d6-security-compliance/D6-045.md)

</details>

<a id="vpc-endpoints"></a>
### VPC endpoints / Flow Logs

Gateway endpoints (S3, DynamoDB) і interface endpoints (PrivateLink). Endpoint policies. Flow Logs: default vs custom format (pkt-srcaddr).

<details><summary>Питання (17)</summary>

[D1-037](questiones/d1-sdlc-automation/D1-037.md), [D2-005](questiones/d2-configuration-management-iac/D2-005.md), [D4-007](questiones/d4-monitoring-logging/D4-007.md), [D4-016](questiones/d4-monitoring-logging/D4-016.md), [D4-021](questiones/d4-monitoring-logging/D4-021.md), [D4-027](questiones/d4-monitoring-logging/D4-027.md), [D5-012](questiones/d5-incident-event-response/D5-012.md), [D5-022](questiones/d5-incident-event-response/D5-022.md), [D6-003](questiones/d6-security-compliance/D6-003.md), [D6-005](questiones/d6-security-compliance/D6-005.md), [D6-015](questiones/d6-security-compliance/D6-015.md), [D6-022](questiones/d6-security-compliance/D6-022.md), [D6-023](questiones/d6-security-compliance/D6-023.md), [D6-030](questiones/d6-security-compliance/D6-030.md), [D6-035](questiones/d6-security-compliance/D6-035.md), [D6-039](questiones/d6-security-compliance/D6-039.md), [D6-044](questiones/d6-security-compliance/D6-044.md)

</details>
