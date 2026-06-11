Связанные документы:

- [[Vision]]
    
- [[Glossary]]
    
- [[BusinessProcesses]]
    
- [[FunctionalRequirements]]
    
- [[NonFunctionalRequirements]]
    
- [[UserStories]]
    
- [[DomainModel]]
    
- [[Architecture]]
    
- [[Roadmap]]
    

---

## 1. Назначение документа

Данный документ описывает проект базы данных системы.

Документ используется для проектирования структуры PostgreSQL, подготовки ORM-моделей, миграций, API и связей между основными сущностями системы.

База данных проектируется с учетом поэтапного развития продукта:

- MVP / Версия 1 — реестр договоров;
    
- Версия 1.1 — хранение файлов договоров;
    
- Версия 2 — внутреннее визирование документов;
    
- Версия 3 — развитие в корпоративную систему.
    

---

## 2. Общие принципы проектирования базы данных

При проектировании базы данных используются следующие принципы:

- данные должны храниться структурированно;
    
- дублирование данных должно быть минимальным;
    
- справочные данные должны выноситься в отдельные таблицы;
    
- связи между сущностями должны задаваться через внешние ключи;
    
- важные поля должны иметь ограничения;
    
- для часто используемых полей поиска должны быть предусмотрены индексы;
    
- физическое удаление важных данных желательно заменять архивированием или отключением;
    
- структура БД должна позволять дальнейшее расширение системы.
    

---

## 3. Схема базы данных MVP / Версия 1

На этапе MVP используются следующие основные таблицы:

- `roles`;
    
- `users`;
    
- `counterparties`;
    
- `contract_statuses`;
    
- `contract_directions`;
    
- `contracts`;
    
- `notifications`.
    

---

# 4. Таблица roles

## 4.1. Назначение

Таблица `roles` хранит роли пользователей системы.

Роль определяет набор действий, доступных пользователю.

## 4.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор роли|
|name|varchar(100)|Да|Название роли|
|code|varchar(50)|Да|Код роли|
|description|text|Нет|Описание роли|
|created_at|timestamp|Да|Дата создания|
|updated_at|timestamp|Да|Дата обновления|

## 4.3. Предварительные значения

|code|name|
|---|---|
|admin|Администратор|
|lawyer|Юрист|
|employee|Сотрудник|
|manager|Руководитель|

## 4.4. Ограничения

- `id` — первичный ключ;
    
- `code` — уникальное поле;
    
- `name` — обязательное поле.
    

---

# 5. Таблица users

## 5.1. Назначение

Таблица `users` хранит учетные записи пользователей системы.

## 5.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор пользователя|
|full_name|varchar(255)|Да|ФИО пользователя|
|login|varchar(100)|Да|Логин пользователя|
|email|varchar(255)|Нет|Email пользователя|
|password_hash|varchar(255)|Да|Хэш пароля|
|position|varchar(255)|Нет|Должность|
|role_id|uuid|Да|Ссылка на роль|
|is_active|boolean|Да|Признак активности учетной записи|
|created_at|timestamp|Да|Дата создания|
|updated_at|timestamp|Да|Дата обновления|

## 5.3. Ограничения

- `id` — первичный ключ;
    
- `role_id` — внешний ключ на `roles.id`;
    
- `login` — уникальное поле;
    
- `email` — уникальное поле, если указано;
    
- `is_active` по умолчанию `true`.
    

## 5.4. Примечания

Физическое удаление пользователей нежелательно. Если пользователь больше не должен иметь доступ к системе, его учетная запись должна быть отключена через поле `is_active`.

---

# 6. Таблица counterparties

## 6.1. Назначение

Таблица `counterparties` хранит сведения о контрагентах.

Контрагент соответствует полю “Название организации” в текущем Excel-реестре.

