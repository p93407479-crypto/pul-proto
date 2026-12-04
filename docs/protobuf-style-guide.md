# Protobuf Style Guide

## Цель

Этот документ фиксирует правила написания Protobuf/gRPC-контрактов в репозитории `pul-proto`. Его должно быть достаточно для написания новой схемы с нуля без обращения к другим примерам.

## Базовый стандарт

- Используем `proto3`.
- Пишем именно внутренние gRPC-контракты: в `.proto` файлах описываем `service`, `rpc`, request/response messages и stateless-валидацию.
- Контракт описывает публичное поведение сервиса для других сервисов (включая API Gateway), а не таблицы БД или внутренние ORM-модели.
- Стиль, комментарии и совместимость проверяются через `buf`.
- Входная stateless-валидация описывается через `protovalidate` (`buf/validate/validate.proto`).

## Структура файлов

```text
proto/
  pul/
    <domain>/
      v1/
        <service>.proto
    common/
      v1/
        <shared-schema>.proto
```

### Принципы организации

- Новый микросервис или bounded context — новая папка внутри `proto/pul/` (например, `food`, `media`).
- В `proto/pul/common/` попадает только то, что действительно общее для нескольких доменов (пагинация, направление сортировки).
- Версия является частью пути и `package`: `v1`, `v2`, `v1alpha1`, `v1beta1`.
- Предпочтительны небольшие сфокусированные файлы, а не один монолитный `api.proto`.
- Один файл — один `service`. Вспомогательные типы (`enum`, `message`), которые использует только этот сервис, живут в том же файле.
- Если несколько сервисов внутри одного домена делят общие типы, они выносятся в отдельный файл внутри того же пакета (например, `common.proto`) либо импортируются напрямую, если тип принадлежит конкретной сущности.

## Правила именования

| Что | Стиль | Пример |
|-----|-------|--------|
| Файлы | `lower_snake_case.proto` | `ingredients.proto` |
| Package | `lower.dot.case` + версия | `pul.food.v1` |
| Service | `PascalCase` + `Service` | `IngredientService` |
| RPC | `PascalCase`, глагол + сущность | `GetIngredient` |
| Message | `PascalCase` | `CreateIngredientRequest` |
| Поля | `lower_snake_case` | `category_id` |
| Enum | `PascalCase` | `BaseUnit` |
| Enum value | `SCREAMING_SNAKE_CASE` с префиксом имени enum | `BASE_UNIT_G` |

Рекомендуемые CRUD RPC:

```proto
rpc ListIngredients(ListIngredientsRequest) returns (ListIngredientsResponse);
rpc GetIngredient(GetIngredientRequest) returns (GetIngredientResponse);
rpc CreateIngredient(CreateIngredientRequest) returns (CreateIngredientResponse);
rpc UpdateIngredient(UpdateIngredientRequest) returns (UpdateIngredientResponse);
rpc DeleteIngredient(DeleteIngredientRequest) returns (DeleteIngredientResponse);
```

## Порядок элементов в файле

В файле с сервисом элементы идут в таком порядке:

1. `service` с RPC-методами.
2. Request/response messages в порядке RPC-методов из `service`.
3. Основные публичные модели, которые сервис возвращает (`Ingredient`, `IngredientListItem`, `Category`).
4. Типы, из которых состоят эти модели (`BaseUnit`, `Nutrition`, `ServingSize`).
5. Вспомогательные типы запросов (`IngredientSort`, `ServingSizesUpdate`).

Файлы без `service` (например, `pul/common/v1`) начинаются с основных публичных messages/enums.

## Request, Response и разделение моделей

- Для каждого RPC используются **отдельные** request и response messages, даже если сообщение сейчас пустое (`message DeleteIngredientResponse {}`).
- `google.protobuf.Empty` как request или response **запрещён** (`buf.yaml`), чтобы всегда оставалась возможность совместимо добавить поля.
- Не используем один и тот же message одновременно как request и response.
- **Разделяй list-модели и полные модели**, если их состав отличается (например, `IngredientListItem` без `serving_sizes` для каталога и `Ingredient` для карточки; `Category` без счётчика внутри ингредиента и `CategoryListItem` с `ingredient_count` для списка категорий).
- Методы `Create*` и `Update*` возвращают полную созданную/обновлённую сущность, чтобы потребителю не требовался дополнительный вызов `Get*`.

## Списки и пагинация

Для пагинируемых списков используются общие типы из `pul/common/v1/pagination.proto` (`TokenPageRequest` и `TokenPageResponse`):

```proto
message ListIngredientsRequest {
  pul.common.v1.TokenPageRequest page = 1;
  IngredientSort sort = 2;
  pul.common.v1.SortOrder order = 3;
}

message ListIngredientsResponse {
  repeated IngredientListItem ingredients = 1;
  pul.common.v1.TokenPageResponse page = 2;
}
```

## Частичные обновления (`Update*`)

