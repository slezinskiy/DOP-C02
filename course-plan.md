# 🎓 План проходження курсу (Stephane Maarek, DOP-C02) з прив'язкою до репозиторію

Пройдено **70 з 242** лекцій. Лишилось **172 лекції ≈ 12 год 15 хв** відео: №45, №61 і великий блок №64–231, а також №237 і №242.

Під кожним блоком є посилання на гайд і питання з дампів. Подивились блок → одразу розв'язуєте ці питання, поки матеріал свіжий. Відмічайте `[x]` прямо в цьому файлі й комітьте прогрес.

⬅️ [Головна](README.md) · 📖 [Гайди](guides/README.md) · 💡 [Поради](exam-tips.md)

## 📅 Розклад: 10 днів по ~75 хв відео + питання

| День | Лекції | Хв | Домени |
|---|---|---|---|
| 1 | 45, 61, 64–74 | ~70 | CloudFormation (залишки), Service Catalog, Beanstalk |
| 2 | 75–90 | ~90 | SAM, CDK, Step Functions, AppConfig, SSM (початок) |
| 3 | 91–111 | ~65 | SSM (кінець), Lambda |
| 4 | 112–129 | ~75 | API Gateway, ECS, ECR, EKS |
| 5 | 130–154 | ~110 | Kinesis, Firehose, Route 53, бази даних, S3 replication |
| 6 | 155–168 | ~70 | ASG, ELB, архітектури, DR |
| 7 | 169–190 | ~95 | CloudWatch, Athena, EventBridge, S3 events |
| 8 | 191–204 | ~50 | Health, status checks, CloudTrail, SQS/SNS, X-Ray |
| 9 | 205–220 | ~70 | Config, Organizations, Control Tower, Identity Center |
| 10 | 221–231, 237, 242 | ~45 | WAF, GuardDuty, Inspector, Trusted Advisor, Glue |

Після 10-го дня — повтор [трюкових питань](tricky-questions.md) і два пробні тести на час.

---

## День 1 — CloudFormation (залишки), Service Catalog, Beanstalk

- [ ] 45. CloudFormation – Capabilities → [D2-047](questiones/d2-configuration-management-iac/D2-047.md) · 📘 [визначення](course/02-cloudformation.md#l045)
- [ ] 61. Update StackSets – Hands On → [D2-002](questiones/d2-configuration-management-iac/D2-002.md), [D2-019](questiones/d2-configuration-management-iac/D2-019.md), [D2-032](questiones/d2-configuration-management-iac/D2-032.md) · 📘 [визначення](course/02-cloudformation.md#l061)
- [ ] 64. ChangeSets → [D2-009](questiones/d2-configuration-management-iac/D2-009.md) · 📘 [визначення](course/02-cloudformation.md#l064)
- [ ] 65. cfn-hup → *див. «Коротко про те, чого немає в гайдах»* · 📘 [визначення](course/02-cloudformation.md#l065)
- [ ] 66. Drift → [D2-007](questiones/d2-configuration-management-iac/D2-007.md), [D2-033](questiones/d2-configuration-management-iac/D2-033.md) · 📘 [визначення](course/02-cloudformation.md#l066)
- [ ] 67–68. Service Catalog → [D6-048](questiones/d6-security-compliance/D6-048.md), [D2-026](questiones/d2-configuration-management-iac/D2-026.md), [D2-030](questiones/d2-configuration-management-iac/D2-030.md) · 📘 [визначення](course/02-cloudformation.md#l067)
- [ ] 69–74. Elastic Beanstalk → [D2-040](questiones/d2-configuration-management-iac/D2-040.md), [D2-035](questiones/d2-configuration-management-iac/D2-035.md), [D2-049](questiones/d2-configuration-management-iac/D2-049.md), [D1-019](questiones/d1-sdlc-automation/D1-019.md), [D1-040](questiones/d1-sdlc-automation/D1-040.md), [D2-052](questiones/d2-configuration-management-iac/D2-052.md), [D2-043](questiones/d2-configuration-management-iac/D2-043.md) · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l069)

📖 [Гайд домену 2: CloudFormation, Beanstalk](guides/d2-configuration-management-iac.md)

## День 2 — SAM, CDK, Step Functions, AppConfig, SSM

- [ ] 75–76. SAM + CodeDeploy → [D2-005](questiones/d2-configuration-management-iac/D2-005.md), [D2-048](questiones/d2-configuration-management-iac/D2-048.md) · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l075)
- [ ] 77–78. CDK → [D2-006](questiones/d2-configuration-management-iac/D2-006.md), [D2-018](questiones/d2-configuration-management-iac/D2-018.md), [D2-020](questiones/d2-configuration-management-iac/D2-020.md), [D1-032](questiones/d1-sdlc-automation/D1-032.md) · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l077)
- [ ] 79–81. Step Functions → [D2-050](questiones/d2-configuration-management-iac/D2-050.md), [D2-022](questiones/d2-configuration-management-iac/D2-022.md), [D5-010](questiones/d5-incident-event-response/D5-010.md), [D5-031](questiones/d5-incident-event-response/D5-031.md) · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l079)
- [ ] 82. AppConfig → [D1-024](questiones/d1-sdlc-automation/D1-024.md) + *коротка довідка нижче* · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l082)
- [ ] 83–89. SSM: Run Command, Automation, Parameter Store → [D1-045](questiones/d1-sdlc-automation/D1-045.md), [D2-029](questiones/d2-configuration-management-iac/D2-029.md), [D2-044](questiones/d2-configuration-management-iac/D2-044.md), [D5-019](questiones/d5-incident-event-response/D5-019.md) · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l083)
- [ ] 90. Patch Manager & Maintenance Windows → [D2-036](questiones/d2-configuration-management-iac/D2-036.md), [D6-047](questiones/d6-security-compliance/D6-047.md), [D2-008](questiones/d2-configuration-management-iac/D2-008.md) · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l090)

