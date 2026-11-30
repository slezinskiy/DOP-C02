# 📖 Домен 2 — Configuration Management and IaC (17%)

Що перевіряють: CloudFormation (глибоко!), CDK, StackSets і мультиакаунт (Organizations, Control Tower), Systems Manager, Elastic Beanstalk, Image Builder.

⬅️ [Усі гайди](README.md) · 📂 [Питання домену](../questiones/d2-configuration-management-iac/README.md) · 📚 [Глосарій](../glossary.md)

---

## 1. CloudFormation — що треба знати напам'ять

### Атрибути ресурсів
| Атрибут | Значення | Навіщо |
|---|---|---|
| `DeletionPolicy` | `Delete` (default), `Retain`, `RetainExceptOnCreate`, `Snapshot` | зберегти ресурс при видаленні стека. **`Empty` не існує** — [D2-014](../questiones/d2-configuration-management-iac/D2-014.md) |
| `UpdateReplacePolicy` | ті ж | що робити зі **старим** ресурсом при заміні |
| `DependsOn` | — | явний порядок |
| `CreationPolicy` / `WaitCondition` | `cfn-signal` | дочекатись сигналу від інстансу |
| `UpdatePolicy` | `AutoScalingRollingUpdate`, `AutoScalingReplacingUpdate`, `AutoScalingScheduledAction` | як оновлювати ASG — [D3-037](../questiones/d3-resilient-cloud-solutions/D3-037.md) |

### Захист від небезпечних змін
- **Change set** — бачимо `Replacement: True` до виконання; у пайплайні `CHANGE_SET_REPLACE` → approval → `CHANGE_SET_EXECUTE`.
- **Stack policy** — забороняє `Update:Replace`/`Update:Delete` конкретним логічним ресурсам. Захищає навіть від помилкового approval — [D2-009](../questiones/d2-configuration-management-iac/D2-009.md).
- **Termination protection** — лише від видалення **стека**.
- `Retain` **не запобігає** заміні — лише залишає старий ресурс.

### Обмін значеннями між стеками
| Спосіб | Коли | Захист |
|---|---|---|
| **Export / Fn::ImportValue** | незалежні стеки різних команд | не дасть видалити/змінити експорт, поки його імпортують — [D2-015](../questiones/d2-configuration-management-iac/D2-015.md), [D2-012](../questiones/d2-configuration-management-iac/D2-012.md) |
| Nested stacks | один життєвий цикл | оновлюються разом з root |
| Parameters | значення ззовні | без захисту |
| SSM Parameter type `AWS::SSM::Parameter::Value<…>` | динамічні значення (AMI ID) | читається при кожному update — [D2-044](../questiones/d2-configuration-management-iac/D2-044.md) |

### Custom resources
- Lambda **мусить** відповісти на pre-signed S3 `ResponseURL` (SUCCESS/FAILED), інакше стек висить — [D5-018](../questiones/d5-incident-event-response/D5-018.md).
- Типове застосування: очистити S3 перед видаленням (включно з **усіма версіями** для versioned бакета) — [D2-045](../questiones/d2-configuration-management-iac/D2-045.md), [D2-014](../questiones/d2-configuration-management-iac/D2-014.md); дії, що залежать від реального стану акаунта — [D2-034](../questiones/d2-configuration-management-iac/D2-034.md).

### Оновлення Lambda-коду
CloudFormation бачить зміну лише якщо змінився `S3Bucket`, `S3Key` або `S3ObjectVersion` — [D2-051](../questiones/d2-configuration-management-iac/D2-051.md).

### Помилки й стани
- `InsufficientCapabilitiesException` → `CAPABILITY_IAM` / `CAPABILITY_NAMED_IAM` / `CAPABILITY_AUTO_EXPAND` — [D2-047](../questiones/d2-configuration-management-iac/D2-047.md).
- `UPDATE_ROLLBACK_FAILED` → виправити ресурс вручну → `ContinueUpdateRollback` (можна `--resources-to-skip`) — [D5-002](../questiones/d5-incident-event-response/D5-002.md).
- Причину провалу швидко показує **Detect root cause** — [D5-003](../questiones/d5-incident-event-response/D5-003.md).
- «Перейменувати» стек / перенести ресурси: `Retain` → видалити стек → **resource import** — [D2-028](../questiones/d2-configuration-management-iac/D2-028.md).

