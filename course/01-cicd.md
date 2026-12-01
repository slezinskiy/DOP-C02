# 1. Вступ і CI/CD (лекції 1–32)

⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)

<a id="l001"></a>
## ✅ 1. Course Overview - AWS Certified DevOps Engineer Professional · 1min
Організаційна лекція. Запам'ятайте структуру іспиту: 6 доменів, 75 питань, 180 хв, 750/1000 → [exam-tips](../exam-tips.md).

<a id="l002"></a>
## ✅ 2. About your instructor · 3min
Без визначень.

<a id="l003"></a>
## ✅ 3. Note: other courses abbreviations · 1min
- **[DVA] / [SOA] / [SAA] / [CCP]** — позначки лекцій, перевикористаних з курсів Developer Associate, SysOps Administrator, Solutions Architect Associate, Cloud Practitioner. Для DevOps Pro вони потрібні як база, але питання на іспиті будуть глибші.

<a id="l004"></a>
## ✅ 4. Code & Slides Download · 1min
Без визначень (завантаження слайдів).

<a id="l005"></a>
## ✅ 5. [DVA] Introduction to CICD in AWS · 5min
- **CI (Continuous Integration)** — кожен push автоматично збирається і тестується; помилки знаходять рано.
- **CD (Continuous Delivery)** — кожна зміна автоматично доходить до стану «готово до релізу»; у прод — після ручного схвалення.
- **Continuous Deployment** — те саме, але в прод автоматично, без людини.
- **Code\* стек AWS**: CodeCommit (код) → CodeBuild (збірка/тести) → CodeDeploy (деплой) → CodePipeline (оркестрація); CodeArtifact (пакети).

<a id="l006"></a>
## ✅ 6. [DVA] CodeCommit - Overview · 4min
- **AWS CodeCommit** — керований приватний Git-репозиторій. Шифрування at rest (KMS) і in transit.
- **Автентифікація**: SSH-ключі, HTTPS Git credentials, `git-remote-codecommit` (тимчасові креденшели ролі).
- **Авторизація** — лише через **IAM** (resource-based policies у CodeCommit немає).
- **Cross-account доступ** — IAM роль в акаунті репозиторію + `sts:AssumeRole`.
- *Примітка:* з 2024 CodeCommit закритий для нових клієнтів, але в питаннях іспиту ще трапляється.

<a id="l007"></a>
## ✅ 7. [Important] AWS Console UI Update · 1min
Без визначень (зміни інтерфейсу консолі).

<a id="l008"></a>
## ✅ 8. [DVA] CodeCommit - Hands On Part 1 · 6min
- **Repository / branch / commit** — базові поняття Git.
- **Pull request** — запит на злиття гілки з рев'ю.
- **Approval rule** — скільки і чиїх схвалень треба PR перед злиттям.

<a id="l009"></a>
## ✅ 9. [DVA] CodeCommit - Hands On Part 2 · 5min
- **Notification rule** — події репозиторію (PR, коментарі, коміти) → SNS / AWS Chatbot.
- **Trigger** — на push/створення гілки → SNS або Lambda (до 10 на репо).
- Різниця: notifications — для людей, triggers — для автоматизації; EventBridge — сучасна альтернатива обом.

<a id="l010"></a>
## ✅ 10. CodeCommit - Advanced · 5min
- **Monitoring з EventBridge** — події `CodeCommit Repository State Change`, `pullRequestCreated`, `commentOnPullRequest…` → Lambda/CodeBuild. → [D1-011](../questiones/d1-sdlc-automation/D1-011.md), [D1-048](../questiones/d1-sdlc-automation/D1-048.md)
- **Заборона push у гілку** — IAM Deny `codecommit:GitPush` з умовою `codecommit:References = refs/heads/main`. → [D1-009](../questiones/d1-sdlc-automation/D1-009.md)
- **Approval rule templates** — шаблони правил схвалення, що автоматично застосовуються до нових репозиторіїв.
- **Міграція в CodeCommit / реплікація між регіонами** — `git clone --mirror` + push; автоматизація через EventBridge + CodeBuild/ECS task.

