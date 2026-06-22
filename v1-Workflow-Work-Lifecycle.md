# Життєвий цикл роботи (v1)

## Статуси LifecycleStatus

```mermaid
stateDiagram-v2
    [*] --> AwaitingSupervisor
    AwaitingSupervisor --> SupervisorConfirmed: керівник підтвердив
    AwaitingSupervisor --> AwaitingSupervisor: студент обрав іншого
    SupervisorConfirmed --> TopicInReview: студент подав тему
    TopicInReview --> TopicApproved: завідувач затвердив
    TopicInReview --> TopicInReview: відхилено, нова версія
    TopicApproved --> DocumentsInProgress: збір документів
    DocumentsInProgress --> ReadyForAdmission: всі 4 документи OK
    ReadyForAdmission --> Admitted: секретар допустив
    Admitted --> [*]
```

## Опис етапів

| Статус | Що відбувається |
|--------|-----------------|
| `AwaitingSupervisor` | Студент обирає керівника зі списку Захисту |
| `SupervisorConfirmed` | Керівник підтвердив; студент може подати тему |
| `TopicInReview` | Тема на погодженні (керівник → завідувач) |
| `TopicApproved` | Тема затверджена, immutable |
| `DocumentsInProgress` | Збір 4 документів на допуск |
| `ReadyForAdmission` | Все зібрано; чекає рішення секретаря |
| `Admitted` | Допущено + дата захисту на студента |

## Паралельність документів

Після `TopicApproved` документи можуть заповнюватися **в будь-якому порядку**:
- відгук керівника
- рецензія (після призначення рецензента секретарем)
- звіт антиплагіату
- нормоконтроль

Система завжди показує **які саме відсутні**.

## Окремо: DefenseAdmissionStatus

| Значення | Опис |
|----------|------|
| `NotAdmitted` | За замовчуванням |
| `Admitted` | Секретар вручну; + `DefenseDate` |

## v2+

Після захисту: `Defended`, оцінка, протокол — див. [v2-roadmap](v2-Roadmap).

