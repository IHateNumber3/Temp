# Боря → Horizon

Некоммерческий community-порт McFriend 1.0.0 для Horizon. Исходный мод создан DoNila; авторство сохраняется. Порт не монетизируется.

## Подход

- Ручной перенос логики из исходного JAR; Horizon Translator не используется.
- Оригинальные ресурсы сохраняются без перерисовки и переименования.
- Поведение переносится по подсистемам, а не заменяется универсальным NPC.
- Недоделанные места беты остаются отмеченными как недоделанные.
- GitHub Actions не запускаются автоматически.

## Первая часть

Добавлен content entity type `mcfriend:borya`, основанный на поддерживаемом Horizon living template `minecraft:wandering_trader`, с габаритами 0.6 × 1.8 — как у исходной регистрации Бори.

Это пока только регистрационная основа. Модель, собственный AI, сохранение памяти, появление в новом мире, навигация, дом, диалоги, навыки и интерфейс ещё не перенесены. До появления собственного renderer сущность использует модель шаблона.

## Сборка

Проект использует актуальный формат Horizon content mod (`.hmod`), а не старый формат `.hnmod`.

После добавления файлов ресурсов:
```sh
cargo horizon-mod check
cargo horizon-mod build
```

## Источники

- Оригинальный мод: McFriend 1.0.0, Minecraft 1.21.1 / Fabric, автор DoNila.
- Horizon: https://github.com/horizon-rust/horizon
- Horizon modding guide: https://github.com/horizon-rust/horizon/tree/main/docs/modding/src

См. [PORTING_STATUS.md](PORTING_STATUS.md) и [NOTICE.md](NOTICE.md).
