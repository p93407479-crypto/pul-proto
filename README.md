# pul-proto

Этот репозиторий хранит исходники внутренних gRPC-контрактов backend-сервисов Pul. Контракты описываются на `Protocol Buffers` (`proto3`): в `.proto` файлах объявляются gRPC-сервисы, RPC-методы, сообщения запросов/ответов и декларативные правила валидации (`protovalidate`).

Здесь хранятся только `.proto` схемы, зависимости `buf` и правила их проверки. Сгенерированный код создаётся в сервисах-потребителях.

## Где что находится

- `proto/` — все Protobuf/gRPC-схемы (`pul/common/v1`, `pul/food/v1`, `pul/media/v1`)
- `docs/` — правила написания, процесс работы с контрактом и принятые решения
- `mise.toml` — фиксированная версия `buf` и кроссплатформенные задачи проверки
- `buf.yaml` / `buf.lock` — конфигурация `Buf`, внешние зависимости (`protovalidate`), правила lint и breaking-change checks

## Проверки схемы

- синхронизация зависимостей через `buf dep update`
- форматирование `.proto` файлов через `buf format`
- статический анализ стиля и комментариев через `buf lint`
- проверка на breaking changes относительно `main` через `buf breaking`
- ручное ревью семантики и правил валидации

## Локальная работа

Для фиксации версии `buf` и запуска задач на Windows, macOS и Linux используется [`mise`](https://mise.jdx.dev) (заменяет `Makefile` и ручную установку инструментов).

### Установка `mise`

- Windows (PowerShell):
  ```powershell
  winget install jdx.mise
  ```
- macOS:
  ```bash
  brew install mise
  ```

### Команды

После установки `mise` в корне репозитория выполните:

```bash
# Разрешить конфиг репозитория (один раз) и установить нужную версию buf
mise trust
mise install

# Отформатировать .proto файлы, прогнать buf lint и buf build
mise run check

# Проверить breaking changes относительно локальной ветки main
mise run breaking

# Обновить зависимости Buf (buf.lock) после изменения buf.yaml
mise run deps

# Посмотреть список всех доступных задач
mise tasks
```

Если `mise` не используется, те же команды можно запускать напрямую через установленный `Buf CLI`:

```bash
buf format -w
buf lint
buf build
buf breaking --against '.git#branch=main'
```

## Документация

- [Работа с gRPC-контрактом](docs/contract.md)
- [Protobuf Style Guide](docs/protobuf-style-guide.md)
- [Публикация контракта](docs/publishing.md)
