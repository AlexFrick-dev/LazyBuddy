# Жизненный цикл issue

В LazyBuddy каждая GitHub issue описывает одно предложение по улучшению
проекта. В ней владелец и LazyBuddy обсуждают задачу и отслеживают ход
работы от появления идеи до закрытия задачи.

<!-- archtale:diagram issue-lifecycle -->
![](../diagrams/issue-lifecycle.drawio.svg)

## Стандартные статусы GitHub Issues

| Issue state | Status | Значение для LazyBuddy |
| --- | --- | --- |
| Open | Backlog | Новая задача, предложенная LazyBuddy |
| Open | Todo | План одобрен, можно начинать реализацию |
| Open | In progress | LazyBuddy взял задачу в работу |
| Open | In review | PR готов к проверке владельцем |
| Closed | Done | GitHub закрыл задачу после слияния PR |
| Closed | Not planned | LazyBuddy закрыл задачу после закрытия PR без слияния |
| Closed | Duplicate | Задача закрыта как дубликат |

У открытой issue статус может быть не задан.
GitHub пока предоставляет статусы в режиме public preview.

Источник — [About issue statuses](https://docs.github.com/en/issues/tracking-your-work-with-issues/learning-about-issues/about-issue-statuses).

## Отбор задач

При создании предложения LazyBuddy ставит на issue метку `lazybuddy`
и задаёт статус `Backlog`.

```model issue-lifecycle
backlog "Backlog" [status]
```

На каждом ходу LazyBuddy рассматривает только открытые (`Open`) issues
с меткой `lazybuddy`. Задачи без этой метки он пропускает даже в статусе
`Todo`.

## Обсуждение плана в Backlog

Описание issue содержит актуальный план и критерии приёмки. Владелец
предлагает изменения в комментариях к этой же задаче. Комментарий сам
по себе не разрешает реализацию.

Если последний комментарий оставил владелец, LazyBuddy передаёт Luna
текущий план и замечания владельца. Luna уточняет план и критерии приёмки.
LazyBuddy обновляет описание той же issue и только после успешного
обновления пишет «План обновлён».

Если комментариев нет или последним ответил LazyBuddy, приложение ждёт
новых замечаний без вызова Luna. Обсуждение можно повторять, пока задача
остаётся в `Backlog`.

## Одобрение плана

Переход в `Todo` одобряет план и критерии приёмки из описания issue
на момент перехода. В первой версии это правило действует и при
автоматической смене статуса. В `Todo` автор последнего комментария
уже не влияет на решение о начале работы.

```model issue-lifecycle
todo "Todo" [status]
backlog -> todo: План одобрен
```

## Начало реализации

Выбрав задачу в `Todo`, LazyBuddy проверяет, есть ли связанный PR.
Если PR уже есть, приложение не начинает повторную реализацию.
Иначе LazyBuddy без дополнительных комментариев и подтверждений
переводит задачу в `In progress` и готовит рабочую ветку.

```model issue-lifecycle
in-progress "In progress" [status]
todo -> in-progress: В работу
```

Для ветки и файла плана LazyBuddy использует номер issue и одно короткое
название на английском в формате `kebab-case`. Например, для задачи №42
о рефакторинге класса LazyBuddy выполняет три шага.

1. Создаёт ветку `lazybuddy/42-refactor-class`.
2. В этой ветке записывает одобренный план и критерии приёмки из описания
   issue в новый файл `doc/plans/42-refactor-class.md`.
3. Передаёт Sol исходный код и сохранённый план для реализации.

С Git и GitHub работает только LazyBuddy. Sol получает задание без истории
обсуждения и без доступа к `git` и `gh`.

## Проверка PR

После успешных проверок LazyBuddy открывает PR и указывает в описании
`Closes #42` для задачи №42. Когда PR создан, LazyBuddy переводит связанную
issue в `In review`.

Если владелец выбирает **Request changes** в открытом PR, LazyBuddy
возвращает issue в `In progress` и передаёт замечания Sol. После проверки
исправлений LazyBuddy публикует их в той же ветке и снова переводит issue
в `In review`. Цикл можно повторять в рамках одного PR.

```model issue-lifecycle
in-review "In review" [status]
in-progress -> in-review: На проверку
in-review -> in-progress: На доработку
```

## Завершение работы

**Слияние.** Когда владелец сливает PR в ветку по умолчанию, GitHub
автоматически [закрывает связанную issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue)
со статусом `Done`. Одобрение PR без слияния оставляет задачу в `In review`.

**Закрытие без слияния.** Если владелец закрывает PR без слияния, LazyBuddy
закрывает связанную issue со статусом `Not planned`. Даже если остались
замечания, LazyBuddy не запускает Sol повторно.

```model issue-lifecycle
done "Done" [status]
not-planned "Not planned" [status]
in-review -> done: PR слит
in-review -> not-planned: PR закрыт без слияния
```

Закрытие issue на любом этапе завершает обсуждение и работу по задаче.
