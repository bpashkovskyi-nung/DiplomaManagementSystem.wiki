# v1 â€” Ð´Ð¾Ð¼ÐµÐ½Ð½Ð° Ð¼Ð¾Ð´ÐµÐ»ÑŒ

## Ð”Ñ–Ð°Ð³Ñ€Ð°Ð¼Ð° ÑÑƒÑ‚Ð½Ð¾ÑÑ‚ÐµÐ¹ (ÑÐ¿Ñ€Ð¾Ñ‰ÐµÐ½Ð¾)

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

## Ð¡ÑƒÑ‚Ð½Ð¾ÑÑ‚Ñ–

### AcademicYear (Ð½Ð°Ð²Ñ‡Ð°Ð»ÑŒÐ½Ð¸Ð¹ Ñ€Ñ–Ðº)
- Ð†Ð´ÐµÐ½Ñ‚Ð¸Ñ„Ñ–ÐºÐ°Ñ‚Ð¾Ñ€, Ð¿Ð¾Ð·Ð½Ð°Ñ‡ÐºÐ° (`2025/2026`).
- ÐŸÑ€Ð¸Ð²'ÑÐ·ÐºÐ° Ñ€Ð¾Ð»ÐµÐ¹ Ð½Ð° Ñ€Ñ–Ðº.

### Defense (Ð—Ð°Ñ…Ð¸ÑÑ‚)
| ÐŸÐ¾Ð»Ðµ | ÐžÐ¿Ð¸Ñ |
|------|------|
| AcademicYear | ÐÐ°Ð²Ñ‡Ð°Ð»ÑŒÐ½Ð¸Ð¹ Ñ€Ñ–Ðº |
| Type | `Bachelor` \| `Master` |
| Semester | ÐžÐ¿Ñ†Ñ–Ð¹Ð½Ð¾ |
| Groups | Ð¡Ð¿Ð¸ÑÐ¾Ðº Ð³Ñ€ÑƒÐ¿ (Ð¿Ð¾Ñ‚Ñ–Ðº) |
| Status | `Active` \| `Archived` |

Ð¡Ñ‚Ð²Ð¾Ñ€ÑŽÑ” **Ð°Ð´Ð¼Ñ–Ð½**. Ð¡ÐµÐºÑ€ÐµÑ‚Ð°Ñ€ Ð¿Ñ€Ð°Ñ†ÑŽÑ” Ð² ÐºÐ¾Ð½Ñ‚ÐµÐºÑÑ‚Ñ– Ð°ÐºÑ‚Ð¸Ð²Ð½Ð¾Ð³Ð¾ Ð—Ð°Ñ…Ð¸ÑÑ‚Ñƒ.

### Group (Ð³Ñ€ÑƒÐ¿Ð°)
- ÐÐ°Ð·Ð²Ð° (Ð½Ð°Ð¿Ñ€Ð¸ÐºÐ»Ð°Ð´, `ÐšÐ-41`).
- Ð¡Ñ‚ÑƒÐ´ÐµÐ½Ñ‚Ð¸ Ð¿Ñ€Ð¸Ð²'ÑÐ·Ð°Ð½Ñ– Ð´Ð¾ Ð³Ñ€ÑƒÐ¿Ð¸ Ð¿Ñ€Ð¸ Ñ–Ð¼Ð¿Ð¾Ñ€Ñ‚Ñ–.

### User / Student / Employee
- **Student**: ÐŸÐ†Ð‘, email, Ð³Ñ€ÑƒÐ¿Ð°.
- **Employee**: ÐŸÐ†Ð‘, email (Ð²Ð¸ÐºÐ»Ð°Ð´Ð°Ñ‡, ÑÐ¿Ñ–Ð²Ñ€Ð¾Ð±Ñ–Ñ‚Ð½Ð¸Ðº ÐºÐ°Ñ„ÐµÐ´Ñ€Ð¸).
- ÐÑƒÑ‚ÐµÐ½Ñ‚Ð¸Ñ„Ñ–ÐºÐ°Ñ†Ñ–Ñ Ñ‡ÐµÑ€ÐµÐ· Google SSO Ð·Ð° email.

