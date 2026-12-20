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
| Open | In progress | |
| Open | In review | |
| Closed | Done | |
| Closed | Not planned | |
| Closed | Duplicate | |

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
предлагает изменения в комментариях к этой же задаче.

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
