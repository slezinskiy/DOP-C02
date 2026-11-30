# ❓ Типові питання, які можуть зустрітися на іспиті

Нижче — **шаблони сценаріїв**, які постійно повторюються в DOP-C02 у різних формулюваннях. Для кожного: як зазвичай звучить умова, правильний підхід і питання з дампів для тренування. Сценарії, позначені 🆕, у дампах майже не трапляються, але з'являються в актуальних версіях іспиту — їх варто знати.

⬅️ [Головна](README.md) · 💡 [Поради](exam-tips.md) · 🪤 [Трюкові питання](tricky-questions.md)

---

## CI/CD

1. **«Pipeline must deploy to another account»** → CMK + бакет артефактів з політиками, cross-account роль у цільовому акаунті, CloudFormation service role там же. → [D1-010](questiones/d1-sdlc-automation/D1-010.md)
2. **«Run long integration/load tests in the pipeline»** → CodeBuild після деплою у staging, перед prod. → [D1-057](questiones/d1-sdlc-automation/D1-057.md), [D1-026](questiones/d1-sdlc-automation/D1-026.md)
3. **«Automatically roll back Lambda/ECS deployment when errors increase»** → CodeDeploy canary/linear + CloudWatch alarm. → [D2-048](questiones/d2-configuration-management-iac/D2-048.md), [D1-036](questiones/d1-sdlc-automation/D1-036.md)
4. **«Fail the pipeline if custom check fails (Lambda)»** → PutJobFailureResult. → [D1-041](questiones/d1-sdlc-automation/D1-041.md)
5. **«Prevent direct pushes to main»** → IAM Deny GitPush з умовою на гілку. → [D1-009](questiones/d1-sdlc-automation/D1-009.md)
6. **«Build only approved dependency versions»** → CodeArtifact intake/approved. → [D1-038](questiones/d1-sdlc-automation/D1-038.md)
7. **«Pipeline must trigger on tags / specific paths»** → CodePipeline V2 triggers. → [D1-021](questiones/d1-sdlc-automation/D1-021.md)
8. 🆕 **«Deploy to EKS from the pipeline without CodeBuild»** → EKS deploy action (V2). → [D1-022](questiones/d1-sdlc-automation/D1-022.md)
9. 🆕 **«Pipeline should automatically roll back a stage on failure»** → CodePipeline V2 stage-level **rollback on failure** / conditions (`onFailure: ROLLBACK`).
10. 🆕 **«ECS blue/green without CodeDeploy»** → ECS native blue/green deployments (з lifecycle hooks і test listener). → [D1-003](questiones/d1-sdlc-automation/D1-003.md)

## IaC

11. **«Protect DB from replacement during stack updates»** → stack policy + change sets. → [D2-009](questiones/d2-configuration-management-iac/D2-009.md)
12. **«Deploy baseline to all accounts, including future ones»** → service-managed StackSets з auto-deployment (+ окремо management-акаунт). → [D2-002](questiones/d2-configuration-management-iac/D2-002.md)
13. **«Share outputs between teams' stacks safely»** → Export/ImportValue. → [D2-015](questiones/d2-configuration-management-iac/D2-015.md)
14. **«Enforce rules before resources are created, from any tool»** → CloudFormation Hooks (Guard). → [D2-016](questiones/d2-configuration-management-iac/D2-016.md)
15. **«Detect stack drift and notify»** → Config `cloudformation-stack-drift-detection-check` + EventBridge. → [D2-007](questiones/d2-configuration-management-iac/D2-007.md)
16. **«Always use latest golden AMI»** → SSM parameter у CFN / Image Builder → launch template versions. → [D2-044](questiones/d2-configuration-management-iac/D2-044.md), [D2-017](questiones/d2-configuration-management-iac/D2-017.md)
17. **«Bucket can't be deleted with the stack»** → custom resource, що видаляє об'єкти (і версії). → [D2-045](questiones/d2-configuration-management-iac/D2-045.md), [D2-014](questiones/d2-configuration-management-iac/D2-014.md)
18. 🆕 **«Generate IaC from existing resources»** → CloudFormation **IaC generator** (scan + template) / resource import.

## Конфігурація та патчинг

19. **«Patch fleet weekly from internal repo»** → custom patch baseline + maintenance window. → [D6-047](questiones/d6-security-compliance/D6-047.md), [D2-036](questiones/d2-configuration-management-iac/D2-036.md)
20. **«New instances must get config automatically and stay compliant»** → State Manager association по тегах. → [D2-031](questiones/d2-configuration-management-iac/D2-031.md)
21. **«Manage on-prem servers with SSM»** → hybrid activation. → [D2-004](questiones/d2-configuration-management-iac/D2-004.md)
22. **«Get list of installed software»** → SSM Inventory + Resource Data Sync. → [D4-041](questiones/d4-monitoring-logging/D4-041.md)
23. **«Manage all EC2 without instance profiles»** → Default Host Management Configuration. → [D2-013](questiones/d2-configuration-management-iac/D2-013.md)

## Стійкість і DR

