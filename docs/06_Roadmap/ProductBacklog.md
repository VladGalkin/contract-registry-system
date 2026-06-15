Связанные документы:

- [[Vision]]
    
- [[Glossary]]
    
- [[BusinessProcesses]]
    
- [[FunctionalRequirements]]
    
- [[NonFunctionalRequirements]]
    
- [[UserStories]]
    
- [[DomainModel]]
    
- [[DatabaseDesign]]
    
- [[Architecture]]
    
- [[ADR]]
    
- [[Roadmap]]
    

---

## 1. Назначение документа

Product Backlog — это список задач, функций, улучшений и идей, которые планируется реализовать в проекте.

Backlog помогает не держать все задачи в голове, а фиксировать их в одном месте.

Документ используется для планирования разработки, формирования спринтов и контроля прогресса проекта.

---

## 2. Статусы задач

|Статус|Описание|
|---|---|
|Backlog|Задача записана, но еще не взята в работу|
|Planned|Задача запланирована в ближайший спринт|
|In Progress|Задача находится в работе|
|Done|Задача выполнена|
|Deferred|Задача отложена|
|Canceled|Задача отменена|

---

## 3. Приоритеты задач

|Приоритет|Описание|
|---|---|
|High|Важно для MVP или критично для работы системы|
|Medium|Нужно, но можно реализовать после базовых функций|
|Low|Желательно, но не критично|
|Future|Идея для будущих версий|

---

# 4. Backlog MVP / Версия 1 — Реестр договоров

