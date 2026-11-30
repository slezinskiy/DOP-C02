# 📖 Домен 1 — SDLC Automation (22%)

Найбільший домен іспиту. Перевіряє, чи вмієте ви зібрати повний CI/CD-конвеєр на AWS: джерело → збірка → тести → артефакти → деплой → безпечний rollback.

⬅️ [Усі гайди](README.md) · 📂 [Питання домену](../questiones/d1-sdlc-automation/README.md) · 📚 [Глосарій](../glossary.md)

---

## 1. Карта сервісів

| Етап | Сервіс | Що треба знати |
|---|---|---|
| Джерело | CodeCommit, GitHub/GitLab/Bitbucket через **CodeConnections**, S3, ECR | Права на з'єднання (`codeconnections:UseConnection`) потрібні **кожній** ролі, що ним користується — [D1-016](../questiones/d1-sdlc-automation/D1-016.md) |
| Оркестрація | **CodePipeline** | Stages → actions, `runOrder`, manual approval, cross-region / cross-account дії, V1 vs V2 |
| Збірка й тести | **CodeBuild** | `buildspec.yml`, звіти тестів і coverage, кеш, змінні середовища, VPC |
| Пакети | **CodeArtifact** | upstream репо, external connections, `aws codeartifact login` |
| Деплой | **CodeDeploy**, ECS deploy action, Beanstalk, CloudFormation, EKS deploy action | Стратегії, хуки, rollback |
| Тестування | CodeBuild, **Device Farm**, CloudWatch **Synthetics** | Що де запускати і скільки часу воно може йти |

## 2. CodePipeline — головне

- **Стадія = набір дій.** Дії з однаковим `runOrder` виконуються **паралельно** — [D1-055](../questiones/d1-sdlc-automation/D1-055.md).
- **V2 vs V1.** Лише V2 має:
  - тригери з фільтрами за **гілками, тегами, шляхами файлів**, pull request подіями;
  - **execution modes**: `SUPERSEDED` (за замовчуванням — новий запуск «перескакує» старий), `QUEUED` (по черзі, нічого не губиться), `PARALLEL` (незалежні запуски) — [D1-021](../questiones/d1-sdlc-automation/D1-021.md);
  - змінні рівня пайплайна; нові дії (наприклад, **EKS deploy**) — [D1-022](../questiones/d1-sdlc-automation/D1-022.md).
- **Lambda-дія мусить звітувати**: `PutJobSuccessResult` / `PutJobFailureResult`. Повернений JSON ігнорується, і дія висить до таймауту — [D1-041](../questiones/d1-sdlc-automation/D1-041.md), [D1-043](../questiones/d1-sdlc-automation/D1-043.md).
- **Manual approval** + право `codepipeline:PutApprovalResult`; хто і коли схвалив — у **CloudTrail** — [D1-039](../questiones/d1-sdlc-automation/D1-039.md).
- **Cross-region дії**: на кожен регіон — свій **artifact store** (S3 bucket) у `artifactStores` — [D1-044](../questiones/d1-sdlc-automation/D1-044.md).
- **Cross-account**: артефакт-бакет + **customer managed KMS key** (AWS managed key не шариться!), роль у цільовому акаунті довіряє акаунту пайплайна, окрема CloudFormation service role у цільовому акаунті — [D1-010](../questiones/d1-sdlc-automation/D1-010.md).
- Події пайплайна → EventBridge. Три рівні: **Pipeline / Stage / Action Execution State Change** — [D1-049](../questiones/d1-sdlc-automation/D1-049.md).

## 3. CodeBuild — головне

```yaml
version: 0.2
env:
  parameter-store:
    DB_PASSWORD: /prod/db/password      # секрети не хардкодимо
  secrets-manager:
    API_KEY: prod/api:key
phases:
  install:   { commands: [...] }
  pre_build: { commands: [...] }
  build:
    on-failure: ABORT                   # зупинити, якщо впало
    commands: [ "npm test", "npm run coverage" ]
  post_build:
    commands: [...]
    finally: [...]                      # виконується завжди
reports:
  unit-tests: { files: ["**/*.xml"], file-format: JUNITXML }
artifacts:
  files: [ "**/*" ]
  name: build-$CODEBUILD_SOURCE_VERSION
cache:
  paths: [ "/root/.npm/**/*" ]
```