### AnnualRole (Ñ€Ð¾Ð»ÑŒ Ð½Ð° Ñ€Ñ–Ðº)
- AcademicYear + Employee + RoleType.
- RoleType: `DepartmentHead`, `DekSecretary`, `AntiPlagiarismOfficer`, `NormController`.

### Work (Ð´Ð¸Ð¿Ð»Ð¾Ð¼Ð½Ð° Ñ€Ð¾Ð±Ð¾Ñ‚Ð°)
ÐžÐ´Ð¸Ð½ Ð·Ð°Ð¿Ð¸Ñ Ð½Ð° ÑÑ‚ÑƒÐ´ÐµÐ½Ñ‚Ð° Ð² Ð¼ÐµÐ¶Ð°Ñ… Ð—Ð°Ñ…Ð¸ÑÑ‚Ñƒ.

| ÐŸÐ¾Ð»Ðµ | ÐžÐ¿Ð¸Ñ |
|------|------|
| DefenseId | Ð—Ð°Ñ…Ð¸ÑÑ‚ |
| StudentId | Ð¡Ñ‚ÑƒÐ´ÐµÐ½Ñ‚ |
| SupervisorId | ÐšÐµÑ€Ñ–Ð²Ð½Ð¸Ðº (nullable Ð´Ð¾ Ð¿Ñ–Ð´Ñ‚Ð²ÐµÑ€Ð´Ð¶ÐµÐ½Ð½Ñ) |
| ReviewerId | Ð ÐµÑ†ÐµÐ½Ð·ÐµÐ½Ñ‚ (nullable) |
| LifecycleStatus | Ð”Ð¸Ð². [Ð¶Ð¸Ñ‚Ñ‚Ñ”Ð²Ð¸Ð¹ Ñ†Ð¸ÐºÐ»](v1-Workflow-Work-Lifecycle) |
| DefenseAdmissionStatus | `NotAdmitted` \| `Admitted` |
| DefenseDate | Ð”Ð°Ñ‚Ð° Ð·Ð°Ñ…Ð¸ÑÑ‚Ñƒ (nullable, Ð½Ð° ÑÑ‚ÑƒÐ´ÐµÐ½Ñ‚Ð°) |

### TopicVersion (Ð²ÐµÑ€ÑÑ–Ñ Ñ‚ÐµÐ¼Ð¸)
- WorkId, Ð½Ð¾Ð¼ÐµÑ€ Ð²ÐµÑ€ÑÑ–Ñ—, Ñ‚ÐµÐºÑÑ‚ Ñ‚ÐµÐ¼Ð¸.
- Status: `PendingSupervisor` \| `PendingHead` \| `Approved` \| `Rejected`.
- RejectedBy, Comment, CreatedAt.
- ÐŸÑ–ÑÐ»Ñ `Approved` Ð½Ð¾Ð²Ñ– Ð²ÐµÑ€ÑÑ–Ñ— **Ð½Ðµ ÑÑ‚Ð²Ð¾Ñ€ÑŽÑŽÑ‚ÑŒÑÑ** (v1).

### Document (Ð´Ð¾ÐºÑƒÐ¼ÐµÐ½Ñ‚ Ð½Ð° Ð´Ð¾Ð¿ÑƒÑÐº)
| DocumentType | Ð¥Ñ‚Ð¾ Ð·Ð°Ð¿Ð¾Ð²Ð½ÑŽÑ” | Ð¤Ð¾Ñ€Ð¼Ð°Ñ‚ |
|--------------|--------------|--------|
| SupervisorFeedback | ÐšÐµÑ€Ñ–Ð²Ð½Ð¸Ðº | PDF/Word |
| Review | Ð ÐµÑ†ÐµÐ½Ð·ÐµÐ½Ñ‚ | PDF/Word |
| AntiPlagiarismReport | Ð’Ñ–Ð´Ð¿Ð¾Ð²Ñ–Ð´Ð°Ð»ÑŒÐ½Ð¸Ð¹ Ð·Ð° Ð°Ð½Ñ‚Ð¸Ð¿Ð»Ð°Ð³Ñ–Ð°Ñ‚ | Ð¤Ð°Ð¹Ð» |
| NormControl | ÐÐ¾Ñ€Ð¼Ð¾ÐºÐ¾Ð½Ñ‚Ñ€Ð¾Ð»ÐµÑ€ | Ð¡Ñ‚Ð°Ñ‚ÑƒÑ + ÐºÐ¾Ð¼ÐµÐ½Ñ‚Ð°Ñ€ (+ Ñ„Ð°Ð¹Ð» Ð¾Ð¿Ñ†Ñ–Ð¹Ð½Ð¾) |