## 6.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор контрагента|
|name|varchar(255)|Да|Наименование организации|
|inn|varchar(12)|Нет|ИНН|
|kpp|varchar(9)|Нет|КПП|
|ogrn|varchar(15)|Нет|ОГРН|
|address|text|Нет|Адрес|
|phone|varchar(50)|Нет|Телефон|
|email|varchar(255)|Нет|Email|
|bank_details|text|Нет|Банковские реквизиты|
|note|text|Нет|Примечание|
|is_active|boolean|Да|Признак активности|
|created_at|timestamp|Да|Дата создания|
|updated_at|timestamp|Да|Дата обновления|

## 6.3. Ограничения

- `id` — первичный ключ;
    
- `name` — обязательное поле;
    
- `is_active` по умолчанию `true`.
    

## 6.4. Индексы

Предварительные индексы:

- индекс по `name`;
    
- индекс по `inn`.
    

## 6.5. Примечания

ИНН, КПП и ОГРН не делаются обязательными на этапе MVP, так как в текущем Excel-реестре основным полем является название организации.

---

# 7. Таблица contract_statuses

## 7.1. Назначение

Таблица `contract_statuses` хранит статусы договоров.

## 7.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор статуса|
|name|varchar(100)|Да|Название статуса|
|code|varchar(50)|Да|Код статуса|
|description|text|Нет|Описание|
|is_active|boolean|Да|Признак активности|
|created_at|timestamp|Да|Дата создания|
|updated_at|timestamp|Да|Дата обновления|

## 7.3. Предварительные значения

|code|name|
|---|---|
|active|Действующий|
|completed|Завершен|
|terminated|Расторгнут|
|archived|Архивный|

## 7.4. Ограничения

- `id` — первичный ключ;
    
- `code` — уникальное поле;
    
- `name` — обязательное поле;
    
- `is_active` по умолчанию `true`.
    

---

# 8. Таблица contract_directions

## 8.1. Назначение

Таблица `contract_directions` хранит признак договора.

В текущем Excel-реестре используется:

- Д — доходный;
    
- Р — расходный.
    

## 8.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор признака|
|code|varchar(10)|Да|Код признака|
|name|varchar(100)|Да|Название признака|
|description|text|Нет|Описание|
|is_active|boolean|Да|Признак активности|

## 8.3. Предварительные значения

|code|name|
|---|---|
|income|Доходный|
|expense|Расходный|

## 8.4. Ограничения

- `id` — первичный ключ;
    
- `code` — уникальное поле;
    
- `name` — обязательное поле.
    

---

# 9. Таблица contracts

## 9.1. Назначение

Таблица `contracts` хранит карточки договоров.

В MVP договор считается уже подписанным и действующим. Система не выполняет согласование договора до подписания.

## 9.2. Соответствие текущему Excel-реестру

|Поле Excel-реестра|Поле в БД|
|---|---|
|№ п/п|id|
|№ договора контрагента|number|
|Дата договора|contract_date|
|Название организации|counterparty_id|
|Наименование услуг|subject|
|Сумма договора|amount|
|Срок действия|validity_period_text / end_date|
|Пролонгация|prolongation_terms|
|Исполнитель|responsible_user_id|
|Примечания|note|
|Признак|direction_id|

## 9.3. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор договора|
|number|varchar(100)|Да|Номер договора|
|contract_date|date|Да|Дата договора|
|counterparty_id|uuid|Да|Ссылка на контрагента|
|subject|text|Да|Предмет договора / наименование услуг|
|amount|numeric(14,2)|Нет|Сумма договора|
|validity_period_text|text|Нет|Срок действия в свободной форме|
|end_date|date|Нет|Дата окончания договора для уведомлений|
|is_indefinite|boolean|Да|Признак бессрочного договора|
|prolongation_terms|text|Нет|Условия пролонгации|
|responsible_user_id|uuid|Нет|Ответственный исполнитель от организации|
|note|text|Нет|Примечание|
|status_id|uuid|Да|Ссылка на статус договора|
|direction_id|uuid|Да|Ссылка на признак договора|
|created_by_id|uuid|Да|Пользователь, создавший запись|
|created_at|timestamp|Да|Дата создания записи|
|updated_at|timestamp|Да|Дата последнего обновления|

