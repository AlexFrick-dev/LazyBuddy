# Жизненный цикл issue

В LazyBuddy каждая GitHub issue описывает одно предложение по улучшению
проекта. В ней владелец и LazyBuddy обсуждают задачу и отслеживают ход
работы от появления идеи до закрытия задачи.

<!-- archtale:diagram issue-lifecycle -->

## Стандартные статусы GitHub Issues

| Issue state | Status | Значение для LazyBuddy |
| --- | --- | --- |
| Open | Backlog | Новая задача, предложенная LazyBuddy |
| Open | Todo | |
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
