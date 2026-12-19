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

tar -czf "$ART_NAME" -C myapp .

CODE=$(curl -s -u "admin:$PASSWORD" -o /dev/null -w "%{http_code}" \
  -T "$ART_NAME" \
  "$ART_URL/$REPO/myapp/$VERSION/$ART_NAME")

if [[ "$CODE" == "201" ]]; then
  echo "Опубликовано: $REPO/myapp/$VERSION/$ART_NAME"
else
  echo "Ошибка публикации: HTTP $CODE" >&2
  exit 1
fi
```

```text
Опубликовано: myapp-local/myapp/1.1.0/myapp-1.1.0.tar.gz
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

latest=$(echo "$versions" | tail -n 1)
echo "Последняя версия: $latest"

file="myapp-$latest.tar.gz"
curl -fsS -u "admin:$PASSWORD" -o "/tmp/$file" \
  "$ART_URL/$REPO/myapp/$latest/$file"

rm -rf deploy && mkdir deploy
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

Пользователь CI должен читать и публиковать артефакты. Право удаления ему не нужно, поскольку ошибка в скрипте может привести к потере опубликованных версий.

## Задание 5

```bash
PASSWORD="${ART_PASSWORD:?Задайте переменную ART_PASSWORD}"
```

Для проверки `curl -n` использован временный файл netrc, указанный через `--netrc-file`.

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

Для CI лучше использовать переменную окружения. Её значение можно получать из хранилища секретов при запуске сборки, не сохраняя пароль в файле.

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

В local загружаются собственные артефакты, а remote скачивает файлы из внешнего репозитория и сохраняет их в кэше.

## Задание 7

```text
200
```

При совпадении пути Artifactory отдаст файл из репозитория, который находится выше в порядке поиска. Лучше сначала искать во внутреннем репозитории, иначе можно получить одноимённую зависимость из внешнего источника.

## Задание 8

```text
dev:  68481595d54c8776ab3109018ab4b0f54c79715c19c6b9d607fb3bdb4d70a16f
prod: 68481595d54c8776ab3109018ab4b0f54c79715c19c6b9d607fb3bdb4d70a16f
```

При повторной сборке могут измениться зависимости или окружение, и в production попадёт архив, который не проходил тестирование. При переносе из dev используется тот же файл, его контрольная сумма не меняется.

## Задание 9

```bash
#!/usr/bin/env bash
# pipeline.sh — мини-CI/CD: публикация → деплой → проверка
# Использование: ./pipeline.sh <версия>
set -euo pipefail

VERSION="${1:?Использование: ./pipeline.sh <версия>}"

echo "=== Этап 1: публикация $VERSION ==="
(cd ../pro02-publish && ./publish.sh "$VERSION")

echo "=== Этап 2: деплой ==="
(cd ../pro03-deploy && ./deploy.sh)

echo "=== Этап 3: проверка ==="
ACTUAL=$(cat ../pro03-deploy/deploy/VERSION)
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
```

## Задание 10

[publish.yml](publish.yml)

Artifactory работает локально, поэтому workflow на GitHub не запускался.

В CI при каждом push сборка запускается в заданном окружении. В отличие от запуска на ноутбуке, она не зависит от локальных файлов и установленных программ. Результат можно посмотреть в журнале запуска.
