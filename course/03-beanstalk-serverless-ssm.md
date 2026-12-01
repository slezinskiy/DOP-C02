# 3. Beanstalk, SAM, CDK, Step Functions, AppConfig, Systems Manager (лекції 69–103)

⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)

<a id="l069"></a>
## ⬜ 69. [SAA/DVA/SOA] Elastic Beanstalk - Overview · 5min
- **AWS Elastic Beanstalk** — PaaS: завантажуєте код, Beanstalk створює EC2, ASG, ELB, моніторинг.
- **Application / Application version / Environment** — застосунок, версія коду, середовище запуску.
- **Environment tiers**: **Web server** (HTTP, ELB) і **Worker** (SQS daemon). → [D2-052](../questiones/d2-configuration-management-iac/D2-052.md)
- **Platforms** — Java, .NET, Node.js, Python, PHP, Ruby, Go, Docker; custom platform (Packer).

<a id="l070"></a>
## ⬜ 70. [SAA/DVA] Elastic Beanstalk - Hands On · 8min
- **Environment URL / CNAME**, **saved configuration**, **environment health** (basic vs **enhanced health reporting**).

<a id="l071"></a>
## ⬜ 71. [DVA] Elastic Beanstalk - High Availability Environment · 7min
- **Presets**: single instance (dev), high availability (ELB + ASG, Multi-AZ).
- **RDS поза середовищем** — інакше видалиться разом із ним. → [D1-019](../questiones/d1-sdlc-automation/D1-019.md)

<a id="l072"></a>
## ⬜ 72. [DVA] Elastic Beanstalk - Deployment Modes · 12min
- **All at once** — простій, найшвидше.
- **Rolling** — батчами, зменшена ємність, без нових ресурсів. → [D2-040](../questiones/d2-configuration-management-iac/D2-040.md)
- **Rolling with additional batch** — повна ємність, тимчасові нові інстанси.
- **Immutable** — нова тимчасова ASG, найбезпечніше, швидкий rollback.
- **Traffic splitting** — canary: частина трафіку на нову ASG на заданий час.
- **Blue/Green** — нове середовище + **Swap environment URLs (CNAME)** або Route 53 weighted. → [D1-040](../questiones/d1-sdlc-automation/D1-040.md)

<a id="l073"></a>
## ⬜ 73. [DVA] Elastic Beanstalk - Deployment Modes Hands On · 9min
Практика deployment modes і swap CNAME.

<a id="l074"></a>
## ⬜ 74. Elastic Beanstalk - Extras · 3min
- **.ebextensions** (`*.config`): `option_settings`, `resources`, `packages`, `files`, `commands` (до розпакування), **`container_commands`** (після, `leader_only`). → [D2-035](../questiones/d2-configuration-management-iac/D2-035.md), [D2-049](../questiones/d2-configuration-management-iac/D2-049.md)
- **Worker + `cron.yaml`** — періодичні задачі.
- **Beanstalk під капотом — CloudFormation**.
- **Platform hooks** (`.platform/hooks/prebuild|predeploy|postdeploy`) для AL2/AL2023.
- **Managed platform updates** — автоматичне оновлення платформи у maintenance window.
- **Docker / ECS платформа** для непідтримуваних мов. → [D2-043](../questiones/d2-configuration-management-iac/D2-043.md)

<a id="l075"></a>
## ⬜ 75. [DVA] Serverless Application Model (SAM) - Overview · 4min
- **AWS SAM** — фреймворк для serverless поверх CloudFormation (`Transform: AWS::Serverless-2016-10-31`).
- Ресурси: `AWS::Serverless::Function`, `::Api`, `::SimpleTable`.
- CLI: `sam build`, `sam package`, `sam deploy`, `sam local invoke`, `sam sync`.

<a id="l076"></a>
## ⬜ 76. [DVA] Serverless Application Model (SAM) with CodeDeploy · 10min
- **`AutoPublishAlias`** — нова версія + alias при кожному деплої.
- **`DeploymentPreference`**: `Type` (Canary10Percent5Minutes, Linear…, AllAtOnce), `Alarms`, `Hooks` (PreTraffic/PostTraffic). → [D2-005](../questiones/d2-configuration-management-iac/D2-005.md)
- Під капотом — CodeDeploy.