## 9.4. Ограничения

- `id` — первичный ключ;
    
- `counterparty_id` — внешний ключ на `counterparties.id`;
    
- `status_id` — внешний ключ на `contract_statuses.id`;
    
- `direction_id` — внешний ключ на `contract_directions.id`;
    
- `responsible_user_id` — внешний ключ на `users.id`;
    
- `created_by_id` — внешний ключ на `users.id`;
    
- `number` — обязательное поле;
    
- `contract_date` — обязательное поле;
    
- `subject` — обязательное поле;
    
- `is_indefinite` по умолчанию `false`.
    

## 9.5. Индексы

Предварительные индексы:

- индекс по `number`;
    
- индекс по `contract_date`;
    
- индекс по `end_date`;
    
- индекс по `counterparty_id`;
    
- индекс по `status_id`;
    
- индекс по `direction_id`;
    
- индекс по `responsible_user_id`.
    

## 9.6. Примечания

Поле `validity_period_text` необходимо для сохранения гибкости текущего Excel-реестра, где срок действия может указываться в свободной форме.

Поле `end_date` используется для автоматического контроля сроков и уведомлений.

Если договор бессрочный, поле `is_indefinite` устанавливается в `true`, а `end_date` может быть пустым.

Номер договора на этапе MVP не делается уникальным, так как номер указывается со стороны контрагента, и необходимо уточнить, возможны ли совпадения.

---

# 10. Таблица notifications

## 10.1. Назначение

Таблица `notifications` хранит уведомления пользователей.

На этапе MVP основное назначение уведомлений — напоминания о приближении срока окончания договора.

## 10.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор уведомления|
|recipient_user_id|uuid|Да|Получатель уведомления|
|contract_id|uuid|Нет|Связанный договор|
|type|varchar(100)|Да|Тип уведомления|
|title|varchar(255)|Да|Заголовок уведомления|
|message|text|Да|Текст уведомления|
|event_date|date|Нет|Дата события|
|is_read|boolean|Да|Признак просмотра|
|read_at|timestamp|Нет|Дата и время просмотра|
|created_at|timestamp|Да|Дата создания|

## 10.3. Ограничения

- `id` — первичный ключ;
    
- `recipient_user_id` — внешний ключ на `users.id`;
    
- `contract_id` — внешний ключ на `contracts.id`;
    
- `is_read` по умолчанию `false`.
    

## 10.4. Индексы

Предварительные индексы:

- индекс по `recipient_user_id`;
    
- индекс по `contract_id`;
    
- индекс по `is_read`;
    
- индекс по `created_at`.
    

---

# 11. Схема базы данных версии 1.1

В версии 1.1 добавляется таблица:

- `attachments`.
    

---

# 12. Таблица attachments

## 12.1. Назначение

Таблица `attachments` хранит сведения о файлах, прикрепленных к договорам.

В будущих версиях эта же таблица может использоваться для файлов внутренних документов.

## 12.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор файла|
|contract_id|uuid|Нет|Связанный договор|
|internal_document_id|uuid|Нет|Связанный внутренний документ будущей версии|
|file_name|varchar(255)|Да|Имя файла в хранилище|
|original_file_name|varchar(255)|Да|Оригинальное имя файла|
|file_path|text|Да|Путь к файлу или ключ хранения|
|mime_type|varchar(100)|Да|MIME-тип файла|
|size_bytes|bigint|Да|Размер файла в байтах|
|uploaded_by_id|uuid|Да|Пользователь, загрузивший файл|
|uploaded_at|timestamp|Да|Дата и время загрузки|
|is_active|boolean|Да|Признак активности файла|

## 12.3. Ограничения

- `id` — первичный ключ;
    
- `contract_id` — внешний ключ на `contracts.id`;
    
- `uploaded_by_id` — внешний ключ на `users.id`;
    