| ID     | Задача                                                | Приоритет | Статус  | Связанные требования                                                       |
| ------ | ----------------------------------------------------- | --------- | ------- | -------------------------------------------------------------------------- |
| BL-001 | Создать Git-репозиторий проекта                       | High      | Done    | [[Architecture]]                                                           |
| BL-002 | Создать структуру документации проекта                | High      | Done    | [[Vision]], [[Glossary]]                                                   |
| BL-003 | Создать Angular-проект                                | High      | Done    | [[Architecture]]                                                           |
| BL-004 | Создать NestJS-проект                                 | High      | Done    | [[Architecture]]                                                           |
| BL-005 | Настроить PostgreSQL через Docker Compose             | High      | Planned | [[Architecture]], [[DatabaseDesign]]                                       |
| BL-006 | Подключить Prisma ORM                                 | High      | Planned | [[ADR#ADR-004. Использование Prisma ORM]]                                  |
| BL-007 | Описать первичную схему БД в Prisma                   | High      | Backlog | [[DatabaseDesign]]                                                         |
| BL-008 | Создать миграции БД                                   | High      | Backlog | [[DatabaseDesign]]                                                         |
| BL-009 | Реализовать сиды справочников ролей                   | High      | Backlog | [[DatabaseDesign#4. Таблица roles]]                                        |
| BL-010 | Реализовать сиды статусов договоров                   | High      | Backlog | [[DatabaseDesign#7. Таблица contract_statuses]]                            |
| BL-011 | Реализовать сиды признаков договоров                  | High      | Backlog | [[DatabaseDesign#8. Таблица contract_directions]]                          |
| BL-012 | Реализовать модуль авторизации                        | High      | Backlog | [[FunctionalRequirements#FR-001. Авторизация пользователей]]               |
| BL-013 | Реализовать страницу входа                            | High      | Backlog | [[UserStories#US-001. Вход в систему]]                                     |
| BL-014 | Реализовать выход из системы                          | High      | Backlog | [[FunctionalRequirements#FR-002. Выход из системы]]                        |
| BL-015 | Реализовать роли и guards на backend                  | High      | Backlog | [[FunctionalRequirements#FR-003. Разграничение прав доступа]]              |
| BL-016 | Реализовать защиту маршрутов на frontend              | High      | Backlog | [[FunctionalRequirements#FR-003. Разграничение прав доступа]]              |
| BL-017 | Реализовать управление пользователями                 | Medium    | Backlog | [[FunctionalRequirements#FR-004. Управление пользователями]]               |
| BL-018 | Реализовать список контрагентов                       | High      | Backlog | [[FunctionalRequirements#FR-015. Управление контрагентами]]                |
| BL-019 | Реализовать создание контрагента                      | High      | Backlog | [[UserStories#US-010. Создание контрагента]]                               |
| BL-020 | Реализовать редактирование контрагента                | High      | Backlog | [[UserStories#US-011. Редактирование контрагента]]                         |
| BL-021 | Реализовать поиск контрагентов                        | Medium    | Backlog | [[FunctionalRequirements#FR-015. Управление контрагентами]]                |
| BL-022 | Реализовать список договоров                          | High      | Backlog | [[FunctionalRequirements#FR-005. Просмотр списка договоров]]               |
| BL-023 | Реализовать карточку договора                         | High      | Backlog | [[FunctionalRequirements#FR-009. Просмотр карточки договора]]              |
| BL-024 | Реализовать создание договора                         | High      | Backlog | [[FunctionalRequirements#FR-006. Создание карточки договора]]              |
| BL-025 | Реализовать редактирование договора                   | High      | Backlog | [[FunctionalRequirements#FR-008. Редактирование карточки договора]]        |
| BL-026 | Реализовать валидацию формы договора                  | High      | Backlog | [[FunctionalRequirements#FR-007. Обязательные поля карточки договора]]     |
| BL-027 | Реализовать выбор контрагента в карточке договора     | High      | Backlog | [[FunctionalRequirements#FR-017. Выбор контрагента при создании договора]] |
| BL-028 | Реализовать поиск договоров                           | High      | Backlog | [[FunctionalRequirements#FR-011. Поиск договоров]]                         |
| BL-029 | Реализовать фильтрацию договоров                      | High      | Backlog | [[FunctionalRequirements#FR-012. Фильтрация договоров]]                    |
| BL-030 | Реализовать сортировку договоров                      | Medium    | Backlog | [[FunctionalRequirements#FR-013. Сортировка договоров]]                    |
| BL-031 | Реализовать пагинацию договоров                       | High      | Backlog | [[FunctionalRequirements#FR-014. Пагинация списка договоров]]              |
| BL-032 | Реализовать архивирование договоров                   | Medium    | Backlog | [[FunctionalRequirements#FR-010. Архивирование договора]]                  |
| BL-033 | Реализовать уведомления о сроках договоров            | High      | Backlog | [[FunctionalRequirements#FR-021. Уведомления о сроках окончания договора]] |
| BL-034 | Реализовать список уведомлений                        | High      | Backlog | [[FunctionalRequirements#FR-023. Просмотр уведомлений]]                    |
| BL-035 | Реализовать отметку уведомления как просмотренного    | Medium    | Backlog | [[FunctionalRequirements#FR-024. Отметка уведомления как просмотренного]]  |
| BL-036 | Реализовать ежедневную проверку сроков договоров      | High      | Backlog | [[Architecture#12. Уведомления]]                                           |
| BL-037 | Реализовать обработку ошибок backend                  | Medium    | Backlog | [[NonFunctionalRequirements#NFR-020. Обработка ошибок]]                    |
| BL-038 | Реализовать понятные сообщения об ошибках на frontend | Medium    | Backlog | [[NonFunctionalRequirements#NFR-008. Понятные ошибки и подсказки]]         |
| BL-039 | Провести первичное тестирование MVP                   | High      | Backlog | [[Roadmap]]                                                                |
| BL-040 | Подготовить README проекта                            | Medium    | Backlog | [[Architecture]]                                                           |

---

# 5. Backlog Версия 1.1 — Файлы договоров

|ID|Задача|Приоритет|Статус|Связанные требования|
|---|---|---|---|---|
|BL-101|Спроектировать хранение файлов|High|Backlog|[[ADR#ADR-007. Хранение файлов вне базы данных]]|
|BL-102|Реализовать таблицу attachments|High|Backlog|[[DatabaseDesign#12. Таблица attachments]]|
|BL-103|Реализовать FilesModule на backend|High|Backlog|[[Architecture#6.7. FilesModule]]|
|BL-104|Реализовать загрузку файла договора|High|Backlog|[[FunctionalRequirements#FR-101. Загрузка файла договора]]|
|BL-105|Реализовать список файлов договора|High|Backlog|[[FunctionalRequirements#FR-103. Просмотр списка файлов договора]]|
|BL-106|Реализовать скачивание файла договора|High|Backlog|[[FunctionalRequirements#FR-104. Скачивание файла договора]]|
|BL-107|Реализовать проверку прав доступа к файлам|High|Backlog|[[NonFunctionalRequirements#NFR-015. Защита файлов]]|
|BL-108|Реализовать ограничение форматов файлов|Medium|Backlog|[[FunctionalRequirements#FR-106. Ограничение форматов файлов]]|
|BL-109|Реализовать ограничение размера файла|Medium|Backlog|[[FunctionalRequirements#FR-107. Ограничение размера файла]]|
|BL-110|Реализовать просмотр PDF в браузере|Medium|Backlog|[[FunctionalRequirements#FR-105. Просмотр файла договора]]|
|BL-111|Реализовать скрытие или архивирование файла|Low|Backlog|[[FunctionalRequirements#FR-108. Удаление или архивирование файла]]|

---

# 6. Backlog Версия 2 — Внутреннее визирование документов

|ID|Задача|Приоритет|Статус|Связанные требования|
|---|---|---|---|---|
|BL-201|Уточнить процесс визирования внутренних документов|High|Backlog|[[BusinessProcesses#6. Целевой процесс версии 2: внутреннее визирование документов]]|
|BL-202|Спроектировать InternalDocumentsModule|High|Backlog|[[Architecture#6.8. InternalDocumentsModule]]|
|BL-203|Создать таблицы внутренних документов|High|Backlog|[[DatabaseDesign#13. Схема базы данных версии 2]]|
|BL-204|Реализовать создание внутреннего документа|High|Backlog|[[FunctionalRequirements#FR-201. Создание внутреннего документа]]|
|BL-205|Реализовать загрузку файла внутреннего документа|High|Backlog|[[FunctionalRequirements#FR-203. Загрузка файла внутреннего документа]]|
|BL-206|Реализовать назначение сотрудников для визирования|High|Backlog|[[FunctionalRequirements#FR-204. Назначение сотрудников для визирования]]|
|BL-207|Реализовать задачи подтверждения|High|Backlog|[[FunctionalRequirements#FR-205. Создание задач подтверждения]]|
|BL-208|Реализовать страницу “Мои задачи”|High|Backlog|[[UserStories#US-204. Просмотр документов, ожидающих подтверждения]]|
|BL-209|Реализовать подтверждение ознакомления|High|Backlog|[[FunctionalRequirements#FR-207. Подтверждение ознакомления]]|
|BL-210|Реализовать просмотр статусов визирования|High|Backlog|[[FunctionalRequirements#FR-209. Просмотр статусов визирования]]|
|BL-211|Реализовать лист ознакомления|Medium|Backlog|[[FunctionalRequirements#FR-210. Формирование листа ознакомления]]|
|BL-212|Реализовать отклонение документа|Medium|Backlog|[[FunctionalRequirements#FR-208. Отклонение документа]]|
|BL-213|Реализовать уведомления по внутренним документам|Medium|Backlog|[[FunctionalRequirements]]|

---

# 7. Backlog будущих версий

|ID|Задача|Приоритет|Статус|Комментарий|
|---|---|---|---|---|
|BL-301|Реализовать журнал действий пользователей|Future|Backlog|После MVP|
|BL-302|Реализовать историю изменений договора|Future|Backlog|После MVP|
|BL-303|Реализовать отчеты по договорам|Future|Backlog|После MVP|
|BL-304|Реализовать календарь сроков|Future|Backlog|После MVP|
|BL-305|Реализовать email-уведомления|Future|Backlog|После MVP|
|BL-306|Реализовать шаблоны документов|Future|Backlog|Будущая версия|
|BL-307|Реализовать генерацию документов|Future|Backlog|Будущая версия|
|BL-308|Реализовать маршруты согласования|Future|Backlog|Будущая версия|
|BL-309|Реализовать полнотекстовый поиск PostgreSQL|Future|Backlog|Можно добавить при росте данных|
|BL-310|Реализовать импорт данных из Excel|Future|Backlog|Может понадобиться для переноса старого реестра|

---

# 8. Открытые вопросы

|№|Вопрос|Статус|Ответ / решение|
|---|---|---|---|
|1|Нужен ли импорт существующего Excel-реестра в MVP?|Открыт|Может сильно ускорить переход с Excel|
|2|Нужна ли история изменений договора уже в MVP?|Открыт|Предварительно нет|
|3|Нужно ли управление пользователями делать полноценным в MVP или создать пользователей вручную через seed?|Открыт|Для первой версии можно создать пользователей через seed|
|4|Нужно ли включать файлы договоров в MVP или оставить версией 1.1?|Открыт|Предварительно версия 1.1|
|5|Сколько недель должен длиться один спринт?|Открыт|Предварительно 1 неделя для учебного проекта|