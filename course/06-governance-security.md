# 6. Governance, безпека, завершення курсу (лекції 210–242)

⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)

<a id="l210"></a>
## ⬜ 210. AWS Organizations - Overview · 6min
- **AWS Organizations** — керування багатьма акаунтами: **management account**, **member accounts**, **OU**.
- **Consolidated billing**, спільні знижки (RI/Savings Plans).
- **Delegated administrator** — member-акаунт керує сервісом (Config, GuardDuty, Security Hub, StackSets…) замість management.
- **Trusted access** — дозвіл сервісу діяти в організації.
- **Tag policies**, **backup policies**, **AI opt-out policies**, **declarative policies**.

<a id="l211"></a>
## ⬜ 211. AWS Organizations - Service Control Policies (SCPs) · 4min
- **SCP (Service Control Policy)** — максимальні межі прав для акаунтів/OU; **не надає** прав.
- Не діє на **management-акаунт** і **service-linked roles**. → [D6-009](../questiones/d6-security-compliance/D6-009.md)
- **Deny list** (FullAWSAccess + Deny) vs **allow list** (прибрати FullAWSAccess). → [D6-027](../questiones/d6-security-compliance/D6-027.md)
- Успадкування: ефективні права = перетин SCP на всіх рівнях. → [D6-001](../questiones/d6-security-compliance/D6-001.md)
- **RCP (Resource Control Policy)** — аналог для ресурсів (S3, KMS, SQS, Secrets Manager, STS).

<a id="l212"></a>
## ⬜ 212. AWS Control Tower - Overview · 4min
- **AWS Control Tower** — автоматизоване налаштування **landing zone** за best practices поверх Organizations.
- **Controls (guardrails)**: **preventive** (SCP), **detective** (Config rules), **proactive** (CloudFormation hooks); mandatory / strongly recommended / elective.
- **Dashboard** комплаєнсу.

<a id="l213"></a>
## ⬜ 213. [SOA] AWS Control Tower - Hands On · 7min
Практика Control Tower.

<a id="l214"></a>
## ⬜ 214. AWS Control Tower - Landing Zones · 2min
- **Landing zone**: management account, **Log Archive** account, **Audit** account; OU Security і Sandbox; IAM Identity Center; організаційний CloudTrail і Config.
- **Drift** landing zone (зміни поза Control Tower) → repair / re-register. → [D2-033](../questiones/d2-configuration-management-iac/D2-033.md)

<a id="l215"></a>
## ⬜ 215. AWS Control Tower - Account Factory & Migrating Accounts · 3min
- **Account Factory** — створення акаунтів через **Service Catalog** продукт.
- **Enrolling existing account** — роль **AWSControlTowerExecution** в акаунті. → [D2-001](../questiones/d2-configuration-management-iac/D2-001.md)
- **Account Factory Customization (AFC)** — blueprints. → [D2-030](../questiones/d2-configuration-management-iac/D2-030.md)
- Переміщення акаунтів між організаціями/OU.

<a id="l216"></a>
## ⬜ 216. Customizations for AWS Control Tower (CfCT) · 3min
- **Customizations for AWS Control Tower (CfCT)** — рішення AWS: CloudFormation шаблони + SCP з Git/S3 → CodePipeline → StackSets/SCP при **lifecycle events** (`CreateManagedAccount`…). → [D2-021](../questiones/d2-configuration-management-iac/D2-021.md)

<a id="l217"></a>
## ⬜ 217. AWS Control Tower - Config Integration · 2min
- Control Tower **використовує AWS Config** для detective controls; кастомізація recorder (виключити типи ресурсів) — підтримується в налаштуваннях landing zone.

<a id="l218"></a>
## ⬜ 218. AWS Control Tower - Account Factory for Terraform · 2min
- **Account Factory for Terraform (AFT)** — GitOps-пайплайн створення й кастомізації акаунтів через Terraform.

