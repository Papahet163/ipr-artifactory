# ДЗ 2

## Задание 1

```bash
#!/usr/bin/env bash
# cleanup.sh — оставляет 2 последние версии myapp, остальные удаляет
set -euo pipefail

PASSWORD="${ART_PASSWORD:?Задайте переменную ART_PASSWORD}"
REPO="myapp-local"
ART_URL="http://localhost:8081/artifactory"
KEEP=2

versions=$(curl -fsS -u "admin:$PASSWORD" "$ART_URL/api/storage/$REPO/myapp/" \
  | grep -o '"uri" : "/[^"]*"' \
  | sed 's#"uri" : "/##; s#"##' \
  | sort -V)

total=$(echo "$versions" | wc -l | tr -d ' ')
echo "Найдено версий: $total, оставляем последние $KEEP"

to_delete=$(echo "$versions" | head -n "$((total - KEEP))")

for v in $to_delete; do
  # ВПИШИТЕ HTTP-метод удаления:
  curl -fsS -u "admin:$PASSWORD" -X DELETE -o /dev/null "$ART_URL/$REPO/myapp/$v/"
  echo "Удалено: $v"
done
```

```text
"uri" : "/1.0.3",
    "uri" : "/1.0.4",
  "uri" : "http://localhost:8081/artifactory/api/storage/myapp-local/myapp"
```

## Задание 2

```bash
#!/usr/bin/env bash
# publish.sh — упаковка и публикация артефакта с проверкой результата
# Использование: ./publish.sh <версия>
set -euo pipefail

VERSION="${1:?Использование: ./publish.sh <версия>}"
PASSWORD="${ART_PASSWORD:?Задайте переменную ART_PASSWORD}"
REPO="myapp-local"
ART_URL="http://localhost:8081/artifactory"
ART_NAME="myapp-$VERSION.tar.gz"

if [[ ! -f myapp/VERSION || "$(cat myapp/VERSION)" != "$VERSION" ]]; then
  echo "Версия $VERSION не подготовлена" >&2
  exit 1
fi

# 1. ВПИШИТЕ команду упаковки каталога myapp в архив $ART_NAME
#    (вы делали это в задании 6):
tar -czf "$ART_NAME" -C myapp .

# 2. Загружаем и запоминаем HTTP-код ответа
CODE=$(curl -s -u "admin:$PASSWORD" -o /dev/null -w "%{http_code}" \
  -T "$ART_NAME" \
  "$ART_URL/$REPO/myapp/$VERSION/$ART_NAME")

# 3. ВПИШИТЕ код успешной загрузки:
if [[ "$CODE" == "201" ]]; then
  echo "Опубликовано: $REPO/myapp/$VERSION/$ART_NAME"
else
  echo "Ошибка публикации: HTTP $CODE" >&2
  exit 1
fi
```

```text
Опубликовано: myapp-local/myapp/1.1.0/myapp-1.1.0.tar.gz
Ошибка публикации: HTTP 401
```

## Задание 3

```bash
#!/usr/bin/env bash
# deploy.sh — находит последнюю версию myapp и распаковывает в deploy/
set -euo pipefail

PASSWORD="${ART_PASSWORD:?Задайте переменную ART_PASSWORD}"
REPO="myapp-local"
ART_URL="http://localhost:8081/artifactory"

versions=$(curl -fsS -u "admin:$PASSWORD" "$ART_URL/api/storage/$REPO/myapp/" \
  | grep -o '"uri" : "/[^"]*"' \
  | sed 's#"uri" : "/##; s#"##' \
  | sort -V)

# 1. ВПИШИТЕ: как взять последнюю строку списка:
latest=$(echo "$versions" | tail -n 1)
echo "Последняя версия: $latest"

file="myapp-$latest.tar.gz"
curl -fsS -u "admin:$PASSWORD" -o "/tmp/$file" \
  "$ART_URL/$REPO/myapp/$latest/$file"

rm -rf deploy && mkdir deploy
# 2. ВПИШИТЕ команду распаковки /tmp/$file в каталог deploy:
tar -xzf "/tmp/$file" -C deploy

echo "Развёрнута версия: $(cat deploy/VERSION)"
```

```text
Последняя версия: 1.1.0
Развёрнута версия: 1.1.0
Последняя версия: 1.2.0
Развёрнута версия: 1.2.0
```

## Задание 4

```text
HTTP-код: 201
HTTP-код: 403
```

Пользователю CI достаточно читать и публиковать артефакты. Если выдать право удаления, ошибка в скрипте или компрометация учётной записи может привести к потере уже опубликованных версий.