- `is_active` по умолчанию `true`.
    

## 12.4. Индексы

Предварительные индексы:

- индекс по `contract_id`;
    
- индекс по `uploaded_by_id`;
    
- индекс по `uploaded_at`.
    

## 12.5. Примечания

Для версии 1.1 поле `contract_id` используется для связи файла с договором.

Поле `internal_document_id` добавляется позже, при реализации внутренних документов. На этапе MVP его можно не создавать физически, но учитывать при проектировании.

Файл не должен быть доступен пользователю напрямую по публичной ссылке. Доступ к файлу должен выполняться через backend с проверкой прав.

---

# 13. Схема базы данных версии 2

В версии 2 добавляются таблицы:

- `internal_document_types`;
    
- `internal_document_statuses`;
    
- `internal_documents`;
    
- `document_approvals`.
    

---

# 14. Таблица internal_document_types

## 14.1. Назначение

Таблица `internal_document_types` хранит типы внутренних документов.

## 14.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор типа|
|name|varchar(100)|Да|Название типа|
|code|varchar(50)|Да|Код типа|
|description|text|Нет|Описание|
|is_active|boolean|Да|Признак активности|

## 14.3. Предварительные значения

|code|name|
|---|---|
|memo|Служебная записка|
|statement|Заявление|
|order|Распоряжение|
|other|Иной документ|

---

# 15. Таблица internal_document_statuses

## 15.1. Назначение

Таблица `internal_document_statuses` хранит статусы внутренних документов.

## 15.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор статуса|
|name|varchar(100)|Да|Название статуса|
|code|varchar(50)|Да|Код статуса|
|description|text|Нет|Описание|
|is_active|boolean|Да|Признак активности|

## 15.3. Предварительные значения

|code|name|
|---|---|
|draft|Черновик|
|in_review|На ознакомлении|
|completed|Завершен|
|canceled|Отменен|
|archived|Архивный|

---

# 16. Таблица internal_documents

## 16.1. Назначение

Таблица `internal_documents` хранит внутренние документы организации.

Внутренний документ не является договором и используется для служебных записок, заявлений, распоряжений и иных документов.

## 16.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор внутреннего документа|
|title|varchar(255)|Да|Название документа|
|type_id|uuid|Да|Тип документа|
|status_id|uuid|Да|Статус документа|
|description|text|Нет|Описание|
|document_date|date|Нет|Дата документа|
|confirmation_deadline|date|Нет|Срок подтверждения|
|initiator_id|uuid|Да|Инициатор документа|
|comment|text|Нет|Комментарий|
|created_at|timestamp|Да|Дата создания|
|updated_at|timestamp|Да|Дата обновления|

## 16.3. Ограничения

- `id` — первичный ключ;
    
- `type_id` — внешний ключ на `internal_document_types.id`;
    
- `status_id` — внешний ключ на `internal_document_statuses.id`;
    
- `initiator_id` — внешний ключ на `users.id`.
    

---

# 17. Таблица document_approvals

## 17.1. Назначение

Таблица `document_approvals` хранит задачи и результаты визирования внутренних документов.

Одна запись соответствует одному сотруднику, которому назначен один внутренний документ.

## 17.2. Поля таблицы

|Поле|Тип данных|Обязательное|Описание|
|---|---|---|---|
|id|uuid|Да|Уникальный идентификатор подтверждения|
|internal_document_id|uuid|Да|Внутренний документ|
|employee_id|uuid|Да|Сотрудник, которому назначено подтверждение|
|status|varchar(50)|Да|Статус подтверждения|
|confirmed_at|timestamp|Нет|Дата и время подтверждения|
|comment|text|Нет|Комментарий сотрудника|
|created_at|timestamp|Да|Дата создания задачи|
|updated_at|timestamp|Да|Дата обновления|

## 17.3. Предварительные значения status

|status|Описание|
|---|---|
|pending|Ожидает подтверждения|
|confirmed|Подтверждено|
|rejected|Отклонено|
|overdue|Просрочено|