24. **«RPO X / RTO Y, cost-effective»** → обрати найдешевшу DR-стратегію, що вкладається. → [D3-008](questiones/d3-resilient-cloud-solutions/D3-008.md), [D3-028](questiones/d3-resilient-cloud-solutions/D3-028.md)
25. **«Replace instances failing app health check»** → ELB health check type + grace period. → [D3-009](questiones/d3-resilient-cloud-solutions/D3-009.md)
26. **«Scale workers by queue depth»** → backlog per instance. → [D3-031](questiones/d3-resilient-cloud-solutions/D3-031.md)
27. **«Cold starts during known peak»** → scheduled provisioned concurrency. → [D3-020](questiones/d3-resilient-cloud-solutions/D3-020.md)
28. **«Multi-region active-active serverless»** → DynamoDB global tables + latency routing. → [D3-024](questiones/d3-resilient-cloud-solutions/D3-024.md)
29. **«Aurora DR drill without data loss»** → global database switchover. → [D3-006](questiones/d3-resilient-cloud-solutions/D3-006.md)
30. **«Shift traffic away from a bad AZ»** → ARC zonal shift. → [D3-012](questiones/d3-resilient-cloud-solutions/D3-012.md)
31. 🆕 **«Validate RTO/RPO in CI/CD»** → Resilience Hub assessment. → [D3-014](questiones/d3-resilient-cloud-solutions/D3-014.md)
32. 🆕 **«Chaos test with automatic stop»** → FIS + stop conditions. → [D3-034](questiones/d3-resilient-cloud-solutions/D3-034.md)

## Моніторинг

33. **«Memory-based scaling»** → CloudWatch agent + aggregation по ASG. → [D4-011](questiones/d4-monitoring-logging/D4-011.md)
34. **«Alert on specific log pattern»** → metric filter → alarm → SNS. → [D4-016](questiones/d4-monitoring-logging/D4-016.md), [D4-038](questiones/d4-monitoring-logging/D4-038.md)
35. **«Centralize logs from all accounts into S3»** → subscription → destination → Firehose. → [D4-042](questiones/d4-monitoring-logging/D4-042.md), [D4-006](questiones/d4-monitoring-logging/D4-006.md)
36. **«Single pane of glass across accounts»** → CloudWatch cross-account observability. → [D4-024](questiones/d4-monitoring-logging/D4-024.md)
37. **«Keep metrics for years»** → Metric Streams → Firehose → S3. → [D4-022](questiones/d4-monitoring-logging/D4-022.md)
38. **«Reduce alert noise»** → composite alarms + suppressor. → [D4-015](questiones/d4-monitoring-logging/D4-015.md)
39. **«Which microservice is slow»** → X-Ray. → [D4-023](questiones/d4-monitoring-logging/D4-023.md)
40. 🆕 **«Natural-language / AI-assisted investigation of an incident»** → CloudWatch investigations (AI operations) — знайте, що такий інструмент існує.

## Реагування на події

41. **«Instance scheduled for retirement»** → Health → EventBridge → stop/start runbook. → [D5-006](questiones/d5-incident-event-response/D5-006.md)
42. **«Do something before ASG terminates instance»** → lifecycle hook. → [D5-014](questiones/d5-incident-event-response/D5-014.md)
43. **«Leaked access keys»** → Health event + Step Functions/Lambda (deactivate key, report, notify). → [D5-016](questiones/d5-incident-event-response/D5-016.md)
44. **«Auto-tag resources with creator»** → EventBridge + CloudTrail + Lambda. → [D5-011](questiones/d5-incident-event-response/D5-011.md)
45. **«Notify when someone deletes X»** → EventBridge rule на API call. → [D5-017](questiones/d5-incident-event-response/D5-017.md)
46. **«CloudFormation stuck in UPDATE_ROLLBACK_FAILED»** → fix + ContinueUpdateRollback. → [D5-002](questiones/d5-incident-event-response/D5-002.md)

## Безпека

47. **«CI without long-lived keys»** → OIDC federation. → [D6-002](questiones/d6-security-compliance/D6-002.md)
48. **«Let developers create roles safely»** → permissions boundary. → [D6-021](questiones/d6-security-compliance/D6-021.md)
49. **«Restrict regions / services org-wide»** → SCP Deny. → [D6-038](questiones/d6-security-compliance/D6-038.md)
50. **«Enforce encryption on upload»** → Deny при відсутньому заголовку шифрування (або тепер — S3 default encryption + bucket policy). → [D6-041](questiones/d6-security-compliance/D6-041.md)
51. **«Detect resources shared outside org»** → Access Analyzer (organization zone of trust, кожен регіон). → [D6-010](questiones/d6-security-compliance/D6-010.md)
52. **«Auto-remediate non-compliant resources»** → Config + SSM Automation. → [D6-015](questiones/d6-security-compliance/D6-015.md), [D6-020](questiones/d6-security-compliance/D6-020.md)
53. **«Container image vulnerabilities continuously»** → ECR enhanced scanning. → [D6-008](questiones/d6-security-compliance/D6-008.md)
54. **«PII in S3»** → Macie (custom identifiers для власних форматів). → [D6-019](questiones/d6-security-compliance/D6-019.md)
55. **«Secret rotation without downtime»** → alternating users. → [D6-044](questiones/d6-security-compliance/D6-044.md)
56. 🆕 **«Restrict access to resources from outside the org, centrally»** → **Resource Control Policies (RCP)** — аналог SCP для ресурсів (S3, KMS, SQS, Secrets Manager, STS).
57. 🆕 **«Enforce baseline configuration like IMDSv2 org-wide»** → **declarative policies** (EC2) в Organizations. → споріднене: [D6-028](questiones/d6-security-compliance/D6-028.md)
