# 📖 Домен 6 — Security and Compliance (17%)

Що перевіряють: IAM на глибокому рівні (умови, boundaries, ABAC, federation), мультиакаунтні guardrails (SCP, Control Tower, Identity Center), шифрування й секрети, сервіси виявлення (GuardDuty, Inspector, Macie, Security Hub, Detective, Access Analyzer), комплаєнс (Config).

⬅️ [Усі гайди](README.md) · 📂 [Питання домену](../questiones/d6-security-compliance/README.md) · 📚 [Глосарій](../glossary.md)

---

## 1. Логіка оцінки політик (вивчити напам'ять)

```
1. Є explicit Deny будь-де?                  → DENY
2. SCP / RCP організації дозволяє?            → ні → DENY
3. Resource-based policy дозволяє? (той самий акаунт) → може бути достатньо
4. Permissions boundary дозволяє?             → ні → DENY
5. Session policy дозволяє?                   → ні → DENY
6. Identity-based policy дозволяє?            → ні → DENY (implicit)
                                              → ALLOW
```

**Наслідки, на яких будують пастки:**
- SCP **не надає** прав — лише обмежує. Allow-SCP поруч з `FullAWSAccess` **нічого не обмежує** — [D6-027](../questiones/d6-security-compliance/D6-027.md), [D6-038](../questiones/d6-security-compliance/D6-038.md).
- Explicit Deny у SCP OU перемагає AdministratorAccess — [D6-001](../questiones/d6-security-compliance/D6-001.md).
- **SCP не діють на management-акаунт** (і на service-linked roles) — [D6-009](../questiones/d6-security-compliance/D6-009.md).
- Заборона = **Deny з умовою** (`StringNotEquals`, `Null`) — [D6-041](../questiones/d6-security-compliance/D6-041.md), [D6-029](../questiones/d6-security-compliance/D6-029.md).
- Permissions boundary — межа, а **не дозвіл**; Allow-політика замість boundary нічого не обмежує — [D6-004](../questiones/d6-security-compliance/D6-004.md).

## 2. Ключі умов, які треба розрізняти

| Ключ | Що означає | Питання |
|---|---|---|
| `aws:PrincipalTag/k` | тег того, **хто** викликає (сесія) | [D6-017](../questiones/d6-security-compliance/D6-017.md) |
| `aws:ResourceTag/k`, `ec2:ResourceTag/k` | тег **існуючого** ресурсу | [D6-012](../questiones/d6-security-compliance/D6-012.md) |
| `aws:RequestTag/k` | тег, що **передається в запиті** (Create/TagResource) | пастка в [D6-012](../questiones/d6-security-compliance/D6-012.md) |
| `aws:SourceVpc`, `aws:SourceVpce` | запит прийшов через VPC endpoint | [D6-022](../questiones/d6-security-compliance/D6-022.md) |
| `aws:VpcSourceIp` | IP у VPC (через endpoint) | [D6-030](../questiones/d6-security-compliance/D6-030.md) |
| `aws:Ec2InstanceSourceVpc`, `aws:Ec2InstanceSourcePrivateIPv4` | звідки «родом» креденшели інстансу | [D6-030](../questiones/d6-security-compliance/D6-030.md) |
| `aws:RequestedRegion` | регіон виклику | [D6-038](../questiones/d6-security-compliance/D6-038.md) |
| `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths` | організація / OU principal | [D6-035](../questiones/d6-security-compliance/D6-035.md) |
| `aws:SecureTransport` | HTTPS | [D6-015](../questiones/d6-security-compliance/D6-015.md), [D3-042](../questiones/d3-resilient-cloud-solutions/D3-042.md) |
| `iam:PermissionsBoundary` | змусити прикріпити boundary | [D6-021](../questiones/d6-security-compliance/D6-021.md) |
| `s3:x-amz-server-side-encryption` | тип шифрування в PutObject | [D6-041](../questiones/d6-security-compliance/D6-041.md) |
| `lambda:VpcIds` | функція в VPC | [D6-029](../questiones/d6-security-compliance/D6-029.md) |
| `codecommit:References` | гілка git | [D1-009](../questiones/d1-sdlc-automation/D1-009.md) |
| `aws:SourceArn`, `aws:SourceAccount` | захист від confused deputy для сервіс-принципалів | [D5-005](../questiones/d5-incident-event-response/D5-005.md) |