## 17.4. Ограничения

- `id` — первичный ключ;
    
- `internal_document_id` — внешний ключ на `internal_documents.id`;
    
- `employee_id` — внешний ключ на `users.id`;
    
- пара `internal_document_id + employee_id` должна быть уникальной.
    

## 17.5. Индексы

Предварительные индексы:

- индекс по `internal_document_id`;
    
- индекс по `employee_id`;
    
- индекс по `status`.
    

---

# 18. Общая ER-диаграмма MVP

```mermaid
erDiagram
    roles ||--o{ users : has
    users ||--o{ contracts : responsible_for
    users ||--o{ contracts : created_by
    counterparties ||--o{ contracts : has
    contract_statuses ||--o{ contracts : defines
    contract_directions ||--o{ contracts : defines
    users ||--o{ notifications : receives
    contracts ||--o{ notifications : has

    roles {
        uuid id
        varchar name
        varchar code
        text description
        timestamp created_at
        timestamp updated_at
    }

    users {
        uuid id
        varchar full_name
        varchar login
        varchar email
        varchar password_hash
        varchar position
        uuid role_id
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    counterparties {
        uuid id
        varchar name
        varchar inn
        varchar kpp
        varchar ogrn
        text address
        varchar phone
        varchar email
        text bank_details
        text note
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    contract_statuses {
        uuid id
        varchar name
        varchar code
        text description
        boolean is_active
        timestamp created_at
        timestamp updated_at
    }

    contract_directions {
        uuid id
        varchar code
        varchar name
        text description
        boolean is_active
    }

    contracts {
        uuid id
        varchar number
        date contract_date
        uuid counterparty_id
        text subject
        numeric amount
        text validity_period_text
        date end_date
        boolean is_indefinite
        text prolongation_terms
        uuid responsible_user_id
        text note
        uuid status_id
        uuid direction_id
        uuid created_by_id
        timestamp created_at
        timestamp updated_at
    }

    notifications {
        uuid id
        uuid recipient_user_id
        uuid contract_id
        varchar type
        varchar title
        text message
        date event_date
        boolean is_read
        timestamp read_at
        timestamp created_at
    }
```

---

# 19. ER-диаграмма версии 1.1

```mermaid
erDiagram
    contracts ||--o{ attachments : has
    users ||--o{ attachments : uploaded_by

    contracts {
        uuid id
        varchar number
    }

    users {
        uuid id
        varchar full_name
    }

    attachments {
        uuid id
        uuid contract_id
        uuid internal_document_id
        varchar file_name
        varchar original_file_name
        text file_path
        varchar mime_type
        bigint size_bytes
        uuid uploaded_by_id
        timestamp uploaded_at
        boolean is_active
    }
```

---

# 20. ER-диаграмма версии 2

```mermaid
erDiagram
    users ||--o{ internal_documents : initiates
    internal_document_types ||--o{ internal_documents : defines
    internal_document_statuses ||--o{ internal_documents : defines
    internal_documents ||--o{ document_approvals : has
    users ||--o{ document_approvals : assigned_to
    internal_documents ||--o{ attachments : has

    users {
        uuid id
        varchar full_name
    }

    internal_document_types {
        uuid id
        varchar name
        varchar code
        text description
        boolean is_active
    }

    internal_document_statuses {
        uuid id
        varchar name
        varchar code
        text description
        boolean is_active
    }

    internal_documents {
        uuid id
        varchar title
        uuid type_id
        uuid status_id
        text description
        date document_date
        date confirmation_deadline
        uuid initiator_id
        text comment
        timestamp created_at
        timestamp updated_at
    }

    document_approvals {
        uuid id
        uuid internal_document_id
        uuid employee_id
        varchar status
        timestamp confirmed_at
        text comment
        timestamp created_at
        timestamp updated_at
    }

    attachments {
        uuid id
        uuid internal_document_id
        varchar file_name
        text file_path
    }
```