Для частичных обновлений используем явное отслеживание присутствия полей:

- Для скалярных полей и `enum` — `optional` (отсутствие значения = поле не изменяется).
- Для вложенных `message` (`Nutrition`) — обычное поле message (в `proto3` message-поле само по себе имеет presence: `nil` = не изменять).
- Для `repeated`-полей, где нужно отличать «не менять» от «очистить список» — обёртка (`message ServingSizesUpdate { repeated ServingSize items = 1; }`).
- Для полей с тремя состояниями (не менять / установить новое значение / удалить) — `oneof`:

```proto
oneof photo_action {
  string photo_upload_id = 7 [(buf.validate.field).string.uuid = true];
  bool remove_photo = 8 [(buf.validate.field).bool.const = true];
}
```

## Идемпотентность

Для операций создания (`Create*`), которые должны безопасно переносить сетевые ретраи, добавляем явное поле:

```proto
// Ключ идемпотентности запроса (UUID).
optional string idempotency_key = N [(buf.validate.field).string.uuid = true];
```

Сервис хранит результат операции по ключу в одной транзакции БД с создаваемой сущностью.

## Стандартные типы Google

- Используем `google.protobuf.Timestamp` для дат и времени (вместо `string`).
- Используем `google.protobuf.Duration` для интервалов/TTL.
- **Не используем** `google.protobuf.Empty` в RPC-сигнатурах.
- **Не используем** wrapper-типы (`StringValue`, `Int32Value`, `BoolValue`) — в `proto3` их заменяет `optional`.

## Валидация (`protovalidate`)

Входная stateless-валидация описывается в `.proto` через `buf.validate`:

```proto
string name = 1 [(buf.validate.field).string = {
  min_len: 1
  max_len: 200
  pattern: "\\S"
}];
```

### Граница ответственности

- **В `.proto` кладём** только stateless-проверки: форматы (`uuid`), диапазоны (`gte`, `gt`, `lte`, `finite`), длины строк, паттерны, `defined_only` / `not_in: [0]` для обязательных enum, уникальность элементов внутри одного `repeated`-поля, проверку «задано хотя бы одно поле» в `Update*Request`.
- **В сервисном слое оставляем** всё, что зависит от состояния (БД, S3, бизнес-правила): уникальность имени в каталоге, существование категории, запрет изменения системных категорий, лимит 100 категорий, наличие файла в S3.
- **На Response-сообщениях** валидацию не вешаем.
- Тексты `message` в кастомных CEL-правилах пишем на английском (в едином стиле со встроенными сообщениями `protovalidate`), а для локализации на клиенте/Gateway используем стабильный `id` правила.

## Ошибки

В `.proto`-схеме не описываются поля ошибок внутри успешных response messages (`success`, `error`, `message`).

Ошибки передаются стандартными gRPC-статусами (`InvalidArgument`, `NotFound`, `AlreadyExists`, `PermissionDenied`, `FailedPrecondition`) с деталями через Rich Error Model:
- `google.rpc.BadRequest` (`FieldViolation`) — для ошибок валидации полей.
- `google.rpc.ErrorInfo` (`reason`, `domain`) — для машиночитаемых бизнес-кодов ошибок (например, `INGREDIENT_NAME_ALREADY_EXISTS`, `CATEGORY_NOT_EMPTY`).

## Эволюция сообщений и enum

Никогда не переиспользуй field number. Если поле удалено, зарезервируй номер и имя:

```proto
message Ingredient {
  reserved 8;
  reserved "old_field";
}
```

Первое значение каждого `enum` должно быть `0` с суффиксом `_UNSPECIFIED`.

### Совместимость

Breaking changes:
- удаление RPC, message или enum
- удаление поля без `reserved`
- изменение типа или номера поля
- переименование `package`
- ужесточение правил `protovalidate` (например, уменьшение `max_len` или перевод поля в обязательное)

Обычно не breaking:
- новый RPC, message или optional-поле
- ослабление правил `protovalidate`
- новое значение `enum` (при наличии безопасного fallback у потребителей)
- расширение комментариев

## Документация внутри схемы

Комментарии обязательны для всех элементов схемы (`service`, `rpc`, `message`, полей, `oneof`, `enum` и enum values) — это контролируется правилом `COMMENTS` в `buf.yaml`.

### Что писать

Коротко (1 строка): семантику элемента, формат значения и единицы измерения.

```proto
// Идентификатор категории (UUID).
string category_id = 2;
// Калории (ккал).
double calories = 1;
```

### Что не писать

Не дублируй в комментариях:
- правила валидации, уже описанные в `protovalidate`
- внутреннюю бизнес-логику сервера
- инструкции для UI

### Форматирование

- Между методами `rpc` внутри `service` — одна пустая строка.
- Внутри `message` и `enum` пустые строки между полями не ставятся.
- Каждый комментарий заканчивается точкой.
