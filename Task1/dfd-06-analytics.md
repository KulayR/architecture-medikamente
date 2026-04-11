# DFD 06. Аналитика, BI, ML и отчётные выгрузки

## Какие данные проходят по потоку

- пациентские записи и расписания;
- медкарты и результаты лаборатории;
- платёжные и складские данные;
- производные отчёты и выгрузки для руководства.

## As-Is

```mermaid
flowchart LR
    patients[(Excel Patients)]
    journals[(Excel Journals)]
    docs[(Файлы пациента<br/>PDF, JPG, Excel)]
    lab[(Excel RegistryByDate)]
    accounting[(1С Бухгалтерия)]
    trade[(1С Торговля и склад)]
    analyst["Бизнес-аналитик<br/>Jupyter + Python"]
    reports[(Excel / PDF отчёты)]
    management[Руководство]

    patients -->|ручные выгрузки| analyst
    journals -->|ручные выгрузки| analyst
    docs -->|сырые данные без тегов| analyst
    lab -->|реестры анализов| analyst
    accounting -->|данные для P&L| analyst
    trade -->|данные для ABC-анализа| analyst
    analyst -->|отчёты и презентации| reports
    reports --> management
```

## Что использовать в целевом потоке

- отдельный контур аналитики, который не читает Excel и сканы напрямую;
- raw-слой только для контролируемой загрузки и lineage;
- витрины для BI и ML только после псевдонимизации или обезличивания;
- обязательные теги `lineage:required`, `audit:mandatory`, `transfer:anonymized-only`;
- доступ аналитика только к витринам и sandbox, а не к боевым медданным.

## To-Be

```mermaid
flowchart LR
    sources["Источники<br/>patient, medical, finance, inventory"]
    etl["ETL / ELT"]
    raw[(Raw Zone<br/>encrypt + tags)]
    catalog[(Data Catalog<br/>tags + lineage)]
    curated[(Curated Marts<br/>pseudonymized)]
    sandbox["BI / ML Sandbox<br/>approved access only"]
    analyst[Бизнес-аналитик]
    reports[(BI dashboards / reports)]
    management[Руководство]
    audit[(Audit Log)]

    sources -->|контролируемая загрузка| etl
    etl -->|сырые данные с тегами| raw
    raw -->|регистрация метаданных| catalog
    raw -->|очистка, псевдонимизация| curated
    catalog -->|политики и lineage| curated
    curated -->|ограниченный доступ| sandbox
    analyst -->|работа только с витринами| sandbox
    sandbox -->|отчёты без лишних ПДн| reports
    reports --> management
    raw --> audit
    curated --> audit
    sandbox --> audit
```
