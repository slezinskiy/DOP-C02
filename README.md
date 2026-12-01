# AWS Certified DevOps Engineer – Professional (DOP-C02) · підготовка українською

Навчальний репозиторій: **284 унікальні тренувальні питання**, розсортовані за шістьма доменами іспиту. Питання та варіанти англійською (як на іспиті), а **розбори, теорія, глосарій і поради — українською**.

## 🧭 Навігація

| Розділ | Що всередині |
|---|---|
| 📂 [questiones/](questiones/README.md) | Усі питання за доменами: окремий файл на питання, відповідь під спойлером, оригінальне пояснення, **🇺🇦 розбір**, тип пастки, терміни, схожі питання |
| 📖 [guides/](guides/README.md) | Теорія по кожному домену: порівняльні таблиці, схеми, ключові фрази «якщо бачиш X → відповідь Y» |
| 🪤 [tricky-questions.md](tricky-questions.md) | 13 типів пасток з поясненням і списком питань для кожної |
| 📚 [glossary.md](glossary.md) | ~85 визначень сервісів і понять + питання, де кожне зустрічається |
| ❓ [typical-questions.md](typical-questions.md) | 57 типових сценаріїв іспиту, включно з новими можливостями AWS, яких немає в дампах |
| 📘 [course/](course/README.md) | Визначення до кожної з 242 лекцій курсу Maarek, з позначкою пройдено/ні і посиланнями на питання |
| 🎓 [course-plan.md](course-plan.md) | План на решту курсу Maarek (172 лекції): 10 днів, до кожного блоку — питання з дампів, плюс довідка з тем, яких немає в гайдах |
| 💡 [exam-tips.md](exam-tips.md) | Формат, тайм-менеджмент, слова-критерії, таблиця лімітів, назви, що плутають, план підготовки |
| 🗃️ [data/questions.json](data/questions.json) | Усі питання в JSON (для власних скриптів / флеш-карток) |

## 📊 Розподіл питань

| Домен | Вага на іспиті | Питань тут |
|---|---|---|
| [1. SDLC Automation](questiones/d1-sdlc-automation/README.md) | 22% | 58 |
| [2. Configuration Management and IaC](questiones/d2-configuration-management-iac/README.md) | 17% | 52 |
| [3. Resilient Cloud Solutions](questiones/d3-resilient-cloud-solutions/README.md) | 15% | 45 |
| [4. Monitoring and Logging](questiones/d4-monitoring-logging/README.md) | 15% | 42 |
| [5. Incident and Event Response](questiones/d5-incident-event-response/README.md) | 14% | 34 |
| [6. Security and Compliance](questiones/d6-security-compliance/README.md) | 17% | 53 |

## 🗺️ Як користуватися

1. Прочитайте [гайд домену](guides/README.md).
2. Пройдіть питання домену: **спершу відповідайте самі**, потім розгортайте «✅ Correct answer».
3. Прочитайте **🇺🇦 Розбір**. Помилились — переходьте за посиланням «Тип пастки» і перегляньте схожі питання.
4. Перед іспитом: [трюкові питання](tricky-questions.md) → [поради](exam-tips.md) → [типові сценарії](typical-questions.md).

Позначки в розборах: **Суть** — що перевіряє питання; **Чому так** — обґрунтування; **⚠️ Пастка** — чим заплутують неправильні варіанти; тег `legacy` — питання про застарілу практику.

## Структура репозиторію

```
.
├── README.md                ← ви тут
├── questiones/
│   ├── README.md            ← індекс доменів
│   ├── d1-sdlc-automation/  ← D1-001.md … D1-058.md + README.md (таблиця)
│   ├── d2-configuration-management-iac/
│   ├── d3-resilient-cloud-solutions/
│   ├── d4-monitoring-logging/
│   ├── d5-incident-event-response/
│   └── d6-security-compliance/
├── guides/                  ← теорія по доменах
├── glossary.md
├── tricky-questions.md
├── typical-questions.md
├── exam-tips.md
├── course/                  ← визначення до кожної лекції курсу
├── course-plan.md
└── data/questions.json
```

## Джерела і застереження

Питання взято з п'яти наданих файлів практичних тестів (310 питань, 26 дублікатів прибрано). Це **не** справжні питання іспиту, а тренувальні. Оригінальні англомовні пояснення збережено як є, разом з посиланнями на документацію AWS. AWS постійно змінює сервіси — перед іспитом звіряйтеся з [офіційним exam guide](https://docs.aws.amazon.com/aws-certification/latest/examguides/devops-engineer-professional-02.html).