<a id="l219"></a>
## ⬜ 219. [SAA/SOA] IAM Identity Center - Overview · 7min
- **IAM Identity Center** (колись AWS SSO) — єдиний вхід у всі акаунти організації та SaaS-застосунки.
- **Identity source**: вбудований, Active Directory, зовнішній IdP (SAML 2.0 + **SCIM**). → [D6-037](../questiones/d6-security-compliance/D6-037.md)
- **Permission sets** — набори IAM-політик, що стають ролями в акаунтах; **assignments** (user/group → account → permission set).

<a id="l220"></a>
## ⬜ 220. IAM Identity Center - Extras · 4min
- **Attributes for Access Control (ABAC)** — атрибути користувача як `aws:PrincipalTag`. → [D6-017](../questiones/d6-security-compliance/D6-017.md)
- **Delegated administrator** Identity Center (`AWSSSOMemberAccountAdministrator`). → [D6-011](../questiones/d6-security-compliance/D6-011.md)
- **Organization instance vs account instance**. → [D6-036](../questiones/d6-security-compliance/D6-036.md)
- Multi-factor authentication, session duration.

<a id="l221"></a>
## ⬜ 221. AWS Web Application Firewall (AWS WAF) · 6min
- **AWS WAF** — L7 файрвол: **web ACL**, rules (IP sets, geo match, SQLi/XSS, size, regex, **rate-based**), **managed rule groups** (AWS, Marketplace; Bot Control, ATP, **Anti-DDoS**).
- Розгортання на: ALB, API Gateway, CloudFront, AppSync, Cognito, App Runner, Verified Access.
- Логи — CloudWatch Logs, S3, Firehose. → [D6-045](../questiones/d6-security-compliance/D6-045.md)

<a id="l222"></a>
## ⬜ 222. [SAA] AWS Firewall Manager - Overview · 3min
- **AWS Firewall Manager** — централізовано застосовує по організації: WAF, Shield Advanced, Security Groups, Network Firewall, Route 53 Resolver DNS Firewall, сторонні файрволи; нові акаунти/ресурси — автоматично. Потребує Organizations і AWS Config.

<a id="l223"></a>
## ⬜ 223. AWS Firewall Manager - Policies · 2min
- **Типи політик FMS**: WAF, Shield Advanced, **security group** (common, content audit, usage audit), Network Firewall, DNS Firewall, NACL. → [D6-040](../questiones/d6-security-compliance/D6-040.md)

<a id="l224"></a>
## ⬜ 224. [SAA/SOA] Amazon GuardDuty - Overview · 3min
- **Amazon GuardDuty** — інтелектуальне виявлення загроз (ML, threat intel).
- Джерела: **CloudTrail management events**, **VPC Flow Logs**, **DNS logs** (без увімкнення вами) + опційні: S3, EKS audit, Runtime, Malware, RDS login, Lambda network.
- Findings → **EventBridge**. → [D6-043](../questiones/d6-security-compliance/D6-043.md)

<a id="l225"></a>
## ⬜ 225. Amazon GuardDuty - Advanced · 7min
- **Multi-account**: administrator (delegated) + members; auto-enable для нових акаунтів.
- **Trusted IP lists / threat lists**, **suppression rules**.
- **Finding types** формат `ThreatPurpose:ResourceType/ThreatFamily` (наприклад, `Recon:EC2/Portscan`, `CryptoCurrency:EC2/BitcoinTool`).
- **Malware Protection**, **Runtime Monitoring**.

<a id="l226"></a>
## ⬜ 226. Amazon GuardDuty - CloudFormation Integration · 1min
- **GuardDuty + CloudFormation** — `AWS::GuardDuty::Detector` падає, якщо детектор уже є → custom resource. → [D2-034](../questiones/d2-configuration-management-iac/D2-034.md)

<a id="l227"></a>
## ⬜ 227. Amazon Detective · 1min
- **Amazon Detective** — розслідування: **behavior graph** з VPC Flow Logs, CloudTrail, GuardDuty, EKS audit; візуалізація зв'язків і кореневих причин. → [D6-039](../questiones/d6-security-compliance/D6-039.md)