---

# 21. Индексы MVP

Предварительный список индексов для MVP:

|Таблица|Поле|Назначение|
|---|---|---|
|users|login|Быстрый вход и уникальность логина|
|users|email|Быстрый поиск и уникальность email|
|counterparties|name|Поиск контрагента по названию|
|counterparties|inn|Поиск контрагента по ИНН|
|contracts|number|Поиск договора по номеру|
|contracts|contract_date|Фильтрация по дате договора|
|contracts|end_date|Контроль сроков окончания|
|contracts|counterparty_id|Фильтрация по контрагенту|
|contracts|status_id|Фильтрация по статусу|
|contracts|direction_id|Фильтрация по признаку договора|
|contracts|responsible_user_id|Фильтрация по исполнителю|
|notifications|recipient_user_id|Поиск уведомлений пользователя|
|notifications|is_read|Отбор непрочитанных уведомлений|

---

# 22. Решения по хранению данных

## 22.1. Договоры

Договоры хранятся в таблице `contracts`.

Договор считается уже подписанным и действующим. Согласование договора в MVP не реализуется.

## 22.2. Контрагенты

Контрагенты хранятся отдельно от договоров в таблице `counterparties`.

Это позволяет:

- не дублировать название организации в каждом договоре;
    
- хранить реквизиты контрагента;
    
- связывать одного контрагента с несколькими договорами.
    

## 22.3. Срок действия

Срок действия хранится двумя способами:

- `validity_period_text` — свободное описание срока действия;
    
- `end_date` — дата окончания для уведомлений.
    

Такой подход сохраняет гибкость Excel-реестра и одновременно позволяет реализовать автоматический контроль сроков.

## 22.4. Пролонгация

Условия пролонгации хранятся в поле `prolongation_terms` в свободной форме.

Это связано с тем, что в текущем Excel-реестре юрист может указывать разные варианты текста:

- ежегодная пролонгация;
    
- пролонгация на год;
    
- неопределенный срок;
    
- иные формулировки.
    

## 22.5. Удаление данных

Для важных данных желательно использовать не физическое удаление, а архивирование или отключение.

Предварительные решения:

- пользователи отключаются через `is_active`;
    
- контрагенты отключаются через `is_active`;
    
- договоры архивируются через статус `archived`;
    
- файлы скрываются через `is_active`.
    

---

# 23. Открытые вопросы

|№|Вопрос|Статус|Ответ / решение|
|---|---|---|---|
|1|Использовать UUID или автоинкрементные integer ID?|Частично решен|Предварительно UUID, так как это удобно для будущего развития и API|
|2|Делать ли номер договора уникальным?|Открыт|Предварительно нет, нужно уточнить возможность совпадений|
|3|Делать ли `email` пользователя обязательным?|Открыт|Нужно уточнить, есть ли у всех пользователей корпоративная почта|
|4|Нужно ли хранить подразделения пользователей?|Открыт|Не нужно для MVP, может понадобиться в версии 2|
|5|Где физически хранить файлы договоров?|Открыт|Варианты: локальная папка сервера, сетевое хранилище, S3-совместимое хранилище|
|6|Создавать ли таблицу `attachments` уже в MVP или только в версии 1.1?|Открыт|Предварительно можно добавить в версии 1.1|
|7|Добавлять ли `internal_document_id` в `attachments` сразу?|Открыт|Предварительно нет, добавить при реализации версии 2|
|8|Нужно ли журналирование изменений договоров уже в MVP?|Открыт|Предварительно нет, но архитектурно нужно учитывать|
|9|Нужно ли хранить историю изменения реквизитов контрагента?|Открыт|Предварительно нет для MVP|
|10|Какой максимальный размер файла разрешить?|Открыт|Нужно определить на этапе архитектуры|
|11|Нужно ли делать полнотекстовый поиск по предмету договора и примечанию?|Открыт|Предварительно можно начать с обычного поиска, затем добавить полнотекстовый поиск PostgreSQL|