## Задание 5

```bash
PASSWORD="${ART_PASSWORD:?Задайте переменную ART_PASSWORD}"
```

Для проверки использован временный файл netrc (`curl -n --netrc-file`), чтобы не изменять личный `~/.netrc`.

```json
[ {
  "key" : "example-repo-local",
  "description" : "Example artifactory repository",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/example-repo-local",
  "packageType" : "Generic"
}, {
  "key" : "myapp-dev-local",
  "description" : "",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/myapp-dev-local",
  "packageType" : "Generic"
}, {
  "key" : "myapp-local",
  "description" : "",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/myapp-local",
  "packageType" : "Generic"
}, {
  "key" : "myapp-prod-local",
  "description" : "",
  "type" : "LOCAL",
  "url" : "http://localhost:8081/artifactory/myapp-prod-local",
  "packageType" : "Generic"
}, {
  "key" : "maven-central",
  "description" : "",
  "type" : "REMOTE",
  "url" : "https://repo1.maven.org/maven2/",
  "packageType" : "Maven"
}, {
  "key" : "myapp-all",
  "description" : "",
  "type" : "VIRTUAL",
  "url" : "http://localhost:8081/artifactory/myapp-all",
  "packageType" : "Maven"
} ]
```

Для CI удобнее использовать переменную окружения, которую система подставляет из своего хранилища секретов при запуске задачи. Не нужно создавать файл с паролем на каждой машине, выполняющей сборку.

## Задание 6

```text
HTTP-код: 200

real	0m1.017s
user	0m0.005s
sys	0m0.004s
HTTP-код: 200

real	0m0.027s
user	0m0.007s
sys	0m0.006s
```

![Кэшированный JUnit 4.13.2](pro06.png)

В local хранятся артефакты, которые загрузили в этот репозиторий. Remote получает файлы из внешнего источника и кэширует их после обращения.

## Задание 7

```text
200
```

Если один и тот же путь есть в нескольких репозиториях, преимущество получает репозиторий, в котором Artifactory первым найдёт подходящий файл. Внутренние пакеты следует искать раньше внешних, чтобы исключить подмену одноимённой зависимостью из публичного источника.

## Задание 8

```text
dev:  68481595d54c8776ab3109018ab4b0f54c79715c19c6b9d607fb3bdb4d70a16f
prod: 68481595d54c8776ab3109018ab4b0f54c79715c19c6b9d607fb3bdb4d70a16f
```

При повторной сборке могут измениться зависимости, исходный код или параметры окружения. В production в результате попадёт не тот файл, который прошёл тестирование. При переносе готового архива его содержимое и контрольная сумма сохраняются.

## Задание 9

```bash
#!/usr/bin/env bash
# pipeline.sh — мини-CI/CD: публикация → деплой → проверка
# Использование: ./pipeline.sh <версия>
set -euo pipefail

VERSION="${1:?Использование: ./pipeline.sh <версия>}"

echo "=== Этап 1: публикация $VERSION ==="
# 1. ВПИШИТЕ вызов скрипта публикации из pro02 с передачей версии:
(cd ../pro02-publish && ./publish.sh "$VERSION")

echo "=== Этап 2: деплой ==="
# 2. ВПИШИТЕ вызов скрипта деплоя из pro03:
(cd ../pro03-deploy && ./deploy.sh)

echo "=== Этап 3: проверка ==="
ACTUAL=$(cat ../pro03-deploy/deploy/VERSION)
# 3. ВПИШИТЕ условие: развёрнутая версия должна равняться запрошенной:
if [[ "$VERSION" == "$ACTUAL" ]]; then
  echo "OK: в продуктиве версия $ACTUAL"
else
  echo "ПРОВАЛ: просили $VERSION, а развернулась $ACTUAL" >&2
  exit 1
fi
```

```text
=== Этап 1: публикация 1.3.0 ===
Опубликовано: myapp-local/myapp/1.3.0/myapp-1.3.0.tar.gz
=== Этап 2: деплой ===
Последняя версия: 1.3.0
Развёрнута версия: 1.3.0
=== Этап 3: проверка ===
OK: в продуктиве версия 1.3.0
=== Этап 1: публикация 9.9.9 ===
Версия 9.9.9 не подготовлена
```

## Задание 10

[publish.yml](publish.yml)

Workflow подготовлен, запуск на GitHub не выполнялся: Artifactory работает локально.

В CI сборка выполняется по одному workflow на отдельной машине при каждом push. Поэтому она не зависит от того, какие программы и файлы были на ноутбуке, а результат каждого запуска можно проверить в журнале.