- **Креденшели** — лише через **service role** проєкту, ніколи ключі в змінних — [D1-045](../questiones/d1-sdlc-automation/D1-045.md).
- **Ненульовий exit code** = провал білда = провал дії CodePipeline. Саме так робиться «fail if coverage < 75%» — [D1-008](../questiones/d1-sdlc-automation/D1-008.md).
- **Звіти тестів** живуть 30 днів (змінити не можна) → для довшого зберігання експорт у S3 + Lifecycle — [D1-028](../questiones/d1-sdlc-automation/D1-028.md).
- Вбудовані змінні: `CODEBUILD_SOURCE_VERSION`, `CODEBUILD_RESOLVED_SOURCE_VERSION`, `CODEBUILD_WEBHOOK_HEAD_REF`, `CODEBUILD_BUILD_ID`… — [D1-027](../questiones/d1-sdlc-automation/D1-027.md).
- **Таймаут до 8 годин** → довгі функціональні/навантажувальні тести запускаємо в CodeBuild, а не в Lambda — [D1-057](../questiones/d1-sdlc-automation/D1-057.md), [D1-026](../questiones/d1-sdlc-automation/D1-026.md).
- **CodeBuild у VPC** не отримує публічного IP → private subnet + NAT gateway — [D5-022](../questiones/d5-incident-event-response/D5-022.md).

## 4. CodeDeploy — головне

### Платформи та стратегії

| Платформа | Варіанти | Rollback |
|---|---|---|
| EC2 / on-prem | in-place (OneAtATime, HalfAtATime, AllAtOnce, custom), blue/green (копія ASG) | провал хука або CloudWatch alarm |
| Lambda | Canary, Linear, AllAtOnce (зсув ваги alias) | alarms + хуки BeforeAllowTraffic/AfterAllowTraffic |
| ECS | blue/green: Canary, Linear, AllAtOnce (зсув трафіку між task sets) | alarms, хуки |

**Canary vs Linear** — найчастіша пастка домену:
- `LambdaCanary10Percent10Minutes` → 10% на 10 хв, потім 100% — [D2-048](../questiones/d2-configuration-management-iac/D2-048.md)
- `LambdaLinear10PercentEvery10Minutes` → +10% кожні 10 хв (100 хв загалом)
- `ECSCanary10Percent5Minutes` — [D1-036](../questiones/d1-sdlc-automation/D1-036.md); CloudFormation-хук для ECS: `TimeBasedLinear` / `TimeBasedCanary` — [D1-002](../questiones/d1-sdlc-automation/D1-002.md)

### Хуки (EC2/on-prem)

```
ApplicationStop → DownloadBundle → BeforeInstall → Install → AfterInstall
→ ApplicationStart → ValidateService
(+ з балансувальником: BeforeBlockTraffic → BlockTraffic → AfterBlockTraffic
   ... BeforeAllowTraffic → AllowTraffic → AfterAllowTraffic)
```
- **ValidateService** — перевірка, що сервіс працює (останній хук) — [D1-058](../questiones/d1-sdlc-automation/D1-058.md). AfterInstall — ще до старту застосунку.
- Lambda: **BeforeAllowTraffic** (перевірити до перемикання) — [D1-051](../questiones/d1-sdlc-automation/D1-051.md).
- Провал на **AllowTraffic** без помилок у логах → health checks target group — [D1-006](../questiones/d1-sdlc-automation/D1-006.md).

### Обов'язкові складові для EC2
CodeDeploy **agent** + **instance profile** з доступом до S3 (там лежать артефакти пайплайна) + теги/ASG у deployment group — [D1-035](../questiones/d1-sdlc-automation/D1-035.md).

### Auto Scaling + CodeDeploy (класика!)
Якщо ASG запускає інстанси **під час** деплою, вони отримують **останню успішну** ревізію → «змішаний» флот при «успішному» деплої — [D1-029](../questiones/d1-sdlc-automation/D1-029.md), [D5-004](../questiones/d5-incident-event-response/D5-004.md). Рішення: `outdatedInstancesStrategy = UPDATE` (за замовчуванням) або повторний деплой; призупинення scale процесів.