NormControlStatus: `Approved` \| `ApprovedWithRemarks` \| `NotApproved`.

### Comment
- WorkId, AuthorId, Text, CreatedAt.
- ÐŸÑ€Ð¸Ð²'ÑÐ·ÐºÐ° Ð´Ð¾ Ñ€Ð¾Ð±Ð¾Ñ‚Ð¸; @Ð·Ð³Ð°Ð´ÐºÐ¸ â€” v2.

### SupervisorPool (ÑÐ¿Ð¸ÑÐ¾Ðº ÐºÐµÑ€Ñ–Ð²Ð½Ð¸ÐºÑ–Ð² Ð—Ð°Ñ…Ð¸ÑÑ‚Ñƒ)
- DefenseId + EmployeeId.
- Ð¤Ð¾Ñ€Ð¼ÑƒÑ” ÑÐµÐºÑ€ÐµÑ‚Ð°Ñ€.

## Ð†Ð½Ð²Ð°Ñ€Ñ–Ð°Ð½Ñ‚Ð¸ v1

1. Ð¡Ñ‚ÑƒÐ´ÐµÐ½Ñ‚ â€” **Ð½Ðµ Ð±Ñ–Ð»ÑŒÑˆÐµ Ð¾Ð´Ð½Ñ–Ñ”Ñ—** Ð°ÐºÑ‚Ð¸Ð²Ð½Ð¾Ñ— Work Ð½Ð° AcademicYear.
2. Work.SupervisorId â€” Ð½Ðµ Ð±Ñ–Ð»ÑŒÑˆÐµ Ð¾Ð´Ð½Ð¾Ð³Ð¾; ÐºÐµÑ€Ñ–Ð²Ð½Ð¸Ðº â€” Ð±Ð°Ð³Ð°Ñ‚Ð¾ Work.
3. Ð¢ÐµÐ¼Ð° Ð¿Ñ–ÑÐ»Ñ Ñ„Ñ–Ð½Ð°Ð»ÑŒÐ½Ð¾Ð³Ð¾ Ð·Ð°Ñ‚Ð²ÐµÑ€Ð´Ð¶ÐµÐ½Ð½Ñ â€” **immutable**.
4. DefenseAdmissionStatus = `Admitted` Ñ‚Ñ–Ð»ÑŒÐºÐ¸ Ð²Ñ€ÑƒÑ‡Ð½Ñƒ ÑÐµÐºÑ€ÐµÑ‚Ð°Ñ€ÐµÐ¼ (Ð½Ð°Ð²Ñ–Ñ‚ÑŒ ÑÐºÑ‰Ð¾ Ð²ÑÑ– 4 Ð´Ð¾ÐºÑƒÐ¼ÐµÐ½Ñ‚Ð¸ Ð³Ð¾Ñ‚Ð¾Ð²Ñ–).
5. Archived Defense â€” Ñ‚Ñ–Ð»ÑŒÐºÐ¸ read-only.

## Ð“Ð¾Ñ‚Ð¾Ð²Ð½Ñ–ÑÑ‚ÑŒ Ð´Ð¾ Ð´Ð¾Ð¿ÑƒÑÐºÑƒ (Ð¾Ð±Ñ‡Ð¸ÑÐ»ÑŽÐ²Ð°Ð½Ðµ)

```
ReadyForAdmission =
  SupervisorFeedback.present
  AND Review.present
  AND AntiPlagiarismReport.present
  AND NormControl.status IN (Approved, ApprovedWithRemarks)
  AND TopicVersion.latest.status = Approved
  AND Supervisor.confirmed
```

ÐÐµ Ð¿Ð»ÑƒÑ‚Ð°Ñ‚Ð¸ Ð· `Admitted` â€” Ñ†Ðµ Ð¾ÐºÑ€ÐµÐ¼Ðµ Ñ€Ñ–ÑˆÐµÐ½Ð½Ñ ÑÐµÐºÑ€ÐµÑ‚Ð°Ñ€Ñ.