## 3. Делегування без ескалації (permissions boundary pattern)

1. Розробнику дозволено `iam:CreateRole`, `iam:PutRolePolicy`, `iam:AttachRolePolicy` **лише якщо** `iam:PermissionsBoundary = arn:…/WorkloadBoundary`.
2. Deny на `iam:DeleteRolePermissionsBoundary` і на зміну самої політики boundary.
3. Для CDK — boundary на bootstrap-ролях і для згенерованих ролей.

Питання: [D6-021](../questiones/d6-security-compliance/D6-021.md), [D6-004](../questiones/d6-security-compliance/D6-004.md).

## 4. Федерація і доступ людей

- **IAM Identity Center**: organization instance (у management-акаунті) → **delegated administrator** у member-акаунті → permission set з `AWSSSOMemberAccountAdministrator` — [D6-011](../questiones/d6-security-compliance/D6-011.md), [D6-036](../questiones/d6-security-compliance/D6-036.md).
- Зовнішній IdP: SAML (вхід) + **SCIM** (провіжинінг; токен діє **1 рік**) — [D6-037](../questiones/d6-security-compliance/D6-037.md).
- **Attributes for access control** → `aws:PrincipalTag` → ABAC — [D6-017](../questiones/d6-security-compliance/D6-017.md).
- Prod лише ReadOnly + окремий break-glass permission set — [D6-007](../questiones/d6-security-compliance/D6-007.md).
- **OIDC для CI** (GitHub Actions): обмежуйте claim `sub` (репозиторій + гілка), а не лише `aud` — [D6-002](../questiones/d6-security-compliance/D6-002.md).
- **EKS**: IRSA (OIDC provider кластера) або **Pod Identity** (агент-аддон) — [D6-023](../questiones/d6-security-compliance/D6-023.md).

## 5. Шифрування і секрети

| Тема | Що знати |
|---|---|
| AWS managed key vs CMK | AWS managed **не можна** шарити cross-account → CMK + key policy — [D1-010](../questiones/d1-sdlc-automation/D1-010.md), [D6-033](../questiones/d6-security-compliance/D6-033.md) |
| Multi-Region keys | той самий ключ у кількох регіонах, локальне розшифрування — [D6-024](../questiones/d6-security-compliance/D6-024.md) |
| Cross-account Backup copy | source key policy + destination vault policy — [D6-018](../questiones/d6-security-compliance/D6-018.md) |
| Parameter Store cross-account | **advanced tier** + RAM + CMK — [D6-033](../questiones/d6-security-compliance/D6-033.md) |
| Secrets Manager rotation | **alternating users** — без вікна недоступності — [D6-044](../questiones/d6-security-compliance/D6-044.md) |
| RDS паролі | Secrets Manager; DynamoDB — лише IAM role — [D6-052](../questiones/d6-security-compliance/D6-052.md) |
| mTLS API Gateway | truststore з CA у S3 + custom domain; сертифікати — AWS Private CA — [D6-025](../questiones/d6-security-compliance/D6-025.md) |

## 6. Сервіси виявлення — хто що робить