<a id="l011"></a>
## ✅ 11. [DVA] CodePipeline - Overview · 4min
- **AWS CodePipeline** — візуальний оркестратор CI/CD.
- **Stage** — етап (Source, Build, Test, Deploy, Approval…); **Action** — дія всередині етапу.
- **Artifact** — вихід кожної дії, зберігається в **S3 artifact store** і передається наступній дії.
- **Action provider** — CodeCommit, S3, ECR, GitHub (через CodeConnections), CodeBuild, CodeDeploy, CloudFormation, ECS, Beanstalk, Lambda, Step Functions, Manual approval…

<a id="l012"></a>
## ✅ 12. [DVA] CodePipeline - Hands On - Prerequisite · 2min
Без нових визначень (підготовка Beanstalk-середовищ для лабораторної).

<a id="l013"></a>
## ✅ 13. [DVA] CodePipeline - Hands On · 10min
- **Source action / Build action / Deploy action** — на практиці.
- **Manual approval action** — пауза до схвалення; права: `codepipeline:GetPipeline*` + `codepipeline:PutApprovalResult`. → [D1-039](../questiones/d1-sdlc-automation/D1-039.md)

<a id="l014"></a>
## ✅ 14. [DVA] CodePipeline - Extras · 5min
- **Події CodePipeline в EventBridge** — Pipeline / Stage / Action Execution State Change. → [D1-049](../questiones/d1-sdlc-automation/D1-049.md)
- **Invoke action → Lambda**: функція **мусить** викликати `PutJobSuccessResult` / `PutJobFailureResult`. → [D1-041](../questiones/d1-sdlc-automation/D1-041.md)
- **Action troubleshooting** — помилки дій видно в консолі, логах CloudTrail, CloudWatch Logs (для CodeBuild).
- **Service role CodePipeline** — роль, від імені якої пайплайн викликає інші сервіси.

<a id="l015"></a>
## ✅ 15. CodePipeline - CloudFormation Integration · 4min
- **CloudFormation deploy action** — режими `CREATE_UPDATE`, `DELETE_ONLY`, `REPLACE_ON_FAILURE`, `CHANGE_SET_REPLACE`, `CHANGE_SET_EXECUTE`.
- **Template configuration file** — JSON з параметрами й тегами для різних середовищ (dev/prod) з тим самим шаблоном.
- **Parameter overrides** — підстановка значень (наприклад, `Fn::GetArtifactAtt`, `Fn::GetParam`).
- **Шаблон патерну**: create change set → manual approval → execute change set. → [D2-009](../questiones/d2-configuration-management-iac/D2-009.md)

<a id="l016"></a>
## ✅ 16. CodePipeline - Advanced · 7min
- **Cross-region actions** — дія в іншому регіоні; потрібен **artifact store у кожному регіоні**. → [D1-044](../questiones/d1-sdlc-automation/D1-044.md)
- **Cross-account** — CMK для артефактів + роль у цільовому акаунті. → [D1-010](../questiones/d1-sdlc-automation/D1-010.md)
- **Parallel actions** — однаковий `runOrder`. → [D1-055](../questiones/d1-sdlc-automation/D1-055.md)
- **Pipeline V2**: тригери з фільтрами (гілки, теги, шляхи), змінні пайплайна, execution modes **SUPERSEDED / QUEUED / PARALLEL**. → [D1-021](../questiones/d1-sdlc-automation/D1-021.md)
- **Stage rollback / conditions** (V2) — автоматичний відкат стадії при провалі.

<a id="l017"></a>
## ✅ 17. CodeBuild - Overview · 6min
- **AWS CodeBuild** — керований сервіс збірки; платите за хвилини; контейнер на кожну збірку.
- **buildspec.yml** — інструкції: `env`, `phases` (install, pre_build, build, post_build), `artifacts`, `reports`, `cache`.
- **Build environment** — образ (AWS керований або власний з ECR/Docker Hub), розмір обчислень.
- **Логи** — CloudWatch Logs та/або S3; метрики — CloudWatch.
- **Таймаут** — до 8 год. → [D1-057](../questiones/d1-sdlc-automation/D1-057.md)

<a id="l018"></a>
## ✅ 18. [DVA] CodeBuild - Hands On Part 1 · 4min
- **Build project** — конфігурація збірки (джерело, середовище, роль, buildspec).
- **Service role CodeBuild** — права збірки (S3, ECR, Parameter Store…); ніколи не кладіть ключі в змінні. → [D1-045](../questiones/d1-sdlc-automation/D1-045.md)

