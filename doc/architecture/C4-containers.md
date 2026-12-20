# LazyBuddy · C4, уровень 2

Внутри LazyBuddy пока один контейнер — приложение, которое выполняет один ход
и завершает работу. Планировщик запускает его по расписанию. Владелец управляет
работой через GitHub.

[Компоненты контейнера LazyBuddy](C4-components.md)

<!-- archtale:diagram -->
![](diagrams/C4-containers.drawio.svg)

## Участники

```model
owner "Владелец проекта" [person]
scheduler "Планировщик" [external]
buddy "LazyBuddy" [container]
github "GitHub" [external]
codex "Codex" [external]
```

## Выбор действия

Приложение читает состояние задач, обсуждения и сведения о связанных PR.
Оно проверяет лимит предложений и определяет, требуется ли вызов модели.
Переход задачи с меткой `lazybuddy` в `Todo` разрешает реализацию.

```model
scheduler -> buddy: Запускает раз в час
owner -> github: Обсуждает идеи, одобряет задачи и проверяет PR
buddy -> github: Читает и публикует задачи, комментарии и PR
```

## Работа с моделями

LazyBuddy передаёт Luna контекст репозитория для поиска идей и обсуждения.
В `Backlog` Luna уточняет план по замечаниям владельца. LazyBuddy обновляет
описание той же issue и подтверждает обновление в комментариях.
В начале реализации LazyBuddy сохраняет одобренный план и критерии приёмки
в Markdown-файле в новой ветке и передаёт их Sol вместе с исходным кодом.
Если владелец запросил изменения в открытом PR, LazyBuddy передаёт Sol
замечания и обновляет тот же PR. Модели доступны через Codex.
Только LazyBuddy вызывает `git` и `gh`.

```model
buddy -> codex: Вызывает Luna для идей и диалога, Sol для кода
```

## Обновление схемы

Модель хранится в блоках `model` этого файла. Из корня репозитория запусти
[Archtale](https://github.com/AlexFrick-dev/Archtale) с установленным draw.io Desktop.

```sh
archtale check doc --strict
archtale generate doc --strict
```