<a id="l228"></a>
## ⬜ 228. [SAA/SOA] Amazon Inspector - Overview · 2min
- **Amazon Inspector** — безперервне сканування вразливостей: **EC2** (через SSM Agent або agentless), **ECR образи**, **Lambda** (код і пакети).
- **CVE**, **network reachability**, **risk score**; findings → Security Hub, EventBridge. → [D6-008](../questiones/d6-security-compliance/D6-008.md)

<a id="l229"></a>
## ⬜ 229. Amazon Inspector - EC2 Setup · 1min
- **Inspector для EC2** потребує SSM Agent + роль (або agentless scanning через EBS snapshots).

<a id="l230"></a>
## ⬜ 230. [SOA] EC2 Instance Migration using AMIs · 5min
- **Міграція EC2 через AMI**: створити AMI (зі снапшотами EBS) → **copy AMI** в інший регіон/акаунт (з перешифруванням KMS) → запуск; **share AMI** (launch permissions). → [D6-053](../questiones/d6-security-compliance/D6-053.md)

<a id="l231"></a>
## ⬜ 231. [CCP/SAA/SOA] AWS Trusted Advisor - Overview · 3min
- **AWS Trusted Advisor** — перевірки: **cost optimization**, **performance**, **security**, **fault tolerance**, **service limits**, operational excellence.
- Повний набір — Business/Enterprise Support; **Trusted Advisor Priority**; refresh через API, події в EventBridge. → [D5-019](../questiones/d5-incident-event-response/D5-019.md)

<a id="l232"></a>
## ✅ 232. AWS Trusted Advisor - Architectures · 1min
- **Trusted Advisor архітектури**: EventBridge (зміни статусу перевірки) → Lambda/SNS; моніторинг лімітів сервісів → CloudWatch metrics → alarm.

<a id="l233"></a>
## ✅ 233. AWS Secrets Manager · 2min
- **AWS Secrets Manager** — секрети з **автоматичною ротацією** (Lambda), нативна інтеграція з RDS/Aurora/Redshift/DocumentDB; шифрування KMS; **multi-region secrets** (реплікація).
- Ротація: **single user** vs **alternating users**. → [D6-044](../questiones/d6-security-compliance/D6-044.md)
- Parameter Store vs Secrets Manager: ротація й cross-region — Secrets Manager.

<a id="l234"></a>
## ✅ 234. AWS Secrets Manager - Hands On · 4min
Практика Secrets Manager.

<a id="l235"></a>
## ✅ 235. AWS Tag Editor · 1min
- **Tag Editor** — пошук і масове тегування ресурсів у кількох регіонах.

<a id="l236"></a>
## ✅ 236. Amazon QuickSight · 1min
- **Amazon QuickSight (Quick Sight)** — serverless BI: дашборди, **SPICE** (in-memory engine), джерела: Athena, RDS, Redshift, S3… → [D4-005](../questiones/d4-monitoring-logging/D4-005.md)

<a id="l237"></a>
## ⬜ 237. [SAA] AWS Glue · 4min
- **AWS Glue** — serverless ETL; **Glue Data Catalog** (метадані таблиць для Athena/Redshift Spectrum/EMR); **crawlers** (автовизначення схеми); Glue jobs (Spark); конвертація CSV → Parquet.

<a id="l238"></a>
## ✅ 238. Exam Walkthrough and Signup · 5min
Без визначень. Формат: 75 питань, 180 хв, 750/1000 → [exam-tips](../exam-tips.md).

<a id="l239"></a>
## ✅ 239. Save 50% on your AWS Exam Cost! · 1min
Без визначень (знижка 50% після здачі попереднього іспиту AWS).

<a id="l240"></a>
## ✅ 240. Get an Extra 30 Minutes on your AWS Exam - Non Native English Speakers only · 1min
- **ESL +30 хвилин** — accommodation для не-носіїв англійської; оформити в акаунті AWS Certification **до** бронювання. → [exam-tips](../exam-tips.md)

<a id="l241"></a>
## ✅ 241. Next Steps - AWS Certified DevOps Engineer Professional · 1min
Без визначень.

<a id="l242"></a>
## ⬜ 242. AWS Certification Paths · 6min
Без визначень (шляхи сертифікації AWS).


---
⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)