<a id="l077"></a>
## ⬜ 77. [DVA] Cloud Development Kit (CDK) - Overview · 5min
- **AWS CDK** — IaC мовами програмування (TS, Python, Java, C#, Go) → `cdk synth` генерує CloudFormation.
- **Construct levels**: **L1** (`Cfn*`), **L2** (високорівневі з дефолтами), **L3 / patterns**. → [D2-006](../questiones/d2-configuration-management-iac/D2-006.md)
- `cdk bootstrap`, `cdk deploy`, `cdk diff`, `cdk destroy`.
- **Aspects**, **assertions** (тести). → [D2-018](../questiones/d2-configuration-management-iac/D2-018.md), [D1-032](../questiones/d1-sdlc-automation/D1-032.md)
- **CDK Pipelines** — самооновлюваний пайплайн. → [D2-020](../questiones/d2-configuration-management-iac/D2-020.md)

<a id="l078"></a>
## ⬜ 78. [DVA] Cloud Development Kit (CDK) - Hands On · 12min
Практика: CDK app, stacks, constructs, bootstrap.

<a id="l079"></a>
## ⬜ 79. [DVA] Step Functions - Overview · 5min
- **AWS Step Functions** — оркестрація workflow як state machine (JSON **Amazon States Language**).
- **States**: Task, Choice, Wait, Parallel, Map, Pass, Succeed, Fail.
- **Error handling**: `Retry`, `Catch`.
- **Standard** (до 1 року, exactly-once, історія) vs **Express** (до 5 хв, високий обсяг; sync/async). → [D5-010](../questiones/d5-incident-event-response/D5-010.md)
- **Wait for task token** (`.waitForTaskToken`) — людське схвалення / зовнішня система.
- **Distributed Map** — мільйони паралельних ітерацій. → [D2-022](../questiones/d2-configuration-management-iac/D2-022.md)

<a id="l080"></a>
## ⬜ 80. [DVA] Step Functions - Hands On · 6min
Практика: створення state machine, перегляд execution history (аудит). → [D5-031](../questiones/d5-incident-event-response/D5-031.md)

<a id="l081"></a>
## ⬜ 81. [DVA] Step Functions - Invoke Lambda - Hands On · 5min
- **Service integrations**: Request-Response, **Run a Job (.sync)**, Wait for callback (`.waitForTaskToken`).
- Інтеграції з 200+ сервісами без Lambda (SDK integrations).

<a id="l082"></a>
## ⬜ 82. [DVA] AppConfig - Overview · 3min
- **AWS AppConfig** (частина SSM) — керування конфігурацією і **feature flags** без передеплою коду.
- **Validators** (JSON Schema або Lambda), **deployment strategies** (поступова розкатка), **rollback за CloudWatch alarm**.
- Джерела: hosted configuration, Parameter Store, S3, Secrets Manager…

<a id="l083"></a>
## ⬜ 83. [SOA] Systems Manager (SSM) - Overview · 4min
- **AWS Systems Manager (SSM)** — керування флотом EC2 і on-prem у масштабі.
- **SSM Agent** — встановлений на Amazon Linux і багатьох Windows AMI; потребує **IAM ролі** (`AmazonSSMManagedInstanceCore`) і мережевого доступу до SSM endpoints.
- **Managed node** — інстанс, що бачить SSM.

<a id="l084"></a>
## ⬜ 84. [SOA] Start EC2 Instances with SSM Agent - Hands On · 4min
Практика: роль `AmazonSSMManagedInstanceCore` → інстанс з'являється в Fleet Manager.

<a id="l085"></a>
## ⬜ 85. [SOA] AWS Tags & SSM Resource Groups · 4min
- **Tags** — key/value для ресурсів; основа групування, автоматизації, ABAC, cost allocation.
- **Resource Groups** — групи ресурсів за тегами/CloudFormation стеком для масових дій SSM.

<a id="l086"></a>
## ⬜ 86. [SOA] SSM Documents & SSM Run Command · 12min
- **SSM Document** — JSON/YAML з параметрами й діями; типи: Command, Automation, Policy, Session, Package…
- **Run Command** — виконати Command document на багатьох інстансах; **rate control** (concurrency) і **error control** (поріг помилок); вихід у S3/CloudWatch Logs; без SSH.
- Інтеграція з EventBridge і SNS.

<a id="l087"></a>
## ⬜ 87. [SOA] SSM Automations · 7min
- **SSM Automation** — runbooks (Automation documents) для дій над ресурсами (stop, CreateImage, snapshots).
- Запуск: консоль/CLI, **EventBridge**, **maintenance windows**, **AWS Config remediation**.
- Кроки: `aws:executeAwsApi`, `aws:runCommand`, `aws:executeScript`, **`aws:approve`**, `aws:branch`. → [D5-019](../questiones/d5-incident-event-response/D5-019.md)

<a id="l088"></a>
## ⬜ 88. [SAA/DVA/SOA] SSM Parameter Store · 4min
- **Parameter Store** — ієрархічне сховище (`/app/prod/db-url`); **String / StringList / SecureString** (KMS).
- **Standard** (4 KB, безкоштовно) vs **Advanced** (8 KB, **parameter policies** — expiration, notification; cross-account sharing). → [D6-033](../questiones/d6-security-compliance/D6-033.md)
- Версіонування; IAM на шляхи; інтеграція з CloudFormation і Secrets Manager (`/aws/reference/secretsmanager/…`).
- **Public parameters** — найновіші AMI AWS (`/aws/service/ami-amazon-linux-latest/…`).

<a id="l089"></a>
## ⬜ 89. [SAA/DVA/SOA] SSM Parameter Store - Hands On · 7min
Практика: `get-parameters-by-path --recursive --with-decryption`.

<a id="l090"></a>
## ⬜ 90. [SOA] SSM Patch Manager and Maintenance Windows · 5min
- **Patch Manager** — автоматичний патчинг ОС і застосунків.
- **Patch baseline** — які патчі схвалено (AWS predefined або custom; auto-approval через N днів; власні **Sources**-репозиторії). → [D2-036](../questiones/d2-configuration-management-iac/D2-036.md)
- **Patch group** — тег `Patch Group`; одна група → один baseline.
- **`AWS-RunPatchBaseline`** — Scan або Install.
- **Maintenance window** — розклад, targets, tasks (Run Command, Automation, Lambda, Step Functions). → [D6-047](../questiones/d6-security-compliance/D6-047.md)
- Комплаєнс патчів — SSM Compliance / AWS Config.

<a id="l091"></a>
## ⬜ 91. [SOA] SSM Patch Manager and Maintenance Windows - Hands On · 5min
Практика: baseline + maintenance window.

<a id="l092"></a>
## ⬜ 92. [SOA] SSM Session Manager · 3min
- **Session Manager** — shell/порт-форвардинг без SSH, bastion і відкритого порту 22; аудит у CloudTrail, логи сесій у S3/CloudWatch Logs; IAM контроль (за тегами).

<a id="l093"></a>
## ⬜ 93. [SOA] SSM Session Manager - Hands On · 2min
Практика Session Manager.

<a id="l094"></a>
## ⬜ 94. [SOA] SSM Cleanup · 1min
Без визначень (прибирання ресурсів).

<a id="l095"></a>
## ⬜ 95. SSM Default Host Management Configuration (DHMC) · 2min
- **Default Host Management Configuration (DHMC)** — SSM автоматично керує **всіма** EC2 акаунта/регіону без instance profile; потрібні **IMDSv2** і SSM Agent ≥ 3.2.582. → [D2-013](../questiones/d2-configuration-management-iac/D2-013.md)

<a id="l096"></a>
## ⬜ 96. SSM Default Host Management Configuration (DHMC) - Hands On · 5min
Практика DHMC.

<a id="l097"></a>
## ⬜ 97. SSM Hybrid Environments · 2min
- **Hybrid environments** — on-prem сервери і ВМ інших хмар у SSM.
- **Hybrid activation**: **activation code + activation ID**, IAM **service role**, ліміт кількості реєстрацій; ID інстансів `mi-…`. → [D2-004](../questiones/d2-configuration-management-iac/D2-004.md)
- **Advanced-instances tier** — для Session Manager на on-prem і понад 1000 серверів.

<a id="l098"></a>
## ⬜ 98. SSM Hybrid Environments - Hands On · 3min
Практика hybrid activation.

<a id="l099"></a>
## ⬜ 99. SSM with IoT Greengrass · 2min
- **SSM + IoT Greengrass** — керування IoT edge-пристроями (Greengrass core devices) через SSM Agent як Greengrass component.

<a id="l100"></a>
## ⬜ 100. SSM Automations - Use Cases · 2min
- Типові **Automation use cases**: прибрати неактивні ресурси, патчити **golden AMI**, **stop/start за розкладом**, відновлення інстансу (`AWSSupport-ExecuteEC2Rescue`), remediation для Config, `AWS-RestartEC2Instance` для retirement. → [D5-006](../questiones/d5-incident-event-response/D5-006.md)

<a id="l101"></a>
## ⬜ 101. SSM Compliance · 1min
- **SSM Compliance** — зведений статус патчів і State Manager associations; кастомні дані комплаєнсу; експорт через Resource Data Sync.

<a id="l102"></a>
## ⬜ 102. SSM OpsCenter · 2min
- **SSM OpsCenter** — **OpsItems** (операційні інциденти) з контекстом: ресурс, події, runbooks для вирішення; створюються з EventBridge і CloudWatch alarms.

<a id="l103"></a>
## ⬜ 103. SSM Session Manager with VPC Endpoints · 2min
- **Session Manager у приватній підмережі** — VPC interface endpoints: `ssm`, `ssmmessages`, `ec2messages` (+ `s3`/`logs`/`kms` для логування сесій).


---
⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)
