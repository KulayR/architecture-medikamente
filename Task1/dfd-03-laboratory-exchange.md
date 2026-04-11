# DFD 03. Обмен данными с лабораторией

## Какие данные проходят по потоку

- направление на анализ;
- идентификатор пациента и сведения, необходимые лаборатории;
- статус лабораторного заказа;
- результаты анализов и заключения.

## As-Is

```mermaid
flowchart LR
    doctor[Врач]
    reception[Ресепшен]
    registry[(Папка Laboratory Registry<br/>Excel RegistryByDate)]
    lab[Внешняя лаборатория]

    doctor -->|назначение анализа| reception
    reception -->|формирование дневного реестра| registry
    registry -->|Excel с ПДн и медданными| lab
    lab -->|результаты и статусы в файле| registry
    doctor -->|чтение результатов| registry
```

## Что использовать в целевом потоке

- API-контракт с allowlist полей и schema validation;
- mTLS и сервисная аутентификация для внешнего обмена;
- псевдоним пациента или внешний токен вместо широкого набора идентификаторов;
- отдельный журнал внешних передач и ошибок;
- теги `domain:integration`, `health:lab`, `transfer:external-lab`.

## To-Be

```mermaid
flowchart LR
    doctor["Рабочее место врача"]
    orders[(Lab Orders Service<br/>minimized payload)]
    mapping[(Patient Token Mapping<br/>pseudonymized)]
    gateway["API Gateway<br/>mTLS + schema validation"]
    lab[Внешняя лаборатория]
    results[(Results Service / EMR)]
    audit[(Audit Log)]

    doctor -->|создать направление| orders
    orders -->|внутренний patient_id| mapping
    mapping -->|patient_token| gateway
    orders -->|order data + минимум полей| gateway
    gateway -->|контрактованный запрос| lab
    lab -->|результат и статус заказа| gateway
    gateway -->|валидированный ответ| results
    results -->|результат анализа врачу| doctor
    orders --> audit
    gateway --> audit
    results --> audit
```