### Автоматичний rollback
Потрібен **CloudWatch alarm** (не просто метрика), прив'язаний до deployment group, + увімкнений rollback — [D1-050](../questiones/d1-sdlc-automation/D1-050.md).

## 5. Стратегії розгортання (порівняння)

| Стратегія | Простій | Нові ресурси | Швидкість rollback | Де в AWS |
|---|---|---|---|---|
| All at once / in-place | так | ні | повільно (передеплой) | Beanstalk, CodeDeploy |
| Rolling | ні (менша ємність) | ні | повільно | Beanstalk, CodeDeploy, ECS, CFN UpdatePolicy |
| Rolling + additional batch | ні, повна ємність | тимчасово | повільно | Beanstalk |
| Immutable | ні | нова ASG | швидко (видалити нову) | Beanstalk — [D1-019](../questiones/d1-sdlc-automation/D1-019.md) |
| Traffic splitting / canary | ні | так | швидко | Beanstalk, CodeDeploy, API GW, ALB weights |
| Blue/Green | ні | повна копія | миттєво | CodeDeploy, Beanstalk swap CNAME — [D1-040](../questiones/d1-sdlc-automation/D1-040.md), ALB listener — [D1-001](../questiones/d1-sdlc-automation/D1-001.md) |

Порада: **Route 53 DNS-перемикання — найгірший** спосіб, якщо клієнти кешують DNS — перемикайте на рівні **ALB** ([D3-040](../questiones/d3-resilient-cloud-solutions/D3-040.md), [D1-025](../questiones/d1-sdlc-automation/D1-025.md)).

## 6. Артефакти, пакети, образи

- **CodeArtifact**: перевикористання бібліотек, upstream кешування, контроль схвалених версій (intake → approved репо) — [D1-014](../questiones/d1-sdlc-automation/D1-014.md), [D1-038](../questiones/d1-sdlc-automation/D1-038.md). Автентифікація EC2 — instance profile + `codeartifact login` — [D1-023](../questiones/d1-sdlc-automation/D1-023.md).
- **AWS Artifact ≠ CodeArtifact** (Artifact — портал звітів SOC/PCI).
- **ECR**: lifecycle policies, replication (лише нові push → **backfill** для існуючих — [D1-012](../questiones/d1-sdlc-automation/D1-012.md)), enhanced scanning (Inspector, події `aws.inspector2`) — [D1-042](../questiones/d1-sdlc-automation/D1-042.md), тег за **digest** замість `latest` — [D2-041](../questiones/d2-configuration-management-iac/D2-041.md).
- **ECS rolling deploy** у CodePipeline — `imagedefinitions.json`; **ECS blue/green** через CodeDeploy — `imageDetail.json` + `appspec.yaml` + `taskdef.json` — [D1-043](../questiones/d1-sdlc-automation/D1-043.md).

## 7. Гілки та контроль доступу

- Заборонити push у `main`: **нова** IAM-політика з Deny `codecommit:GitPush` + умова `codecommit:References` (managed policy не редагується, а resource policy в CodeCommit немає) — [D1-009](../questiones/d1-sdlc-automation/D1-009.md).
- Окремі пайплайни на гілки (dev/staging ← main, prod ← production) — [D1-047](../questiones/d1-sdlc-automation/D1-047.md), [D1-034](../questiones/d1-sdlc-automation/D1-034.md).
- Валідація PR: EventBridge (pullRequestCreated/SourceBranchUpdated) → CodeBuild → результат коментарем у PR — [D1-048](../questiones/d1-sdlc-automation/D1-048.md).

## 8. Типові «ключові фрази» домену

| Якщо в умові… | …то відповідь найчастіше |
|---|---|
| «run tests for 2+ hours» | CodeBuild (не Lambda) |
| «in parallel» у пайплайні | однаковий `runOrder` |
| «process revisions in order» | V2 + QUEUED |
| «10% then all after N min» | Canary |
| «X% every N min» | Linear |
| «rollback automatically on metric» | CloudWatch alarm + deployment group |
| «Lambda in pipeline hangs» | PutJobSuccessResult / PutJobFailureResult |
| «who approved and when» | CloudTrail |
| «mobile devices» | Device Farm |
| «secrets in buildspec» | Parameter Store / Secrets Manager + service role |

➡️ Далі: [Домен 2 — IaC](d2-configuration-management-iac.md)