<a id="l019"></a>
## ✅ 19. [DVA] CodeBuild - Hands On Part 2 · 9min
- **Build action у CodePipeline** — вхідний і вихідний артефакти.
- **Exit code ≠ 0** → збірка FAILED → провал дії пайплайна. → [D1-008](../questiones/d1-sdlc-automation/D1-008.md)

<a id="l020"></a>
## ✅ 20. CodeBuild - Advanced · 7min
- **Environment variables**: plaintext, `parameter-store`, `secrets-manager`; вбудовані `CODEBUILD_SOURCE_VERSION`, `CODEBUILD_BUILD_ID`… → [D1-027](../questiones/d1-sdlc-automation/D1-027.md)
- **Build badges** — бейдж статусу збірки для README.
- **Test reports / report groups** — JUnit, Cucumber, coverage; результати зберігаються **30 днів**. → [D1-028](../questiones/d1-sdlc-automation/D1-028.md)
- **CodeBuild у VPC** — доступ до приватних ресурсів; немає публічного IP → NAT. → [D5-022](../questiones/d5-incident-event-response/D5-022.md)
- **Local build** — CodeBuild agent у Docker для локального дебагу.
- **Webhooks / batch builds / caching** (S3 або local cache).
- **Validate pull requests** — EventBridge → CodeBuild → коментар у PR. → [D1-048](../questiones/d1-sdlc-automation/D1-048.md)

<a id="l021"></a>
## ✅ 21. [DVA] CodeDeploy - Overview · 8min
- **AWS CodeDeploy** — деплой на EC2/on-prem, Lambda, ECS.
- **Application / Deployment group / Deployment configuration / Revision** — що, куди, як, яку версію.
- **appspec.yml** — файли й хуки життєвого циклу.
- **CodeDeploy agent** — потрібен на EC2/on-prem (не для Lambda/ECS).
- **In-place** vs **Blue/Green** деплой.

<a id="l022"></a>
## ✅ 22. CodeDeploy - EC2 Deep Dive · 11min
- **Deployment configurations EC2**: `OneAtATime`, `HalfAtATime`, `AllAtOnce`, custom (мін. здорових хостів).
- **Lifecycle hooks EC2**: ApplicationStop → DownloadBundle → BeforeInstall → Install → AfterInstall → ApplicationStart → **ValidateService**; з ELB ще Block/AllowTraffic. → [D1-058](../questiones/d1-sdlc-automation/D1-058.md), [D1-006](../questiones/d1-sdlc-automation/D1-006.md)
- **Blue/Green EC2** — копія ASG (automatically copy) або ручні інстанси; перемикання через ELB; час до термінації старих. → [D1-018](../questiones/d1-sdlc-automation/D1-018.md)
- **Instance profile + S3 доступ** для агента. → [D1-035](../questiones/d1-sdlc-automation/D1-035.md)
- **ASG під час деплою** — нові інстанси отримують останню успішну ревізію. → [D1-029](../questiones/d1-sdlc-automation/D1-029.md)

<a id="l023"></a>
## ✅ 23. CodeDeploy - ECS Deep Dive · 6min
- **ECS blue/green через CodeDeploy** — дві target groups, production listener і test listener.
- **Traffic shift**: `ECSCanary10Percent5Minutes`, `ECSLinear10PercentEvery1Minutes`, `ECSAllAtOnce`. → [D1-036](../questiones/d1-sdlc-automation/D1-036.md)
- **Хуки ECS**: BeforeInstall, AfterInstall, AfterAllowTestTraffic, BeforeAllowTraffic, AfterAllowTraffic.
- **Артефакти**: `appspec.yaml`, `taskdef.json`, `imageDetail.json` (ECS rolling у CodePipeline — `imagedefinitions.json`). → [D1-043](../questiones/d1-sdlc-automation/D1-043.md)

