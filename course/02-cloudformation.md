# 2. CloudFormation і Service Catalog (лекції 33–68)

⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)

<a id="l033"></a>
## ✅ 33. [DVA/SOA] CloudFormation - Overview · 6min
- **AWS CloudFormation** — IaC: декларативний шаблон (YAML/JSON) → **стек** ресурсів.
- **Template / Stack / Change set** — шаблон, екземпляр, попередній перегляд змін.
- Переваги: відтворюваність, контроль версій, видалення всього одним кроком, оцінка вартості.
- **Application Composer (Infrastructure Composer)** — візуальний редактор шаблонів.

<a id="l034"></a>
## ✅ 34. [DVA/SOA] CloudFormation - Create Stack - Hands On · 7min
- **Create stack** — шаблон з S3 або локально; параметри, теги, роль.
- **Stack events** — журнал створення ресурсів (знадобиться для дебагу).

<a id="l035"></a>
## ✅ 35. [DVA/SOA] CloudFormation - Update & Delete Stack - Hands On · 7min
- **Update stack** — нова версія шаблону; CloudFormation вирішує: **No interruption**, **Some interruption**, **Replacement** для кожного ресурсу.
- **Delete stack** — видаляє всі ресурси (крім `Retain`).

<a id="l036"></a>
## ✅ 36. [DVA/SOA] YAML Crash Course · 3min
- **YAML** — key: value, списки через `-`, вкладеність відступами, багаторядкові рядки `|`.