### Policy-as-code та повторне використання
| Інструмент | Тип контролю | Коли |
|---|---|---|
| **CloudFormation Hooks** (Guard / Lambda) | превентивний, **до** створення ресурсу, незалежно від того, звідки запуск | [D2-016](../questiones/d2-configuration-management-iac/D2-016.md) |
| cfn-guard / cfn-lint у пайплайні | превентивний, лише в пайплайні | |
| AWS Config rules | детективний, **після** | [D2-007](../questiones/d2-configuration-management-iac/D2-007.md) |
| **Modules** (registry) | шматок шаблону стає частиною вашого стека, без коду | [D2-026](../questiones/d2-configuration-management-iac/D2-026.md) |
| Macros | трансформація шаблону Lambda-функцією | |
| Service Catalog | окремий продукт, self-service | [D6-048](../questiones/d6-security-compliance/D6-048.md) |

## 2. StackSets

- **Self-managed** — ви створюєте ролі `AWSCloudFormationStackSetAdministrationRole` / `ExecutionRole`.
- **Service-managed** — через Organizations, **auto-deployment** у нові акаунти OU. ⚠️ **Не деплоїть у management-акаунт** — для нього окремий стек — [D2-002](../questiones/d2-configuration-management-iac/D2-002.md).
- Мультирегіональні ізольовані копії застосунку — [D2-019](../questiones/d2-configuration-management-iac/D2-019.md); організаційні security baselines з CDK (`CfnStackSet`) — [D2-032](../questiones/d2-configuration-management-iac/D2-032.md).
- Параметри розкатки: max concurrent, failure tolerance, region order.

## 3. AWS CDK

- **L1** = `Cfn*` (1:1 CloudFormation), **L2** = ресурси з розумними дефолтами, **L3** = patterns (композиція) — [D2-006](../questiones/d2-configuration-management-iac/D2-006.md).
- **Aspects** — перевірка/модифікація всього дерева конструкцій під час `synth` (+ `Annotations.addError`) — [D2-018](../questiones/d2-configuration-management-iac/D2-018.md).
- **assertions** (`Template.fromStack`, `hasResourceProperties`) — unit-тести — [D1-032](../questiones/d1-sdlc-automation/D1-032.md).
- **Bootstrap** для cross-account: у **цільовому** акаунті `cdk bootstrap --trust <tooling> --cloudformation-execution-policies <arn>` — [D2-020](../questiones/d2-configuration-management-iac/D2-020.md).

## 4. Мультиакаунт: Organizations і Control Tower

- **Account Factory** — продукт Service Catalog. Enrollment існуючого акаунта потребує ролі **AWSControlTowerExecution** — [D2-001](../questiones/d2-configuration-management-iac/D2-001.md).
- **Account Factory Customization (AFC)** — blueprint = Service Catalog продукт у hub-акаунті, **один** на акаунт — [D2-030](../questiones/d2-configuration-management-iac/D2-030.md).
- Переміщення акаунтів поза Control Tower → drift → re-register OU + automatic enrollment — [D2-033](../questiones/d2-configuration-management-iac/D2-033.md).
- Lifecycle events Control Tower (`CreateManagedAccount`, `UpdateManagedAccount`, `UpdateLandingZone`…) в EventBridge management-акаунта — основа кастомізацій — [D2-021](../questiones/d2-configuration-management-iac/D2-021.md).
- `organizations:CreateAccount` — **лише** з management-акаунта (через роль, яку можна assume) — [D2-011](../questiones/d2-configuration-management-iac/D2-011.md).
- Cross-account деплой: роль у цільовому акаунті, що довіряє акаунту з пайплайном — [D2-010](../questiones/d2-configuration-management-iac/D2-010.md).

## 5. AWS Systems Manager — що для чого

