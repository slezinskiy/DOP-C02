# Domain 6: Security and Compliance

**Безпека та відповідність** · вага на іспиті DOP-C02: **17%** · питань у цій добірці: **53**

📖 Теорія та шпаргалка: [guides/d6-security-compliance.md](../../guides/d6-security-compliance.md) · ⬅️ [Усі домени](../README.md)

| # | Тема (суть) | Тип | Пастка |
|---|---|---|---|
| [D6-001](D6-001.md) | effective permissions = перетин SCP (на всіх рівнях: root | single | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-002](D6-002.md) | GitHub Actions без ключів | single | [almost](../../tricky-questions.md#trap-almost) |
| [D6-003](D6-003.md) | VPC Flow Logs default format показує IP інтерфейсу; для secondary IP (поди VPC CNI) — custom format з pkt-s… | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D6-004](D6-004.md) | делегування створення ролей без ескалації | single | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-005](D6-005.md) | cross-account pull з ECR приватно: у production VPC — ECR interface endpoints (api + dkr) + S3 gateway endp… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D6-006](D6-006.md) | виявлення шкідливої мережевої активності Lambda → GuardDuty Lambda Protection + EventBridge. | single | — |
| [D6-007](D6-007.md) | prod — ReadOnly для групи; аварійний доступ — окремий permission set для призначеного інженера (assume pipe… | single | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-008](D6-008.md) | ECR enhanced scanning (Amazon Inspector) з continuous scanning — пересканування при нових CVE; підтримує ОС… | single | — |
| [D6-009](D6-009.md) | SCP не діють на management-акаунт! Тому для обмеження в management-акаунті — окремий permission set з expli… | single | [limits](../../tricky-questions.md#trap-limits) |
| [D6-010](D6-010.md) | IAM Access Analyzer — регіональний: аналізатор з zone of trust = organization у кожному з 4 регіонів (з del… | select 2 | [scope](../../tricky-questions.md#trap-scope) |
| [D6-011](D6-011.md) | делегування IAM Identity Center: organization instance у management-акаунті | select 3 | [almost](../../tricky-questions.md#trap-almost) |
| [D6-012](D6-012.md) | least privilege: Action: ec2:StopInstances, Resource: arn:aws:ec2:*:*:instance/*, Condition ec2:ResourceTag… | select 3 | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-013](D6-013.md) | анонімізація в prod-акаунті до експорту: Macie знаходить PII | select 2 | — |
| [D6-014](D6-014.md) | CloudWatch Logs data protection policy з custom data identifier (regex) маскує значення; щоб бачити оригіна… | single | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-015](D6-015.md) | Config conformance pack з s3-bucket-ssl-requests-only по організації + автоматична remediation (SSM), що до… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D6-016](D6-016.md) | Security Hub CSPM: central configuration / declarative policy на root (однакові стандарти, нові акаунти/рег… | select 2 | [scope](../../tricky-questions.md#trap-scope) |
| [D6-017](D6-017.md) | ABAC: ec2:ResourceTag/costCenter == ${aws:PrincipalTag/costCenter}. | single | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-018](D6-018.md) | cross-account AWS Backup copy: (1) source KMS key policy дозволяє акаунту-отримувачу; (2) destination vault… | select 2 | [direction](../../tricky-questions.md#trap-direction) |
| [D6-019](D6-019.md) | Macie custom data identifier (regex) для пропрієтарного формату; staging bucket | single | — |
| [D6-020](D6-020.md) | Config restricted-ssh з тригером configuration change (не periodic) у кожному workload-акаунті + auto-remed… | single | [polling](../../tricky-questions.md#trap-polling) |
| [D6-021](D6-021.md) | класичний патерн permissions boundary: дозволити iam:CreateRole/PutRolePolicy/... лише з умовою iam:Permiss… | single | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-022](D6-022.md) | private API Gateway → resource policy з aws:SourceVpc (або aws:SourceVpce). | single | — |
| [D6-023](D6-023.md) | EKS Pod Identity вимагає Pod Identity Agent add-on на нодах і доступ до EKS Auth API (eks-auth:AssumeRoleFo… | single | — |
| [D6-024](D6-024.md) | KMS multi-Region keys — однаковий key ID і матеріал у кількох регіонах; шифруєш в одному, розшифровуєш в ін… | single | — |
| [D6-025](D6-025.md) | mTLS в API Gateway: truststore (PEM з CA сертифікатом) у версіонованому S3 + custom domain; клієнтські серт… | select 2 | — |
| [D6-026](D6-026.md) | окремі unapproved/approved ECR репо; scan on push; EventBridge «ECR Image Scan» | select 2 | — |
| [D6-027](D6-027.md) | SCP allow-list: SCP Allow не додаються, а перетинаються по ієрархії. Треба: на новій OU замінити FullAWSAcc… | single | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-028](D6-028.md) | Config ec2-imdsv2-check + auto-remediation (SSM runbook, що перевіряє HttpTokens і термінує). | single | — |
| [D6-029](D6-029.md) | превентивно незалежно від інструменту | single | [scope](../../tricky-questions.md#trap-scope) |
| [D6-030](D6-030.md) | захист від крадіжки креденшелів інстансу: SCP Deny, якщо aws:Ec2InstanceSourceVpc ≠ aws:SourceVpc або aws:E… | single | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-031](D6-031.md) | Config custom Lambda rule: resource policy Lambda має дозволяти config.amazonaws.com викликати функцію. | single | [direction](../../tricky-questions.md#trap-direction) |
| [D6-032](D6-032.md) | зменшити витрати Macie: виключити перевірені бакети (CloudTrail архіви) + scope job на об'єкти, змінені піс… | select 2 | — |
| [D6-033](D6-033.md) | cross-account Parameter Store: параметр advanced tier (лише advanced можна шарити), спільний доступ через A… | select 3 | [limits](../../tricky-questions.md#trap-limits) |
| [D6-034](D6-034.md) | Config alb-waf-enabled + auto-remediation SSM Automation (асоціювати web ACL). | single | [overhead](../../tricky-questions.md#trap-overhead) |
| [D6-035](D6-035.md) | endpoint policy з aws:PrincipalOrgPaths працює, лише якщо запит автентифікований | select 2 | — |
| [D6-036](D6-036.md) | те саме, що D6-011: organization instance | select 3 | [almost](../../tricky-questions.md#trap-almost) |
| [D6-037](D6-037.md) | SCIM access token в IAM Identity Center діє 1 рік | single | [limits](../../tricky-questions.md#trap-limits) |
| [D6-038](D6-038.md) | обмеження регіонів | select 2 | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-039](D6-039.md) | GuardDuty EKS Audit Log Monitoring (виявлення) + Amazon Detective (розслідування, behavior graph, візуаліза… | single | — |
| [D6-040](D6-040.md) | фільтрація за доменами + захист від hard-coded IP | single | [scope](../../tricky-questions.md#trap-scope) |
| [D6-041](D6-041.md) | SCP Deny s3:PutObject при StringNotEquals s3:x-amz-server-side-encryption = aws:kms. | single | [iam-logic](../../tricky-questions.md#trap-iam-logic) |
| [D6-042](D6-042.md) | Config ec2-instance-profile-attached + auto-remediation (SSM, перевіряє поточний стан і прикріплює профіль,… | single | — |
| [D6-043](D6-043.md) | port scan з EC2 → GuardDuty finding (Recon:EC2/Portscan) → EventBridge → SNS. | single | — |
| [D6-044](D6-044.md) | Secrets Manager rotation: single user — короткий проміжок, коли старий пароль вже не діє; alternating users… | single | [almost](../../tricky-questions.md#trap-almost) |
| [D6-045](D6-045.md) | розподілений HTTP flood з тисяч IP нижче rate limit | single | — |
| [D6-046](D6-046.md) | (Inspector Classic, legacy) — створити EC2 з AMI, тегувати, запустити assessment, термінувати; оркестрація … | single | [legacy](../../tricky-questions.md#trap-legacy) |
| [D6-047](D6-047.md) | внутрішні репозиторії → custom patch baseline (з Sources) + maintenance window з AWS-RunPatchBaseline. | single | — |
| [D6-048](D6-048.md) | новачки створюють лише стандартизовані ресурси | single | — |
| [D6-049](D6-049.md) | Config managed rule encrypted-volumes + EventBridge (Config Rules Compliance Change) для сповіщень. | single | [almost](../../tricky-questions.md#trap-almost) |
| [D6-050](D6-050.md) | ліцензії per-socket/per-core | single | — |
| [D6-051](D6-051.md) | дубль D5-019: Trusted Advisor → EventBridge → Lambda → SSM Automation з aws:approve. | single | — |
| [D6-052](D6-052.md) | RDS паролі — в Secrets Manager; DynamoDB — через IAM role (окремих «креденшелів DynamoDB» не існує). | single | [nonexistent](../../tricky-questions.md#trap-nonexistent) |
| [D6-053](D6-053.md) | AMI — регіональний ресурс: SSM Automation створює AMI | select 2 | [scope](../../tricky-questions.md#trap-scope) |
