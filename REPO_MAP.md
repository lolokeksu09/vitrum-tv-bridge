# vitrum-tv-bridge — карта репозитория

Локальный мост Termux/ADB и агент для BOXY Android TV. Карта охватывает основные точки входа ветки `main`.

## Где искать по задаче

| Задача | С чего начать |
|---|---|
| Протоколы локального моста | [tv_bridge.py](tv_bridge.py) → [tv_bridge_v2.py](tv_bridge_v2.py) → [test_tv_bridge_v2.py](test_tv_bridge_v2.py) |
| Интерфейс BOXY Agent | [MainActivity.java](boxy-agent/app/src/main/java/dev/lolokeksu/boxyagent/MainActivity.java) → [TvLayoutSpec.java](boxy-agent/app/src/main/java/dev/lolokeksu/boxyagent/TvLayoutSpec.java) → [TvLayoutSpecTest.java](boxy-agent/app/src/test/java/dev/lolokeksu/boxyagent/TvLayoutSpecTest.java) |
| Настройки CleanYourTV | [presets/](presets) → [cleanyourtv_remote_preset.py](scripts/cleanyourtv_remote_preset.py) → [test_cleanyourtv_remote_preset.py](tests/test_cleanyourtv_remote_preset.py) |

## Дерево ключевых файлов

- [.github/workflows/](.github/workflows)
- [boxy-agent/app/src/](boxy-agent/app/src)
  - [main/java/dev/lolokeksu/boxyagent/](boxy-agent/app/src/main/java/dev/lolokeksu/boxyagent)
    - [MainActivity.java](boxy-agent/app/src/main/java/dev/lolokeksu/boxyagent/MainActivity.java)
    - [TvLayoutSpec.java](boxy-agent/app/src/main/java/dev/lolokeksu/boxyagent/TvLayoutSpec.java)
  - [test/java/dev/lolokeksu/boxyagent/TvLayoutSpecTest.java](boxy-agent/app/src/test/java/dev/lolokeksu/boxyagent/TvLayoutSpecTest.java)
- [presets/](presets)
- [README.md](README.md)
- [scripts/cleanyourtv_remote_preset.py](scripts/cleanyourtv_remote_preset.py)
- [test_tv_bridge_v2.py](test_tv_bridge_v2.py)
- [tests/test_cleanyourtv_remote_preset.py](tests/test_cleanyourtv_remote_preset.py)
- [tv_bridge_v2.py](tv_bridge_v2.py)
- [tv_bridge.py](tv_bridge.py)

## Как продолжить работу

Чтобы посмотреть остальные отслеживаемые файлы выбранной части проекта, выполните из корня:

```sh
git ls-files -- presets
```

Структура сверена с коммитом `5850d10b95c7`. При продолжении в другой ревизии проверьте, какие пути добавились, исчезли или переехали:

```sh
git diff --name-status --diff-filter=ADR -M 5850d10b95c7 HEAD
```

При переносе указанного файла или появлении нового основного модуля обновите его маршрут в этой карте вместе с изменением.