| Інструмент | Для чого | Питання |
|---|---|---|
| **Run Command** | разова команда на багато інстансів | [D1-045](../questiones/d1-sdlc-automation/D1-045.md) |
| **State Manager** (association) | **бажаний стан**, застосовується до нових інстансів автоматично, повторюється за розкладом | [D2-031](../questiones/d2-configuration-management-iac/D2-031.md), [D2-037](../questiones/d2-configuration-management-iac/D2-037.md), [D2-025](../questiones/d2-configuration-management-iac/D2-025.md) |
| **Automation** (runbooks) | багатокрокові процедури, `aws:approve`, `aws:executeScript`, remediation для Config | [D2-029](../questiones/d2-configuration-management-iac/D2-029.md) |
| **Patch Manager** | baselines (власні репозиторії через `Sources`), patch groups (1 baseline на групу), `AWS-RunPatchBaseline` | [D2-036](../questiones/d2-configuration-management-iac/D2-036.md), [D6-047](../questiones/d6-security-compliance/D6-047.md) |
| **Maintenance Windows** | розклад для задач | [D5-015](../questiones/d5-incident-event-response/D5-015.md) |
| **Inventory** | які пакети встановлено | [D4-041](../questiones/d4-monitoring-logging/D4-041.md) |
| **Parameter Store** | конфігурація/секрети | [D2-044](../questiones/d2-configuration-management-iac/D2-044.md) |
| **Hybrid activations** | on-prem сервери (`mi-…`), service role + activation code/ID з лімітом | [D2-004](../questiones/d2-configuration-management-iac/D2-004.md) |
| **DHMC** | автоматично керувати всіма EC2 без instance profile | [D2-013](../questiones/d2-configuration-management-iac/D2-013.md) |
| **Distributor** | дистрибуція пакетів (агентів) | |

## 6. Elastic Beanstalk

- Політики деплою: All at once / Rolling / Rolling with additional batch / Immutable / Traffic splitting / Blue-Green (CNAME swap) — [D2-040](../questiones/d2-configuration-management-iac/D2-040.md), [D1-040](../questiones/d1-sdlc-automation/D1-040.md).
- `.ebextensions/*.config`:
  - `option_settings` — налаштування середовища (ALB, ASG…) — [D2-049](../questiones/d2-configuration-management-iac/D2-049.md)
  - `commands` — до розпакування застосунку, на всіх інстансах
  - `container_commands` — після розпакування, підтримує **`leader_only: true`** (міграції БД) — [D2-035](../questiones/d2-configuration-management-iac/D2-035.md)
- **Worker environment** + SQS daemon + `cron.yaml` — [D2-052](../questiones/d2-configuration-management-iac/D2-052.md).
- **Ресурси з довгим життям (RDS) — поза середовищем** — [D1-019](../questiones/d1-sdlc-automation/D1-019.md).
- Непідтримувані мови → Docker платформа — [D2-043](../questiones/d2-configuration-management-iac/D2-043.md).

## 7. AMI pipeline

- **EC2 Image Builder**: recipe + components (патчі, агенти) + тести + **distribution settings** (регіони, акаунти/OU launch permissions, **нові версії launch template**) + schedule — [D2-017](../questiones/d2-configuration-management-iac/D2-017.md), [D2-023](../questiones/d2-configuration-management-iac/D2-023.md), [D2-038](../questiones/d2-configuration-management-iac/D2-038.md).
- AMI — **регіональний** ресурс: копіювати AMI, а не лише ID — [D6-053](../questiones/d6-security-compliance/D6-053.md).
- Ділитись **AMI** (launch permissions), а не recipe — інакше кожен акаунт будує сам.

## 8. Ключові фрази

| Якщо в умові… | …то |
|---|---|
| «prevent replacement even if approved by mistake» | stack policy |
| «review before execution» | change set + approval |
| «share values, prevent deletion» | Export / ImportValue |
| «block non-compliant resource before it is created, any tool» | CloudFormation Hook (або SCP) |
| «new accounts automatically» | service-managed StackSet / Control Tower |
| «new instances get config automatically» | State Manager association по тегах |
| «only once on one instance» (Beanstalk) | container_commands + leader_only |
| «AMI ID changes weekly» | SSM parameter type у CFN |
| «InsufficientCapabilities» | CAPABILITY_IAM |

➡️ Далі: [Домен 3 — Resilience](d3-resilient-cloud-solutions.md)