| Сервіс | Питання, яке він вирішує | Питання з дампів |
|---|---|---|
| **GuardDuty** | «Хтось поводиться підозріло?» (port scan, crypto mining, аномальні API, Lambda/EKS/S3/Runtime) | [D6-043](../questiones/d6-security-compliance/D6-043.md), [D6-006](../questiones/d6-security-compliance/D6-006.md) |
| **Inspector** | «Є вразливості (CVE)?» EC2, ECR (enhanced, continuous), Lambda | [D6-008](../questiones/d6-security-compliance/D6-008.md), [D6-046](../questiones/d6-security-compliance/D6-046.md) |
| **Macie** | «Де PII/чутливі дані в S3?» managed + **custom** identifiers | [D5-028](../questiones/d5-incident-event-response/D5-028.md), [D6-019](../questiones/d6-security-compliance/D6-019.md), [D6-032](../questiones/d6-security-compliance/D6-032.md) |
| **Security Hub** | «Зведена картина + стандарти» (CIS, FSBP), central configuration, aggregation | [D6-016](../questiones/d6-security-compliance/D6-016.md) |
| **Detective** | «Розслідувати інцидент» (behavior graph) | [D6-039](../questiones/d6-security-compliance/D6-039.md) |
| **IAM Access Analyzer** | «Що доступне ззовні? Невикористані права? Чи безпечна політика?» | [D6-010](../questiones/d6-security-compliance/D6-010.md) |
| **AWS Config** | «Чи відповідає конфігурація правилам?» + remediation | [D6-020](../questiones/d6-security-compliance/D6-020.md), [D6-028](../questiones/d6-security-compliance/D6-028.md), [D6-034](../questiones/d6-security-compliance/D6-034.md), [D6-042](../questiones/d6-security-compliance/D6-042.md) |
| **CloudTrail** | «Хто що зробив?» | [D4-037](../questiones/d4-monitoring-logging/D4-037.md) |
| **Trusted Advisor** | «Best practices, ліміти, недовикористання» | [D5-019](../questiones/d5-incident-event-response/D5-019.md) |

## 7. Превентивні vs детективні контролі

| Превентивні (не дадуть зробити) | Детективні (знайдуть після) |
|---|---|
| SCP / RCP | AWS Config rules |
| Permissions boundaries, IAM Deny | Security Hub controls |
| CloudFormation Hooks | GuardDuty, Inspector, Macie |
| Control Tower preventive/proactive controls | Control Tower detective controls |
| Service Catalog constraints | Access Analyzer |

Якщо умова каже «prevent … **regardless of tool**» → SCP або Hook ([D6-029](../questiones/d6-security-compliance/D6-029.md), [D2-016](../questiones/d2-configuration-management-iac/D2-016.md)). Якщо «detect and **remediate**» → Config + auto-remediation ([D6-015](../questiones/d6-security-compliance/D6-015.md)).

## 8. Мережа

- **Network Firewall** domain list (SNI/Host) — фільтрація вихідного трафіку за доменами навіть при прямому IP — [D6-040](../questiones/d6-security-compliance/D6-040.md). DNS Firewall обходиться прямим IP.
- **WAF**: rate-based (на IP), managed rule groups, Bot Control, **Anti-DDoS** (розподілений L7 flood) — [D6-045](../questiones/d6-security-compliance/D6-045.md).
- **Firewall Manager** — застосувати WAF/Network Firewall/SG/DNS Firewall політики на всю організацію.
- **Private ECR через endpoints**: `ecr.api` + `ecr.dkr` interface **і S3 gateway** — [D6-005](../questiones/d6-security-compliance/D6-005.md).
- Private API Gateway: resource policy з `aws:SourceVpc`/`SourceVpce`; endpoint policy з умовами на principal працює лише з **AWS_IAM** auth + SigV4 — [D6-022](../questiones/d6-security-compliance/D6-022.md), [D6-035](../questiones/d6-security-compliance/D6-035.md).

## 9. Ключові фрази

| Якщо в умові… | …то |
|---|---|
| «no stored credentials, GitHub» | OIDC + умова на `sub` |
| «developers create roles but cannot escalate» | permissions boundary + `iam:PermissionsBoundary` |
| «only approved services/regions» | SCP Deny (з винятками глобальних сервісів) |
| «management account also» | SCP не допоможе |
| «decrypt in both regions if one is down» | KMS multi-Region key |
| «share outside org findings» | Access Analyzer zone of trust = organization, у кожному регіоні |
| «PII in S3» | Macie |
| «port scan from EC2» | GuardDuty |
| «CVE in images, continuously» | ECR enhanced scanning |
| «rotation without auth errors» | alternating users |
| «tag-based access to own resources» | `ResourceTag` == `${aws:PrincipalTag}` |

➡️ Далі: [Поради до іспиту](../exam-tips.md)
