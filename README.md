# Contract Registry System

Внутреннее корпоративное веб-приложение для учета договоров организации.

## Описание

Contract Registry System — это система, которая на первом этапе заменяет Excel-реестр договоров, расположенный на сервере организации.

Система предназначена для:

* ведения реестра договоров;
* учета контрагентов;
* поиска и фильтрации договоров;
* контроля сроков действия договоров;
* хранения файлов договоров в будущей версии;
* внутреннего визирования документов в следующих версиях.

## Этапы развития

### MVP / Версия 1

Реестр договоров:

* авторизация пользователей;
* роли пользователей;
* справочник контрагентов;
* карточки договоров;
* поиск и фильтрация;
* уведомления о сроках окончания договоров.

### Версия 1.1

Хранение файлов договоров:

* загрузка файлов;
* просмотр списка файлов;
* скачивание файлов;
* проверка прав доступа.

### Версия 2

Внутреннее визирование документов:

* создание внутренних документов;
* назначение сотрудников для ознакомления;
* подтверждение ознакомления;
* просмотр статусов подтверждения;
* лист ознакомления.

## Технологический стек

### Frontend

* Angular
* TypeScript
* Angular Material
* RxJS

### Backend

* NestJS
* TypeScript
* Prisma ORM

### Database

* PostgreSQL

### Infrastructure

* Docker
* Docker Compose
* GitHub Issues
* GitHub Projects

## Документация

Документация проекта находится в папке:

```text
docs/
```

Основные документы:

* `docs/01_Project/Vision.md`
* `docs/01_Project/Glossary.md`
* `docs/02_Requirements/FunctionalRequirements.md`
* `docs/02_Requirements/NonFunctionalRequirements.md`
* `docs/02_Requirements/UserStories.md`
* `docs/03_Analysis/BusinessProcesses.md`
* `docs/03_Analysis/DomainModel.md`
* `docs/04_Architecture/Architecture.md`
* `docs/04_Architecture/ADR.md`
* `docs/04_Architecture/GitWorkflow.md`
* `docs/05_Database/DatabaseDesign.md`
* `docs/06_Roadmap/ProductBacklog.md`
* `docs/06_Roadmap/Roadmap.md`

## Статус проекта

Проект находится на этапе проектирования и подготовки MVP.

## Цель проекта

Создать полезную внутреннюю систему для учета договоров и постепенно развить ее в корпоративное приложение для работы с документами.