## День 3 — SSM (кінець), Lambda

- [ ] 91–94. Patch hands-on, Session Manager, cleanup · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l091)
- [ ] 95–96. DHMC → [D2-013](questiones/d2-configuration-management-iac/D2-013.md) · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l095)
- [ ] 97–98. Hybrid environments → [D2-004](questiones/d2-configuration-management-iac/D2-004.md), [D2-037](questiones/d2-configuration-management-iac/D2-037.md) · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l097)
- [ ] 99–103. Greengrass, Automation use cases, Compliance, OpsCenter, Session Manager через VPC endpoints → [D2-031](questiones/d2-configuration-management-iac/D2-031.md), [D4-041](questiones/d4-monitoring-logging/D4-041.md), [D5-015](questiones/d5-incident-event-response/D5-015.md) · 📘 [визначення](course/03-beanstalk-serverless-ssm.md#l099)
- [ ] 104–107. Lambda versions/aliases, env vars → [D2-005](questiones/d2-configuration-management-iac/D2-005.md), [D1-046](questiones/d1-sdlc-automation/D1-046.md) · 📘 [визначення](course/04-compute-data-resilience.md#l104)
- [ ] 108–109. Lambda concurrency → [D3-020](questiones/d3-resilient-cloud-solutions/D3-020.md), [D3-027](questiones/d3-resilient-cloud-solutions/D3-027.md) · 📘 [визначення](course/04-compute-data-resilience.md#l108)
- [ ] 110–111. Lambda + EFS, cross-account → [D3-005](questiones/d3-resilient-cloud-solutions/D3-005.md) · 📘 [визначення](course/04-compute-data-resilience.md#l110)

📖 [Гайд домену 2: SSM](guides/d2-configuration-management-iac.md) · [Гайд домену 3: Lambda](guides/d3-resilient-cloud-solutions.md)

## День 4 — API Gateway, ECS, ECR, EKS

- [ ] 112–117. API Gateway: stages, OpenAPI → [D1-007](questiones/d1-sdlc-automation/D1-007.md), [D2-046](questiones/d2-configuration-management-iac/D2-046.md) · 📘 [визначення](course/04-compute-data-resilience.md#l112)
- [ ] 118–121. Caching, canary, monitoring → [D1-046](questiones/d1-sdlc-automation/D1-046.md), [D6-022](questiones/d6-security-compliance/D6-022.md), [D6-025](questiones/d6-security-compliance/D6-025.md), [D6-035](questiones/d6-security-compliance/D6-035.md) · 📘 [визначення](course/04-compute-data-resilience.md#l118)
- [ ] 122–125. ECS: overview, autoscaling, logging → [D3-004](questiones/d3-resilient-cloud-solutions/D3-004.md), [D3-013](questiones/d3-resilient-cloud-solutions/D3-013.md), [D5-020](questiones/d5-incident-event-response/D5-020.md), [D4-030](questiones/d4-monitoring-logging/D4-030.md), [D1-043](questiones/d1-sdlc-automation/D1-043.md), [D2-024](questiones/d2-configuration-management-iac/D2-024.md) · 📘 [визначення](course/04-compute-data-resilience.md#l122)
- [ ] 126–127. ECR → [D2-003](questiones/d2-configuration-management-iac/D2-003.md), [D2-041](questiones/d2-configuration-management-iac/D2-041.md), [D1-012](questiones/d1-sdlc-automation/D1-012.md), [D6-008](questiones/d6-security-compliance/D6-008.md), [D6-005](questiones/d6-security-compliance/D6-005.md) · 📘 [визначення](course/04-compute-data-resilience.md#l126)
- [ ] 128–129. EKS + logging → [D4-014](questiones/d4-monitoring-logging/D4-014.md), [D4-031](questiones/d4-monitoring-logging/D4-031.md), [D3-015](questiones/d3-resilient-cloud-solutions/D3-015.md), [D5-001](questiones/d5-incident-event-response/D5-001.md) · 📘 [визначення](course/04-compute-data-resilience.md#l128)

## День 5 — Потоки даних, Route 53, бази даних, S3

- [ ] 130–131. Kinesis Data Streams → [D5-034](questiones/d5-incident-event-response/D5-034.md) · 📘 [визначення](course/04-compute-data-resilience.md#l130)
- [ ] 132–133. Data Firehose → [D4-042](questiones/d4-monitoring-logging/D4-042.md), [D4-007](questiones/d4-monitoring-logging/D4-007.md), [D4-013](questiones/d4-monitoring-logging/D4-013.md) · 📘 [визначення](course/04-compute-data-resilience.md#l132)
- [ ] 134–135. Managed Flink → *коротка довідка нижче* · 📘 [визначення](course/04-compute-data-resilience.md#l134)
- [ ] 136–139. Route 53 routing policies → [D3-021](questiones/d3-resilient-cloud-solutions/D3-021.md), [D3-024](questiones/d3-resilient-cloud-solutions/D3-024.md), [D3-035](questiones/d3-resilient-cloud-solutions/D3-035.md) · 📘 [визначення](course/04-compute-data-resilience.md#l136)
- [ ] 140–141. RDS read replicas vs Multi-AZ, Aurora → [D3-006](questiones/d3-resilient-cloud-solutions/D3-006.md), [D3-025](questiones/d3-resilient-cloud-solutions/D3-025.md), [D3-038](questiones/d3-resilient-cloud-solutions/D3-038.md), [D5-032](questiones/d5-incident-event-response/D5-032.md) · 📘 [визначення](course/04-compute-data-resilience.md#l140)
- [ ] 142–144. ElastiCache → [D3-044](questiones/d3-resilient-cloud-solutions/D3-044.md) + *коротка довідка нижче* · 📘 [визначення](course/04-compute-data-resilience.md#l142)
- [ ] 145–147. DynamoDB → [D3-024](questiones/d3-resilient-cloud-solutions/D3-024.md), [D5-008](questiones/d5-incident-event-response/D5-008.md), [D4-034](questiones/d4-monitoring-logging/D4-034.md) · 📘 [визначення](course/04-compute-data-resilience.md#l145)
- [ ] 148–150. DMS → *коротка довідка нижче* · 📘 [визначення](course/04-compute-data-resilience.md#l148)
- [ ] 151–152. S3 Replication → [D3-002](questiones/d3-resilient-cloud-solutions/D3-002.md), [D3-003](questiones/d3-resilient-cloud-solutions/D3-003.md), [D3-036](questiones/d3-resilient-cloud-solutions/D3-036.md), [D3-042](questiones/d3-resilient-cloud-solutions/D3-042.md) · 📘 [визначення](course/04-compute-data-resilience.md#l151)
- [ ] 153–154. Storage Gateway → *коротка довідка нижче* · 📘 [визначення](course/04-compute-data-resilience.md#l153)

## День 6 — ASG, ELB, архітектури, DR

- [ ] 155–156. Scaling policies → [D3-031](questiones/d3-resilient-cloud-solutions/D3-031.md), [D3-007](questiones/d3-resilient-cloud-solutions/D3-007.md), [D5-026](questiones/d5-incident-event-response/D5-026.md) · 📘 [визначення](course/04-compute-data-resilience.md#l155)
- [ ] 157. Lifecycle hooks → [D5-014](questiones/d5-incident-event-response/D5-014.md), [D4-003](questiones/d4-monitoring-logging/D4-003.md), [D4-034](questiones/d4-monitoring-logging/D4-034.md) · 📘 [визначення](course/04-compute-data-resilience.md#l157)
- [ ] 158–159. Event notifications, termination policies → [D5-023](questiones/d5-incident-event-response/D5-023.md), [D5-021](questiones/d5-incident-event-response/D5-021.md) · 📘 [визначення](course/04-compute-data-resilience.md#l158)
- [ ] 160. Warm pools → [D3-019](questiones/d3-resilient-cloud-solutions/D3-019.md) · 📘 [визначення](course/04-compute-data-resilience.md#l160)
- [ ] 161. Application Auto Scaling → [D3-020](questiones/d3-resilient-cloud-solutions/D3-020.md) · 📘 [визначення](course/04-compute-data-resilience.md#l161)
- [ ] 162–163. ALB rules, ELB extras → [D1-025](questiones/d1-sdlc-automation/D1-025.md), [D3-009](questiones/d3-resilient-cloud-solutions/D3-009.md), [D3-016](questiones/d3-resilient-cloud-solutions/D3-016.md), [D3-041](questiones/d3-resilient-cloud-solutions/D3-041.md) · 📘 [визначення](course/04-compute-data-resilience.md#l162)
- [ ] 164. NAT Gateway → [D5-022](questiones/d5-incident-event-response/D5-022.md) · 📘 [визначення](course/04-compute-data-resilience.md#l164)
- [ ] 165–167. Multi-AZ, Blue-Green, Multi-Region → [D1-001](questiones/d1-sdlc-automation/D1-001.md), [D3-040](questiones/d3-resilient-cloud-solutions/D3-040.md), [D3-030](questiones/d3-resilient-cloud-solutions/D3-030.md), [D3-012](questiones/d3-resilient-cloud-solutions/D3-012.md) · 📘 [визначення](course/04-compute-data-resilience.md#l165)
- [ ] 168. Disaster Recovery → [D3-008](questiones/d3-resilient-cloud-solutions/D3-008.md), [D3-028](questiones/d3-resilient-cloud-solutions/D3-028.md), [D3-029](questiones/d3-resilient-cloud-solutions/D3-029.md) · 📘 [визначення](course/04-compute-data-resilience.md#l168)

📖 [Гайд домену 3](guides/d3-resilient-cloud-solutions.md)

## День 7 — CloudWatch, Athena, EventBridge

- [ ] 169–171. Metrics, custom metrics, anomaly detection → [D4-001](questiones/d4-monitoring-logging/D4-001.md), [D4-012](questiones/d4-monitoring-logging/D4-012.md), [D4-027](questiones/d4-monitoring-logging/D4-027.md), [D4-033](questiones/d4-monitoring-logging/D4-033.md) · 📘 [визначення](course/05-monitoring-events.md#l169)
- [ ] 172–176. CloudWatch Logs, Live Tail, metric filters → [D4-016](questiones/d4-monitoring-logging/D4-016.md), [D4-038](questiones/d4-monitoring-logging/D4-038.md), [D4-019](questiones/d4-monitoring-logging/D4-019.md), [D4-032](questiones/d4-monitoring-logging/D4-032.md) · 📘 [визначення](course/05-monitoring-events.md#l172)
- [ ] 177–178. All kinds of logs, CloudWatch agent → [D4-011](questiones/d4-monitoring-logging/D4-011.md), [D4-029](questiones/d4-monitoring-logging/D4-029.md), [D4-020](questiones/d4-monitoring-logging/D4-020.md), [D4-026](questiones/d4-monitoring-logging/D4-026.md) · 📘 [визначення](course/05-monitoring-events.md#l177)
- [ ] 179–180. Alarms → [D4-015](questiones/d4-monitoring-logging/D4-015.md), [D4-002](questiones/d4-monitoring-logging/D4-002.md), [D3-032](questiones/d3-resilient-cloud-solutions/D3-032.md) · 📘 [визначення](course/05-monitoring-events.md#l179)
- [ ] 181. Synthetics → [D1-003](questiones/d1-sdlc-automation/D1-003.md), [D5-013](questiones/d5-incident-event-response/D5-013.md) · 📘 [визначення](course/05-monitoring-events.md#l181)
- [ ] 182–183. Athena → [D4-005](questiones/d4-monitoring-logging/D4-005.md), [D4-003](questiones/d4-monitoring-logging/D4-003.md) · 📘 [визначення](course/05-monitoring-events.md#l182)
- [ ] 184–187. EventBridge, content filtering, input transformation → [D4-025](questiones/d4-monitoring-logging/D4-025.md), [D5-009](questiones/d5-incident-event-response/D5-009.md), [D5-011](questiones/d5-incident-event-response/D5-011.md), [D4-004](questiones/d4-monitoring-logging/D4-004.md) · 📘 [визначення](course/05-monitoring-events.md#l184)
- [ ] 188–190. S3 Event Notifications, object integrity → [D5-005](questiones/d5-incident-event-response/D5-005.md) · 📘 [визначення](course/05-monitoring-events.md#l188)

📖 [Гайд домену 4](guides/d4-monitoring-logging.md)

## День 8 — Health, status checks, CloudTrail, SQS/SNS, X-Ray

- [ ] 191–193. AWS Health → [D5-006](questiones/d5-incident-event-response/D5-006.md), [D5-016](questiones/d5-incident-event-response/D5-016.md), [D5-024](questiones/d5-incident-event-response/D5-024.md), [D5-015](questiones/d5-incident-event-response/D5-015.md) · 📘 [визначення](course/05-monitoring-events.md#l191)
- [ ] 194–195. EC2 status checks → [D3-032](questiones/d3-resilient-cloud-solutions/D3-032.md) · 📘 [визначення](course/05-monitoring-events.md#l194)
- [ ] 196–198. CloudTrail + EventBridge → [D4-010](questiones/d4-monitoring-logging/D4-010.md), [D4-037](questiones/d4-monitoring-logging/D4-037.md), [D5-017](questiones/d5-incident-event-response/D5-017.md), [D4-028](questiones/d4-monitoring-logging/D4-028.md) · 📘 [визначення](course/05-monitoring-events.md#l196)
- [ ] 199–201. SQS DLQ, SNS redrive → [D4-004](questiones/d4-monitoring-logging/D4-004.md) · 📘 [визначення](course/05-monitoring-events.md#l199)
- [ ] 202–204. X-Ray, ADOT → [D4-023](questiones/d4-monitoring-logging/D4-023.md), [D4-014](questiones/d4-monitoring-logging/D4-014.md) · 📘 [визначення](course/05-monitoring-events.md#l202)

📖 [Гайд домену 5](guides/d5-incident-event-response.md)

## День 9 — Config, Organizations, Control Tower, Identity Center

- [ ] 205–209. Config: recorder, aggregator, conformance packs, org rules → [D6-015](questiones/d6-security-compliance/D6-015.md), [D6-020](questiones/d6-security-compliance/D6-020.md), [D4-008](questiones/d4-monitoring-logging/D4-008.md), [D4-021](questiones/d4-monitoring-logging/D4-021.md), [D6-042](questiones/d6-security-compliance/D6-042.md) · 📘 [визначення](course/05-monitoring-events.md#l205)
- [ ] 210–211. Organizations, SCP → [D6-001](questiones/d6-security-compliance/D6-001.md), [D6-009](questiones/d6-security-compliance/D6-009.md), [D6-027](questiones/d6-security-compliance/D6-027.md), [D6-038](questiones/d6-security-compliance/D6-038.md), [D6-041](questiones/d6-security-compliance/D6-041.md) · 📘 [визначення](course/06-governance-security.md#l210)
- [ ] 212–218. Control Tower, landing zone, Account Factory, CfCT, AFT → [D2-001](questiones/d2-configuration-management-iac/D2-001.md), [D2-021](questiones/d2-configuration-management-iac/D2-021.md), [D2-030](questiones/d2-configuration-management-iac/D2-030.md), [D2-033](questiones/d2-configuration-management-iac/D2-033.md) · 📘 [визначення](course/06-governance-security.md#l212)
- [ ] 219–220. IAM Identity Center → [D6-011](questiones/d6-security-compliance/D6-011.md), [D6-036](questiones/d6-security-compliance/D6-036.md), [D6-037](questiones/d6-security-compliance/D6-037.md), [D6-007](questiones/d6-security-compliance/D6-007.md) · 📘 [визначення](course/06-governance-security.md#l219)

📖 [Гайд домену 6](guides/d6-security-compliance.md)

## День 10 — Безпека (сервіси виявлення) та завершення

- [ ] 221. WAF → [D6-045](questiones/d6-security-compliance/D6-045.md) · 📘 [визначення](course/06-governance-security.md#l221)
- [ ] 222–223. Firewall Manager → [D6-040](questiones/d6-security-compliance/D6-040.md) · 📘 [визначення](course/06-governance-security.md#l222)
- [ ] 224–226. GuardDuty (+ CloudFormation) → [D6-043](questiones/d6-security-compliance/D6-043.md), [D6-006](questiones/d6-security-compliance/D6-006.md), [D2-034](questiones/d2-configuration-management-iac/D2-034.md) · 📘 [визначення](course/06-governance-security.md#l224)
- [ ] 227. Detective → [D6-039](questiones/d6-security-compliance/D6-039.md) · 📘 [визначення](course/06-governance-security.md#l227)
- [ ] 228–229. Inspector → [D6-008](questiones/d6-security-compliance/D6-008.md), [D6-046](questiones/d6-security-compliance/D6-046.md) · 📘 [визначення](course/06-governance-security.md#l228)
- [ ] 230. EC2 migration using AMIs → [D6-053](questiones/d6-security-compliance/D6-053.md), [D3-039](questiones/d3-resilient-cloud-solutions/D3-039.md) · 📘 [визначення](course/06-governance-security.md#l230)
- [ ] 231. Trusted Advisor → [D5-019](questiones/d5-incident-event-response/D5-019.md) · 📘 [визначення](course/06-governance-security.md#l231)
- [ ] 237. Glue → [D4-005](questiones/d4-monitoring-logging/D4-005.md) · 📘 [визначення](course/06-governance-security.md#l237)
- [ ] 242. Certification Paths · 📘 [визначення](course/06-governance-security.md#l242)

---

## 📝 Коротко про те, чого немає в гайдах

Ці теми є в курсі, але в дампах їх майже не було, тому окремо в гайдах їх не розписано.

- **cfn-hup** — демон на EC2, що періодично перевіряє метадані ресурсу (`AWS::CloudFormation::Init`) і, якщо вони змінились, повторно запускає `cfn-init`. Так оновлюється конфігурація інстансу **без його заміни**. Конфіги: `/etc/cfn/cfn-hup.conf` та `/etc/cfn/hooks.d/*.conf`. Не плутати: `cfn-init` — разове застосування метаданих, `cfn-signal` — сигнал для CreationPolicy/WaitCondition.
- **AWS AppConfig** — безпечний деплой **конфігурації** і feature flags без передеплою коду. Має стратегії розгортання (linear/exponential), **валідатори** (JSON Schema або Lambda) і автоматичний rollback за CloudWatch alarm. Якщо в питанні «змінити конфіг поступово з rollback» — це AppConfig, а не Parameter Store.
- **AWS Amplify** — хостинг і CI/CD для фронтенду/мобільних застосунків: підключаєте гілку Git, і Amplify сам збирає й деплоїть. Для DevOps-іспиту достатньо знати, що це «CodePipeline для фронтенду».
- **Managed Service for Apache Flink** — SQL/Java обробка потоків Kinesis/MSK у реальному часі (агрегації, вікна). Firehose лише **доставляє**, а Flink **аналізує**.
- **ElastiCache** — Redis OSS / Valkey / Memcached. Redis: реплікація, Multi-AZ з auto-failover, бекапи. **Cluster mode enabled** розподіляє дані між шардами (масштаб запису), **disabled** — один шард з репліками (масштаб читання). Memcached — без реплікації й персистентності.
- **AWS DMS** — міграція та безперервна реплікація БД (CDC), гомо- і гетерогенна (зі **SCT** для схем). Моніторинг — метрики CloudWatch (CDCLatencySource/Target) і логи задачі.
- **Storage Gateway** — гібридний доступ до S3/EBS/Glacier: File Gateway (NFS/SMB → S3), Volume Gateway, Tape Gateway. File Gateway кешує список об'єктів, тож якщо файли потрапили в S3 в обхід шлюзу, треба викликати **RefreshCache** (можна автоматизувати через EventBridge + Lambda).
- **SNS redrive policy** — DLQ (SQS) для повідомлень, які SNS не зміг доставити підписнику. Налаштовується **на підписці**, а не на топіку.
- **S3 object integrity** — заголовки `Content-MD5` / additional checksums (CRC32, CRC32C, SHA-1, SHA-256): S3 перевіряє цілісність при завантаженні.
- **Tag Editor** — пошук і масове тегування ресурсів у кількох регіонах. Для примусових тегів — **Tag Policies** (Organizations) і Config `required-tags` → [D4-036](questiones/d4-monitoring-logging/D4-036.md).
- **Account Factory for Terraform (AFT)** — Terraform-конвеєр поверх Control Tower для створення та кастомізації акаунтів. **CfCT** — те саме, але на CloudFormation/SCP через CodePipeline.