<a id="l024"></a>
## ✅ 24. CodeDeploy - Lambda Deep Dive · 3min
- **Lambda deployment** — зсув трафіку між версіями через **alias**.
- **Конфігурації**: `LambdaCanary10Percent5Minutes`, `LambdaLinear10PercentEvery1Minute`, `LambdaAllAtOnce`. → [D2-048](../questiones/d2-configuration-management-iac/D2-048.md)
- **Хуки**: `BeforeAllowTraffic`, `AfterAllowTraffic` (це Lambda-функції). → [D1-051](../questiones/d1-sdlc-automation/D1-051.md)

<a id="l025"></a>
## ✅ 25. CodeDeploy - Rollbacks & Troubleshooting · 4min
- **Automatic rollback** — при провалі деплою або спрацюванні **CloudWatch alarm**. → [D1-050](../questiones/d1-sdlc-automation/D1-050.md)
- **Rollback = новий деплой** останньої відомої доброї ревізії (новий deployment ID).
- **Типові помилки**: `InvalidSignatureException` (час на інстансі), агент не встановлений, немає прав на S3, AllowTraffic fail → health checks. → [D1-006](../questiones/d1-sdlc-automation/D1-006.md)
- **Логи агента**: `/var/log/aws/codedeploy-agent/`, `.../deployment-root/.../logs/scripts.log`. → [D5-012](../questiones/d5-incident-event-response/D5-012.md)

<a id="l026"></a>
## ✅ 26. [DVA] CodeArtifact - Overview · 6min
- **AWS CodeArtifact** — керований репозиторій пакетів (npm, pip, Maven, Gradle, NuGet, yarn, Swift…).
- **Proxy / кешування** публічних пакетів.
- **`aws codeartifact login`** — тимчасовий токен (до 12 год). → [D1-023](../questiones/d1-sdlc-automation/D1-023.md)
- **EventBridge integration** — подія при публікації нової версії пакета → запуск пайплайна.
- **Resource policy** — cross-account доступ до репозиторію.

<a id="l027"></a>
## ✅ 27. [DVA] CodeArtifact - Upstream Repositories & Domains · 6min
- **Upstream repository** — репозиторій, з якого «підтягуються» пакети (до 10 upstream).
- **External connection** — зв'язок із публічним реєстром (npmjs, PyPI…), один на репо.
- **Retention** — пакет, завантажений з upstream, зберігається в downstream навіть якщо його видалили в upstream.
- **Domain** — спільне сховище пакетів для кількох репозиторіїв/акаунтів; дедуплікація; domain policy. → [D1-038](../questiones/d1-sdlc-automation/D1-038.md)

<a id="l028"></a>
## ✅ 28. [DVA] CodeArtifact - Hands On · 6min
Практика: налаштування pip/npm на CodeArtifact. → [D1-014](../questiones/d1-sdlc-automation/D1-014.md)

<a id="l029"></a>
## ✅ 29. EC2 Image Builder · 3min
- **EC2 Image Builder** — автоматизоване створення AMI / контейнерних образів.
- **Image recipe** (базовий образ + components), **components** (встановлення ПЗ, тести), **infrastructure configuration**, **distribution settings**, **image pipeline** (розклад). → [D2-023](../questiones/d2-configuration-management-iac/D2-023.md)
- Безкоштовний — платите за ресурси.

<a id="l030"></a>
## ✅ 30. EC2 Image Builder - Extras · 2min
- **Distribution у кілька регіонів/акаунтів**, **оновлення launch template**, **SSM parameter з AMI ID**. → [D2-017](../questiones/d2-configuration-management-iac/D2-017.md)
- **Image Builder + RAM** — шерінг компонентів/рецептів; **+ CloudFormation** для інфраструктури.
- **Tracking latest AMI** — SNS-повідомлення → Lambda → Parameter Store.

<a id="l031"></a>
## ✅ 31. [SOA] AWS Amplify · 2min
- **AWS Amplify** — платформа для веб/мобільних застосунків (хостинг, auth, storage, API), «Beanstalk для фронтенду».
- **Amplify Hosting** — CI/CD для фронтенду з Git.

<a id="l032"></a>
## ✅ 32. AWS Amplify - Extras · 1min
- **Amplify branch deployments**, **custom domains**, preview для PR.


---
⬅️ [Зміст курсу](README.md) · 🎓 [План проходження](../course-plan.md) · 📚 [Глосарій](../glossary.md)
