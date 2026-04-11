# DFD 05. Склад и учёт ТМЦ

## Какие данные проходят по потоку

- сведения о ТМЦ, закупках и поставщиках;
- акты приёмки и списания;
- бухгалтерские данные по отражению операций;
- коммерчески чувствительные реквизиты закупок.

## As-Is

```mermaid
flowchart LR
    warehouse[Сотрудник склада]
    trade[(1С Торговля и склад)]
    accounting[(1С Бухгалтерия предприятия)]
    bookkeeper[Бухгалтер]

    warehouse -->|учёт ТМЦ и закупок| trade
    trade -->|внутриплатформенный обмен OLE| accounting
    accounting -->|сверка и обратные изменения| trade
    bookkeeper -->|проводки и закрытие периода| accounting
```

## Что использовать в целевом потоке

- сервисную интеграцию вместо общего доверенного файлового режима;
- изоляцию ролей склада, бухгалтерии и администрирования;
- журналирование операций списания, перемещения и корректировок;
- теги `domain:inventory`, `commercial:restricted`, `access:warehouse`;
- отказ от доступа к пациентским или медицинским данным из складского домена.

## To-Be

```mermaid
flowchart LR
    warehouse[Сотрудник склада]
    inventoryui["Inventory UI<br/>MFA + RBAC"]
    inventory[(Inventory Service)]
    sync["ERP Sync Service<br/>service account"]
    erp[(Accounting / ERP)]
    audit[(Audit Log)]

    warehouse -->|приёмка, перемещение, списание| inventoryui
    inventoryui -->|операции склада| inventory
    inventory -->|подписанные события| sync
    sync -->|минимальный набор бухгалтерских полей| erp
    inventory --> audit
    sync --> audit
    erp --> audit
```
