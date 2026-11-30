# 💡 Поради до іспиту DOP-C02

⬅️ [Головна](README.md) · 🪤 [Трюкові питання](tricky-questions.md) · ❓ [Типові питання](typical-questions.md)

## Формат

- **75 питань** (65 оцінюються + 10 неоцінюваних, ви не знаєте, які), **180 хвилин**, прохідний бал **750/1000**.
- Типи: одна відповідь з 4, або «оберіть 2/3» з 5–6. Частковий бал за multi-select **не дають**.
- Неправильна відповідь не штрафується → **ніколи не залишайте питання без відповіді**.
- Ваги доменів: SDLC 22% · IaC 17% · Security 17% · Resilience 15% · Monitoring 15% · Incident 14%.
- Мова іспиту — англійська; кандидати, для яких англійська не рідна, можуть попросити **ESL +30 хвилин** (accommodation в акаунті сертифікації — оформіть **до** бронювання).

## Тайм-менеджмент

- ~2.4 хв на питання. Довгі сценарії (300+ слів) — норма.
- **Перший прохід:** відповідайте одразу, якщо впевнені ≥ 70%; інакше — найкраща здогадка + **Flag for review**.
- **Другий прохід:** лише позначені. Не змінюйте відповідь без конкретної причини — перша інтуїція частіше вірна.
- Залиште 15 хвилин на кінець.

## Як читати питання

1. **Спершу останнє речення** — критерій вибору.
2. Слова-критерії і що вони означають:

| Слово в питанні | Що обирати |
|---|---|
| LEAST operational overhead / effort | керовані сервіси, вбудовані функції, managed rules, мінімум коду |
| MOST cost-effective | serverless, Spot, scheduled scaling, S3 + Athena, pilot light замість warm standby |
| MOST secure | тимчасові креденшели (ролі, OIDC), шифрування CMK, least privilege, приватні endpoints |
| minimal downtime / zero downtime | blue/green, rolling з додатковим батчем, immutable, read replica + promote |
| fewest changes / minimal refactoring | не міняйте архітектуру (Aurora Global замість DynamoDB, Fargate замість Lambda) |
| near real-time / automatically | EventBridge, а не cron/polling |
| regardless of how resources are created | SCP / CloudFormation Hooks / Config (а не перевірки в пайплайні) |
| existing and future | Config rule + auto-remediation, StackSets auto-deployment, State Manager по тегах |
| auditable | CloudTrail, Step Functions history, Config timeline |

3. **«Select two/three»**: правильні відповіді зазвичай **доповнюють одна одну** (не дві альтернативи одного й того самого). Якщо два варіанти — взаємовиключні альтернативи одного кроку, правильний лише один з них.

## Ліміти, які вирішують питання

| Що | Число |
|---|---|
| Lambda timeout | 15 хв |
| Lambda payload sync / async | 6 MB / 256 KB (перевірте актуальний ліміт async у документації) |
| API Gateway integration timeout | 29 с (Regional/private REST можна збільшити) |
| SQS повідомлення | 256 KB (більше — S3 + посилання) |
| SQS retention | 1 хв – 14 днів (default 4 дні) |
| Step Functions Standard / Express | до 1 року / до 5 хв |
| CodeBuild timeout | до 8 год |
| CodeBuild report retention | 30 днів |
| CloudWatch metrics retention | 15 міс. |
| CloudWatch Logs retention | від 1 дня до безстроково |
| CloudTrail Event history (без trail) | 90 днів, лише management events |
| Kinesis Data Streams retention | 24 год (default) – 365 днів |
| DynamoDB Streams | 24 год, ≤ 2 споживачі на шард |
| ASG lifecycle hook timeout | default 1 год (до 48 год з heartbeat) |
| CloudFormation custom resource без відповіді | ~1 год |
| SCIM token Identity Center | 1 рік |
| Parameter Store Standard / Advanced | 4 KB / 8 KB, Advanced — cross-account sharing |
| ECR basic scan | on-push / manual, лише ОС |
| Health check grace period ASG | default 300 с |
| AWS managed KMS key | не шариться cross-account |
| SCP | не діє на management-акаунт |

## Назви, які плутають

| Плутанина | Правда |
|---|---|
| AWS Artifact vs CodeArtifact | Artifact — compliance-звіти; CodeArtifact — пакети |
| CloudWatch Events vs EventBridge | те саме (стара/нова назва) |
| Logs Insights vs Contributor Insights vs Container Insights vs Metrics Insights | запити по логах / топ-N / метрики контейнерів / SQL по метриках |
| Inspector vs GuardDuty vs Macie vs Detective | вразливості / загрози / PII / розслідування |
| Reserved vs Provisioned concurrency | ліміт / прогріті середовища |
| Zonal shift vs zonal autoshift | ви ініціюєте / AWS ініціює |
| Switchover vs failover (Aurora Global) | планово без втрат / аварійно з можливою втратою |
| Task role vs execution role (ECS) | права застосунку / права агента (pull образу, логи, секрети) |
| Execution role vs resource policy (Lambda) | що функція робить / хто може її викликати |
| `aws:RequestTag` vs `aws:ResourceTag` vs `aws:PrincipalTag` | тег у запиті / тег ресурсу / тег викликача |
| Canary vs Linear | 2 кроки / рівні кроки |
| Rolling vs Immutable (Beanstalk) | ті самі інстанси батчами / нова ASG |
| commands vs container_commands (.ebextensions) | до розпакування / після, з leader_only |
| Organization trail vs trail у кожному акаунті | один trail на всю організацію |

## Стратегія підготовки (4–6 тижнів)

1. **Тиждень 1–2:** гайди доменів [1](guides/d1-sdlc-automation.md) і [2](guides/d2-configuration-management-iac.md) (39% іспиту) + питання цих доменів.
2. **Тиждень 3:** [Домен 6](guides/d6-security-compliance.md) — IAM-логіка дає найбільше «відсіву».
3. **Тиждень 4:** домени [3](guides/d3-resilient-cloud-solutions.md), [4](guides/d4-monitoring-logging.md), [5](guides/d5-incident-event-response.md).
4. **Тиждень 5:** усі питання повторно **без підглядання**; помилки → читати [каталог пасток](tricky-questions.md).
5. **Тиждень 6:** повні пробні тести на час (75 питань / 180 хв). Ціль — стабільно ≥ 80%.

**Практика важливіша за читання:** хоча б раз руками зробіть CodePipeline з CodeBuild + CodeDeploy blue/green, StackSet на OU, Config rule з auto-remediation, EventBridge cross-account rule, SCP з Deny-умовою.

## ⚠️ Про дампи

Ці питання — **тренувальні** (стиль Tutorials Dojo / Udemy practice tests), а не справжні питання іспиту. Частина старих питань (OpsWorks, Inspector Classic, «EFS через S3») відображає застарілі практики — у розборах це позначено тегом [legacy](tricky-questions.md#trap-legacy). Завчати відповіді не має сенсу: на іспиті формулювання будуть інші. Вчіть **чому** — саме для цього тут розбори.

## Корисні офіційні ресурси

- [Exam guide DOP-C02](https://docs.aws.amazon.com/aws-certification/latest/examguides/devops-engineer-professional-02.html)
- AWS Skill Builder — офіційний practice question set і Exam Prep курс
- AWS Well-Architected Framework (Reliability, Operational Excellence, Security pillars)
