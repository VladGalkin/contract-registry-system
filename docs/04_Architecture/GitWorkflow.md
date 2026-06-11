Связанные документы:

- [[Vision]]
    
- [[Architecture]]
    
- [[ADR]]
    
- [[ProductBacklog]]
    
- [[Roadmap]]
    

---

## 1. Назначение документа

Данный документ описывает правила работы с Git, GitHub Issues, GitHub Projects, ветками, коммитами и Pull Requests в проекте.

Документ нужен для того, чтобы разработка велась не хаотично, а по понятному процессу, похожему на реальную командную разработку.

---

## 2. Основной Git-сервис

Для проекта используется GitHub.

GitHub используется для:

- хранения кода;
    
- хранения документации;
    
- ведения Issues;
    
- планирования задач через GitHub Projects;
    
- работы с Pull Requests;
    
- демонстрации проекта в портфолио.
    

Gitea может использоваться дополнительно для практики с self-hosted Git, но основной репозиторий проекта должен храниться на GitHub.

---

## 3. Структура репозитория

Предварительная структура проекта:

```text
contract-registry-system/
├── docs/
├── frontend/
├── backend/
├── .github/
│   └── ISSUE_TEMPLATE/
├── docker-compose.yml
├── README.md
└── .gitignore
```

---

## 4. Основная ветка

Основная ветка проекта:

```text
main
```

Ветка `main` должна содержать стабильную версию проекта.

Не рекомендуется напрямую писать код в `main`.

Для каждой задачи создается отдельная ветка.

---

## 5. Типы веток

### Feature branch

Для новых функций:

```text
feature/issue-number-short-description
```

Пример:

```text
feature/24-create-contract
```

---

### Bugfix branch

Для исправления ошибок:

```text
bugfix/issue-number-short-description
```

Пример:

```text
bugfix/31-fix-login-error
```

---

### Docs branch

Для документации:

```text
docs/issue-number-short-description
```

Пример:

```text
docs/12-update-vision
```

---

### Chore branch

Для технических задач:

```text
chore/issue-number-short-description
```

Пример:

```text
chore/5-setup-docker-compose
```

---

## 6. Процесс работы над задачей

Общий процесс:

1. Создать Issue в GitHub.
    
2. Назначить labels.
    
3. Добавить Issue в GitHub Project.
    
4. Создать ветку от `main`.
    
5. Выполнить задачу.
    
6. Сделать коммиты.
    
7. Создать Pull Request.
    
8. Проверить изменения.
    
9. Слить Pull Request в `main`.
    
10. Закрыть Issue.
    

---

## 7. Пример работы над задачей

Если задача имеет номер `24` и называется “Создать карточку договора”, ветка создается так:

```bash
git checkout main
git pull
git checkout -b feature/24-create-contract
```

После выполнения изменений:

```bash
git add .
git commit -m "feat(contracts): add create contract form"
git push -u origin feature/24-create-contract
```

После push создается Pull Request в GitHub.

В описании Pull Request указывается:

```text
Closes #24
```

После слияния Pull Request Issue будет закрыт автоматически.

---

## 8. Правила коммитов

В проекте используется стиль сообщений, похожий на Conventional Commits.

Формат:

```text
type(scope): short description
```

Примеры:

```text
feat(auth): add login endpoint
feat(contracts): add contract creation form
fix(auth): fix invalid password message
docs(readme): update project description
chore(docker): add postgres service
refactor(contracts): simplify contract service
```

---

## 9. Типы коммитов

|Тип|Когда использовать|
|---|---|
|feat|новая функция|
|fix|исправление ошибки|
|docs|документация|
|chore|техническая задача, настройка, зависимости|
|refactor|изменение кода без добавления новой функции|
|test|тесты|
|style|форматирование без изменения логики|

---

## 10. Scope коммита

Scope показывает часть проекта.

Примеры scope:

```text
auth
users
roles
contracts
counterparties
notifications
files
database
docker
docs
frontend
backend
```

---

## 11. GitHub Issues

Каждая значимая задача должна быть оформлена как Issue.

Issue должен содержать:

- понятное название;
    
- описание задачи;
    
- список действий;
    
- критерии приемки;
    
- связанные документы;
    
- labels;
    
- milestone или версию, если используется.
    

---

## 12. Labels

Для задач используются labels.

Основные группы labels:

```text
type: feature
type: bug
type: docs
type: refactor
type: chore

area: frontend
area: backend
area: database
area: auth
area: contracts
area: counterparties
area: notifications
area: files
area: docs

priority: high
priority: medium
priority: low

version: mvp
version: v1.1
version: v2
version: future
```

Обычно Issue должен иметь 3–4 labels:

```text
type + area + priority + version
```

Пример:

```text
type: feature
area: contracts
priority: high
version: mvp
```

---

## 13. GitHub Project

Для планирования используется GitHub Project.

Рекомендуемые колонки:

```text
Backlog
Ready
In Progress
Review
Done
```

### Backlog

Задача записана, но пока не готова к работе.

### Ready

Задача понятна и готова к разработке.

### In Progress

Задача находится в работе.

### Review

Код написан, создан Pull Request, идет проверка.

### Done

Задача выполнена и слита в `main`.

---

## 14. Pull Request

Pull Request создается для слияния рабочей ветки в `main`.

Pull Request должен содержать:

- что сделано;
    
- какие Issue закрываются;
    
- как проверить результат;
    
- скриншоты, если изменялся интерфейс.
    

Пример:

```text
## Что сделано

- Добавлена форма создания договора
- Добавлена frontend-валидация
- Добавлен вызов API создания договора

## Как проверить

1. Войти под юристом
2. Открыть раздел “Договоры”
3. Нажать “Создать договор”
4. Заполнить форму
5. Проверить, что договор появился в списке

Closes #24
```

---

## 15. Когда задача считается выполненной

Задача считается выполненной, если:

- реализованы все пункты из описания Issue;
    
- выполнены критерии приемки;
    
- код не ломает существующую функциональность;
    
- Pull Request слит в `main`;
    
- Issue закрыт;
    
- при необходимости обновлена документация.
    

---

## 16. Правила для учебного проекта

Так как проект разрабатывается одним человеком, допускается упрощенный процесс.

Но рекомендуется все равно использовать:

- отдельные ветки;
    
- Issues;
    
- Pull Requests;
    
- понятные коммиты;
    
- Project board.
    

Это позволит тренироваться в процессе, похожем на реальную командную разработку.