<a id="l037"></a>
## ✅ 37. [DVA/SOA] CloudFormation - Resources · 6min
- **Resources** — єдина обов'язкова секція; тип `AWS::Service::Resource`.
- **Logical ID** (ім'я в шаблоні) vs **Physical ID** (реальний ресурс).
- Ресурси, яких немає в CloudFormation, — через **custom resources**.

<a id="l038"></a>
## ✅ 38. [DVA/SOA] CloudFormation - Parameters · 7min
- **Parameters** — вхідні значення: `Type`, `Default`, `AllowedValues`, `NoEcho` (секрети), `ConstraintDescription`.
- **AWS-specific типи**: `AWS::EC2::KeyPair::KeyName`, `AWS::EC2::VPC::Id`…
- **SSM parameter type**: `AWS::SSM::Parameter::Value<AWS::EC2::Image::Id>` — значення з Parameter Store при кожному update. → [D2-044](../questiones/d2-configuration-management-iac/D2-044.md)
- **Pseudo parameters**: `AWS::AccountId`, `AWS::Region`, `AWS::StackName`, `AWS::NoValue`, `AWS::Partition`.

<a id="l039"></a>
## ✅ 39. [DVA/SOA] CloudFormation - Mappings · 2min
- **Mappings** — статичні таблиці (наприклад, регіон → AMI); `Fn::FindInMap`.
- Mappings — для відомих наперед значень, Parameters — для значень користувача.

<a id="l040"></a>
## ✅ 40. [DVA/SOA] CloudFormation - Outputs & Exports · 2min
- **Outputs** — значення, що повертає стек.
- **Export / `Fn::ImportValue`** — cross-stack посилання; не можна видалити стек, поки експорт імпортують. → [D2-015](../questiones/d2-configuration-management-iac/D2-015.md)

<a id="l041"></a>
## ✅ 41. [DVA/SOA] CloudFormation - Conditions · 2min
- **Conditions** — створювати ресурс чи ні (`Fn::If`, `Fn::Equals`, `Fn::And`, `Fn::Or`, `Fn::Not`). Типово — за середовищем (prod/dev).
- Умови працюють лише з параметрами/псевдопараметрами, не з реальним станом акаунта. → [D2-034](../questiones/d2-configuration-management-iac/D2-034.md)

<a id="l042"></a>
## ✅ 42. [DVA/SOA] CloudFormation - Intrinsic Functions · 5min
- **Intrinsic functions**: `Ref`, `Fn::GetAtt`, `Fn::FindInMap`, `Fn::ImportValue`, `Fn::Join`, `Fn::Sub`, `Fn::Split`, `Fn::Select`, `Fn::GetAZs`, `Fn::Base64`, `Fn::Cidr`, умовні функції.
- `Ref` параметра → значення; `Ref` ресурсу → зазвичай physical ID.

<a id="l043"></a>
## ✅ 43. [DVA/SOA] CloudFormation - Rollbacks · 6min
- **Stack creation failure** — за замовчуванням все відкочується; опція **preserve successfully provisioned resources** (`--disable-rollback` / `--on-failure DO_NOTHING`) для дебагу.
- **Update failure** — відкат до попереднього стану.
- **UPDATE_ROLLBACK_FAILED** → виправити ресурс → `ContinueUpdateRollback` (`--resources-to-skip`). → [D5-002](../questiones/d5-incident-event-response/D5-002.md)

<a id="l044"></a>
## ✅ 44. [DVA/SOA] CloudFormation - Service Role · 3min
- **Service role** — IAM роль, яку CloudFormation використовує для створення ресурсів; користувачу потрібен лише `iam:PassRole` → принцип найменших привілеїв.

<a id="l045"></a>
## ⬜ 45. [DVA/SOA] CloudFormation - Capabilities · 3min
- **Capabilities**: `CAPABILITY_IAM`, `CAPABILITY_NAMED_IAM` (ресурси IAM з іменами), `CAPABILITY_AUTO_EXPAND` (macros, nested stacks з трансформацією, SAM).
- Без них — `InsufficientCapabilitiesException`. → [D2-047](../questiones/d2-configuration-management-iac/D2-047.md)

<a id="l046"></a>
## ✅ 46. [DVA/SOA] CloudFormation - Deletion Policy · 5min
- **DeletionPolicy**: `Delete` (default), `Retain`, `Snapshot` (EBS, RDS, ElastiCache, Redshift, Neptune, DocumentDB), `RetainExceptOnCreate`.
- **UpdateReplacePolicy** — те саме для старого ресурсу при заміні.
- `Retain` не запобігає заміні! → [D2-009](../questiones/d2-configuration-management-iac/D2-009.md), [D2-028](../questiones/d2-configuration-management-iac/D2-028.md)

<a id="l047"></a>
## ✅ 47. [DVA/SOA] CloudFormation - Stack Policy · 1min
- **Stack policy** — JSON, що дозволяє/забороняє `Update:Modify`, `Update:Replace`, `Update:Delete`, `Update:*` для ресурсів. За замовчуванням (коли є політика) усе заборонено, треба явний Allow. → [D2-009](../questiones/d2-configuration-management-iac/D2-009.md)

<a id="l048"></a>
## ✅ 48. [DVA/SOA] CloudFormation - Termination Protection · 1min
- **Termination protection** — захищає **стек** від видалення (не від оновлення ресурсів).

<a id="l049"></a>
## ✅ 49. [DVA/SOA] CloudFormation - Custom Resources · 3min
- **Custom resource** — `Custom::Name` / `AWS::CloudFormation::CustomResource`; обробник — Lambda або SNS; поле `ServiceToken`.
- Події: Create / Update / Delete; відповідь SUCCESS/FAILED на **pre-signed S3 `ResponseURL`**. → [D5-018](../questiones/d5-incident-event-response/D5-018.md)
- Класичний приклад — очищення S3 перед видаленням. → [D2-045](../questiones/d2-configuration-management-iac/D2-045.md)

<a id="l050"></a>
## ✅ 50. CloudFormation - Custom Resources - Hands On · 7min
Практика custom resource; не забувати обробляти Delete і завжди відповідати (інакше стек висить до 1 год).

<a id="l051"></a>
## ✅ 51. [DVA/SOA] CloudFormation - Dynamic References · 5min
- **Dynamic references**: `{{resolve:ssm:name:version}}`, `{{resolve:ssm-secure:…}}`, `{{resolve:secretsmanager:secret:SecretString:key}}`.
- **`ManageMasterUserPassword: true`** (RDS) — RDS сам створює й ротує секрет у Secrets Manager.
- Альтернатива: `AWS::SecretsManager::Secret` + `GenerateSecretString` + `SecretTargetAttachment`.

<a id="l052"></a>
## ✅ 52. [SOA] CloudFormation - User Data · 4min
- **UserData** у шаблоні — скрипт через `Fn::Base64`; лог — `/var/log/cloud-init-output.log`.
- Проблема: CloudFormation не знає, чи скрипт успішний.

<a id="l053"></a>
## ✅ 53. [SOA] CloudFormation - cfn-init · 8min
- **cfn-init** + `AWS::CloudFormation::Init` metadata — декларативна конфігурація інстансу: `packages`, `groups`, `users`, `sources`, `files`, `commands`, `services`.
- Лог — `/var/log/cfn-init.log`.

<a id="l054"></a>
## ✅ 54. [SOA] CloudFormation - cfn-signal & Wait Condition · 5min
- **cfn-signal** — інстанс повідомляє CloudFormation про успіх/провал.
- **CreationPolicy** (з `ResourceSignal.Timeout/Count`) — для EC2 і ASG; **WaitCondition + WaitConditionHandle** — для зовнішніх ресурсів.

<a id="l055"></a>
## ✅ 55. [SOA] CloudFormation - cfn-signal Failures · 5min
- **Wait condition не отримав сигнал** — причини: немає helper scripts в AMI, cfn-init впав, немає доступу до інтернету/endpoint CloudFormation (NAT або VPC endpoint).
- Дебаг: вимкнути rollback, зайти на інстанс, читати логи.

<a id="l056"></a>
## ✅ 56. [SOA] CloudFormation - Nested Stacks · 8min
- **Nested stacks** — `AWS::CloudFormation::Stack`; перевикористання компонентів; оновлюються через root.
- **Nested vs cross-stack**: nested — один життєвий цикл; cross-stack (Export/Import) — незалежні стеки різних команд. → [D2-012](../questiones/d2-configuration-management-iac/D2-012.md)

<a id="l057"></a>
## ✅ 57. [SOA] CloudFormation - Depends On · 3min
- **DependsOn** — явний порядок створення (наприклад, EC2 після RDS). `Ref`/`GetAtt` створюють залежність неявно.

<a id="l058"></a>
## ✅ 58. StackSets - Warning · 1min
Без визначень (попередження про ролі для StackSets).

<a id="l059"></a>
## ✅ 59. [SOA] CloudFormation - StackSets · 3min
- **StackSets** — стеки в багатьох акаунтах і регіонах з адмін-акаунта (або delegated admin).
- **Stack instance** — стек у конкретному акаунті/регіоні.
- **Self-managed** (ролі `AWSCloudFormationStackSetAdministrationRole`/`ExecutionRole`) vs **service-managed** (Organizations, **automatic deployment** для нових акаунтів OU). Management-акаунт не охоплюється. → [D2-002](../questiones/d2-configuration-management-iac/D2-002.md)

<a id="l060"></a>
## ✅ 60. [SOA] CloudFormation - Create StackSets - Hands On · 12min
- **Deployment options**: max concurrent accounts, failure tolerance, region concurrency (sequential/parallel). → [D2-019](../questiones/d2-configuration-management-iac/D2-019.md)

<a id="l061"></a>
## ⬜ 61. [SOA] CloudFormation - Update StackSets - Hands On · 1min
- **Update StackSet** — оновлює всі stack instances; **override parameters** для окремих акаунтів/регіонів.

<a id="l062"></a>
## ✅ 62. [SOA] CloudFormation - Delete StackSets - Hands On · 2min
- Видалення: спочатку **stack instances** (можна з `Retain stacks`), потім сам StackSet.

<a id="l063"></a>
## ✅ 63. [SOA] CloudFormation - Troubleshooting · 5min
- **DELETE_FAILED** — непорожній S3, ресурс використовується іншим, ресурс вже видалено вручну → `RetainResources` при повторному видаленні.
- **UPDATE_ROLLBACK_FAILED** → `ContinueUpdateRollback`.
- **StackSet помилки**: немає ролей/trust, ліміти ресурсів у цільовому акаунті, ресурс з таким іменем вже існує (глобальні імена S3/IAM).
- **Detect root cause** у консолі. → [D5-003](../questiones/d5-incident-event-response/D5-003.md)

<a id="l064"></a>
## ⬜ 64. CloudFormation - ChangeSets · 3min
- **Change set** — перелік змін (Add/Modify/Remove, **Replacement: True/False/Conditional**) до виконання; не гарантує успіху. → [D2-009](../questiones/d2-configuration-management-iac/D2-009.md)

<a id="l065"></a>
## ⬜ 65. CloudFormation - cfn-hup · 6min
- **cfn-hup** — демон на інстансі, що опитує metadata (`AWS::CloudFormation::Init`) кожні 15 хв (налаштовується) і перезапускає `cfn-init` при змінах.
- Файли: `/etc/cfn/cfn-hup.conf`, `/etc/cfn/hooks.d/cfn-auto-reloader.conf`.
- Дозволяє оновлювати конфігурацію інстансу без заміни.

<a id="l066"></a>
## ⬜ 66. CloudFormation - Drift · 6min
- **Drift** — ресурс змінено поза CloudFormation. **Drift detection** — на стек, ресурс або StackSet; статуси IN_SYNC / MODIFIED / DELETED / NOT_CHECKED.
- Автоматично: AWS Config rule `cloudformation-stack-drift-detection-check`. → [D2-007](../questiones/d2-configuration-management-iac/D2-007.md)
- Виправлення: оновити шаблон або **resource import**. → [D2-028](../questiones/d2-configuration-management-iac/D2-028.md)

<a id="l067"></a>
## ⬜ 67. Service Catalog - Overview · 4min
- **AWS Service Catalog** — каталог схвалених продуктів для self-service.
- **Product** (CloudFormation шаблон, версії), **Portfolio** (набір продуктів + хто має доступ), **Provisioned product**.
- **Constraints**: **launch constraint** (IAM роль для запуску — користувачу не треба прав на ресурси), template constraint, notification constraint, tag options. → [D6-048](../questiones/d6-security-compliance/D6-048.md)

<a id="l068"></a>
## ⬜ 68. Service Catalog - Extras · 3min
- **Sharing portfolio** з іншими акаунтами / Organizations (copy vs import/reference).
- **TagOptions library** — стандартні теги.
- **CloudFormation StackSets у Service Catalog** — продукт розгортається в кілька акаунтів/регіонів.
- **Continuous replication** — синхронізація продуктів з CodeCommit/GitHub через CodePipeline.
- Основа **Account Factory** Control Tower. → [D2-001](../questiones/d2-configuration-management-iac/D2-001.md), [D2-030](../questiones/d2-configuration-management-iac/D2-030.md)


---
⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)
