# v1 — доменна модель

## Діаграма сутностей (спрощено)

```mermaid
erDiagram
    Defense ||--o{ Group : includes
    Defense ||--o{ Work : contains
    Group ||--o{ Student : has
    Work ||--|| Student : belongs_to
    Work ||--o| Employee : supervisor
    Work ||--o| Employee : reviewer
    Work ||--o{ TopicVersion : has
    Work ||--o{ Document : has
    Work ||--o{ Comment : has
  AcademicYear ||--o{ AnnualRole : defines
    Defense }o--|| AcademicYear : for_year
    Employee ||--o{ AnnualRole : holds
```

## Сутності

### AcademicYear (навчальний рік)
- Ідентифікатор, позначка (`2025/2026`).
- Прив'язка ролей на рік.

### Defense (Захист)
| Поле | Опис |
|------|------|
| AcademicYear | Навчальний рік |
| Type | `Bachelor` \| `Master` |
| Semester | Опційно |
| Groups | Список груп (потік) |
| Status | `Active` \| `Archived` |

Створює **адмін**. Секретар працює в контексті активного Захисту.

### Group (група)
- Назва (наприклад, `КН-41`).
- Студенти прив'язані до групи при імпорті.

### User / Student / Employee
- **Student**: ПІБ, email, група.
- **Employee**: ПІБ, email (викладач, співробітник кафедри).
- Аутентифікація через Google SSO за email.

### AnnualRole (роль на рік)
- AcademicYear + Employee + RoleType.
- RoleType: `DepartmentHead`, `DekSecretary`, `AntiPlagiarismOfficer`, `NormController`.

### Work (дипломна робота)
Один запис на студента в межах Захисту.

| Поле | Опис |
|------|------|
| DefenseId | Захист |
| StudentId | Студент |
| SupervisorId | Керівник (nullable до підтвердження) |
| ReviewerId | Рецензент (nullable) |
| LifecycleStatus | Див. [життєвий цикл](v1-Workflow-Work-Lifecycle) |
| DefenseAdmissionStatus | `NotAdmitted` \| `Admitted` |
| DefenseDate | Дата захисту (nullable, на студента) |

### TopicVersion (версія теми)
- WorkId, номер версії, текст теми.
- Status: `PendingSupervisor` \| `PendingHead` \| `Approved` \| `Rejected`.
- RejectedBy, Comment, CreatedAt.
- Після `Approved` нові версії **не створюються** (v1).

### Document (документ на допуск)
| DocumentType | Хто заповнює | Формат |
|--------------|--------------|--------|
| SupervisorFeedback | Керівник | PDF/Word |
| Review | Рецензент | PDF/Word |
| AntiPlagiarismReport | Відповідальний за антиплагіат | Файл |
| NormControl | Нормоконтролер | Статус + коментар (+ файл опційно) |

NormControlStatus: `Approved` \| `ApprovedWithRemarks` \| `NotApproved`.

### Comment
- WorkId, AuthorId, Text, CreatedAt.
- Прив'язка до роботи; @згадки — v2.

### SupervisorPool (список керівників Захисту)
- DefenseId + EmployeeId.
- Формує секретар.

## Інваріанти v1

1. Студент — **не більше однієї** активної Work на AcademicYear.
2. Work.SupervisorId — не більше одного; керівник — багато Work.
3. Тема після фінального затвердження — **immutable**.
4. DefenseAdmissionStatus = `Admitted` тільки вручну секретарем (навіть якщо всі 4 документи готові).
5. Archived Defense — тільки read-only.

## Готовність до допуску (обчислюване)

```
ReadyForAdmission =
  SupervisorFeedback.present
  AND Review.present
  AND AntiPlagiarismReport.present
  AND NormControl.status IN (Approved, ApprovedWithRemarks)
  AND TopicVersion.latest.status = Approved
  AND Supervisor.confirmed
```

Не плутати з `Admitted` — це окреме рішення секретаря.

