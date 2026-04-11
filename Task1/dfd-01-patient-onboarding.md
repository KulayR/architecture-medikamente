# DFD 01. Запись пациента и первичное оформление

## Какие данные проходят по потоку

- базовые ПДн пациента: ФИО, дата рождения, пол;
- контактные данные: телефон, email, адрес;
- данные записи: специалист, дата и время приёма;
- юридические документы: договор, согласие, анкета;
- часть медицинского контекста: жалоба или причина обращения.

## As-Is

```mermaid
flowchart LR
    patient[Пациент]
    reception[Ресепшен]
    patients[(Excel Patients)]
    journal[(Excel Journal-Doctor-FIO)]
    scans[(Файловый сервер<br/>договоры, анкеты, сканы)]
    doctor[Врач]

    patient -->|ФИО, дата рождения, телефон, email, жалоба| reception
    reception -->|создание и изменение карточки| patients
    reception -->|запись на приём| journal
    reception -->|сканирование договора и согласия| scans
    doctor -->|чтение собственного журнала| journal
```

## Что использовать в целевом потоке

- единый реестр пациента вместо Excel-файлов;
- отдельный реестр согласий и правовых оснований;
- RBAC для ресепшена и ABAC для доступа к данным пациента;
- MFA для сотрудников, TLS между всеми прикладными компонентами;
- обязательные теги `domain:patient`, `pii:basic`, `pii:contact`, `legal:consent`, `retention:*`;
- аудит создания, изменения и выгрузки документов.

## To-Be

```mermaid
flowchart LR
    patient[Пациент]
    portal["Портал пациента<br/>TLS, OIDC"]
    reception["Портал ресепшена<br/>MFA, RBAC"]
    idp["IdP / SSO<br/>AD federation"]
    registry[(Patient Registry<br/>encrypt + tags)]
    scheduling[(Scheduling Service<br/>RBAC/ABAC)]
    consent[(Consent Registry<br/>versioned)]
    docs[(Secure Document Store<br/>encrypt + immutable audit)]
    doctor["Рабочее место врача<br/>access:own-schedule"]
    audit[(Audit Log)]

    patient -->|pii:basic, pii:contact| portal
    portal -->|аутентификация| idp
    reception -->|аутентификация| idp
    portal -->|создание профиля пациента| registry
    reception -->|уточнение и верификация данных| registry
    portal -->|запись на приём| scheduling
    reception -->|подтверждение и перенос записи| scheduling
    portal -->|legal:consent| consent
    portal -->|договор и вложения с тегами| docs
    doctor -->|чтение только своего расписания| scheduling
    registry --> audit
    scheduling --> audit
    consent --> audit
    docs --> audit
```
