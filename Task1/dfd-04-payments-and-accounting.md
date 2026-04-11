# DFD 04. Оплата и бухгалтерский учёт

## Какие данные проходят по потоку

- идентификатор услуги и счёта;
- связь пациента с оплатой;
- сумма, статус оплаты, чек;
- бухгалтерские проводки и отчётные данные.

## As-Is

```mermaid
flowchart LR
    patient[Пациент]
    cashier[Кассир]
    cashxls[(Excel кассира)]
    kkm[ККМ]
    accounting[(1С Бухгалтерия предприятия)]
    bookkeeper[Бухгалтер]

    patient -->|оплата медицинской услуги| cashier
    cashier -->|двойной учёт и ручные копии| cashxls
    cashier -->|принятие оплаты| kkm
    kkm -->|информация о платеже<br/>TCP/IP + OLE| accounting
    bookkeeper -->|процессинг платежей| accounting
```

## Что использовать в целевом потоке

- убрать теневой Excel-учёт и оставить единый биллинговый контур;
- отделить финансовый домен от медицинского;
- передавать в оплату `invoice_id`, `service_code`, `patient_token`, но не диагноз;
- использовать сервисные аккаунты и подписанные события от кассового контура;
- теги `domain:finance`, `finance:payment`, `access:finance`.

## To-Be

```mermaid
flowchart LR
    patient[Пациент]
    reception["CRM / Ресепшен"]
    cashier["Кассовое рабочее место<br/>MFA + RBAC"]
    billing[(Billing Service<br/>finance domain)]
    kkmadapter["KKM Adapter<br/>signed events"]
    kkm[ККМ]
    erp[(Finance ERP / Accounting)]
    audit[(Audit Log)]

    reception -->|invoice_id, service_code| billing
    patient -->|оплата по invoice_id| cashier
    cashier -->|patient_token, amount, payment_method| billing
    billing -->|фискальное событие| kkmadapter
    kkmadapter -->|чек и статус операции| kkm
    billing -->|только finance:* данные| erp
    billing --> audit
    kkmadapter --> audit
    erp --> audit
```
