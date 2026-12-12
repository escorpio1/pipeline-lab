# Отчёт: сквозной пайплайн — от коммита до деплоя

Репозиторий: https://github.com/escorpio1/pipeline-lab
Образ: `ghcr.io/escorpio1/pipeline-lab`

Итоговые файлы:
- `.github/workflows/ci.yml` — lint → test → build → Trivy → push в GHCR → smoke;
- `app/Dockerfile` — `python:3.12-slim` и обновление пакетов;
- `.trivyignore` — политика подавления находок;
- `docker-compose.deploy.yml` — деплой из `docker-release-local`.

Скриншоты лежат в `docs/screenshots/` (имена файлов указаны ниже).

---

## Занятие 1

| Шаг | Что | Скриншот |
|---|---|---|
| 0 | Репозиторий после первого пуша | `l1-step0-repo.png` |
| 2 | Зелёный прогон lint + test (`3 passed`) | `l1-step2-green.jpg` |
| 4 | Упавший прогон с отчётом Trivy на `python:3.8-slim` | `l1-step4-red.jpg` |
| 4 | Зелёный прогон после перехода на `python:3.12-slim` | `l1-step4-green.jpg` |
| 5 | Пакет в GHCR с двумя тегами | `l1-step5-ghcr.jpg` |
| 7 | `curl localhost:8080` и `docker compose ps` | `l1-step7-deploy.png` |

**Зачем запускать локально то, что сделает CI?** Цикл обратной связи
на своей машине занимает секунды, а пуш и ожидание раннера — минуты.
Кроме того, если команду нельзя выполнить руками, в CI её не отладить:
пайплайн только автоматизирует проверенные шаги.

---

## Задание 1. Кэш

```yaml
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: app/requirements-dev.txt
...
      - uses: docker/setup-buildx-action@v3
      - name: Build image (load locally for scan)
        uses: docker/build-push-action@v6
        with:
          context: app
          load: true
          build-args: APP_VERSION=${{ steps.vars.outputs.version }}
          tags: ${{ steps.meta.outputs.tags }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

**Пуш через action (`push: true`), а не ручной `docker push`.** Ручной
`docker push` с токеном Actions отвечает `denied`, а action пушит
надёжно и сразу все теги из metadata-action. Порядок такой: сборка
с `load: true` → скан Trivy → второй вызов build-push-action с
`push: true`. Второй вызов берёт все слои из кэша, поэтому пересборки
нет, а образ с уязвимостями никогда не попадает в реестр.

Время джобы `docker`: до — сборка образа 20 с (без кэша), после — 9 с (слои из кэша) (`t1-before.jpg`, `t1-after.jpg`).

**Почему второй прогон быстрее:** зависимости pip и неизменившиеся слои
образа восстанавливаются из кэша GitHub Actions, а не скачиваются
и не собираются заново.

---

## Задание 2. Версия из git-тега

```yaml
on:
  push:
    branches: [main]
    tags: ["v*"]
...
      - name: Docker metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ steps.vars.outputs.image }}
          tags: |
            type=sha,format=long
            type=semver,pattern={{version}}
            type=raw,value=latest,enable={{is_default_branch}}
```

`APP_VERSION`: на теге `v0.1.0` передаётся `0.1.0` (`${GITHUB_REF_NAME#v}`
из `github.ref_name`), на ветке — хэш коммита.
`type=sha,format=long` даёт тег `sha-<полный хэш>`, по нему smoke-джоба
однозначно находит только что собранный образ.

Проверка: `git tag v0.1.0 && git push origin v0.1.0` → в GHCR теги
`0.1.0`, `latest`, `sha-…` (`t2-ghcr-tags.jpg`).

```
$ curl localhost:8080
{"service":"demo-app","version":"0.1.0"}
```

---

## Задание 3. HIGH и .trivyignore

```yaml
      - name: Scan image with Trivy
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: ${{ steps.vars.outputs.image }}:sha-${{ github.sha }}
          severity: CRITICAL,HIGH
          ignore-unfixed: true
          trivyignores: .trivyignore
          exit-code: "1"
```

**Что общего у большинства находок?** У них статус `affected` /
`will_not_fix`: исправления в Debian пока нет (или его не будет вообще).
Мы можем только ждать обновления дистрибутива, поэтому «починить всё
сейчас» невозможно. Блокировать на них релиз бессмысленно: пайплайн
будет красным всегда, и команда перестанет обращать внимание на сканер.

**Оставшаяся находка после `ignore-unfixed`** (скриншот `t3-finding.jpg`):

| CVE | Пакет | Установлено | Фикс |
|---|---|---|---|
| CVE-2025-47273 (HIGH) | setuptools | 70.3.0 | 78.1.1 |

**Как поступил: подавил с обоснованием.** Сначала попробовал починить:
добавил в Dockerfile `pip install --upgrade pip setuptools wheel`, но Trivy
всё равно находит в образе setuptools 70.3.0 (эта копия приходит вместе
с базовым образом, и обновление её не заменяет). Поэтому выбран второй
путь — `.trivyignore`:

- уязвимость — path traversal в `PackageIndex` setuptools, то есть
  при скачивании пакетов во время установки;
- в рантайме приложение (Flask) setuptools не вызывает и ничего не скачивает,
  поэтому эксплуатировать уязвимость в работающем контейнере нечем;
- пересматриваем при обновлении базового образа `python:3.12-slim`
  (как только он придёт с setuptools ≥ 78.1.1, строку удаляем),
  но не позже 01.03.2027.

Плюсы починки (путь 1): уязвимость реально закрыта. Минусы: сборка
менее воспроизводима, образ растёт, и, как видно, не всякую копию пакета
так можно заменить. Плюсы подавления (путь 2): пайплайн зелёный и решение
задокументировано. Минус: нужно не забыть пересмотреть.

`.trivyignore`:

```
CVE-2025-47273 # setuptools 70.3.0 -> фикс 78.1.1; path traversal в PackageIndex при скачивании пакетов; в рантайме Flask-приложения setuptools не используется; пересмотреть при обновлении python:3.12-slim, не позже 01.03.2027
```

---

## Задание 4. Сломанный пайплайн

1. **Невалидный YAML:** у шага `- run: ruff check app` лишний отступ,
   он оказался вложен в предыдущий шаг, и GitHub не смог разобрать
   workflow (джобы не появились). Исправил: выровнял отступ с соседними шагами.
2. **Имя образа с заглавными буквами:** `IMAGE: ghcr.io/.../DEMO-APP`
   → docker: `repository name must be lowercase`. Исправил на строчное
   `pipeline-lab` (владельца тоже приводим к нижнему регистру).
3. **Нет логина перед пушем:** шаг Push падал с `denied`/`unauthorized`.
   Исправил: добавил `docker/login-action@v3` в `ghcr.io` с `GITHUB_TOKEN`
   перед `build-push-action`.

Итоговый зелёный прогон: `t4-green.jpg`. После этого `broken.yml` удалён
из репозитория.

---

## Задание 5. Smoke-тест

```yaml
  smoke:
    needs: docker
    runs-on: ubuntu-latest
    env:
      IMAGE: ${{ needs.docker.outputs.image }}:sha-${{ github.sha }}
      EXPECTED_VERSION: ${{ needs.docker.outputs.version }}
    steps:
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - run: |
          docker pull "$IMAGE"
          docker run -d --name smoke -p 8000:8000 "$IMAGE"
      - run: |
          set -euo pipefail
          for i in $(seq 1 15); do
            curl -fsS http://localhost:8000/health && break
            [ "$i" -eq 15 ] && { docker logs smoke; exit 1; }
            sleep 2
          done
          curl -fsS http://localhost:8000/health | grep -q '"status":"ok"'
          curl -fsS http://localhost:8000/ | grep -q "\"version\":\"${EXPECTED_VERSION}\""
```

Проверка честности: в `/health` временно вернул `jsonify(status="fail"), 500`,
джоба `smoke` упала (`curl -f` возвращает ошибку на 5xx) — `t5-red.jpg`.
Вернул как было — `t5-green.jpg`.
(Проверка падает и раньше, на `pytest`. Для чистоты эксперимента тест
`test_health_is_ok` можно временно пропустить, иначе до smoke дело не дойдёт.)

---

## Задание 6. Promotion staging → release

```bash
docker login localhost:8081
docker pull localhost:8081/docker/escorpio1/pipeline-lab:1.0.0
docker tag  localhost:8081/docker/escorpio1/pipeline-lab:1.0.0 \
            localhost:8081/docker-staging-local/pipeline-lab:1.0.0
docker push localhost:8081/docker-staging-local/pipeline-lab:1.0.0

jf rt docker-promote pipeline-lab docker-staging-local docker-release-local \
  --source-tag=1.0.0 --copy
jf rt s "docker-release-local/"
```

Аргументы `docker-promote`: имя образа, исходный репозиторий, целевой
репозиторий. `--source-tag` — какой тег продвигаем (без него продвигаются
все теги). `--copy` — копировать, а не перемещать, чтобы образ остался
и в staging (история и возможность повторной проверки).

Вывод команды и список файлов: `t6-promote.png`.

`docker-compose.deploy.yml`:

```yaml
services:
  app:
    image: localhost:8081/docker-release-local/pipeline-lab:${APP_TAG:-1.0.0}
    container_name: demo-app
    ports:
      - "8080:8000"
    restart: unless-stopped
```

**Чем promotion лучше прямого push в release?** В release попадает ровно
тот же образ (тот же digest), который прошёл проверки в staging, без
пересборки и повторной загрузки. Права на запись в release можно дать
только процессу promotion. В Artifactory остаётся след, что и когда
продвинули. Прямой push позволяет положить в release что угодно,
в том числе непроверенную сборку.

---

## Задание 7. Откат

```bash
# выпуск новой версии
APP_TAG=1.0.1 docker compose -f docker-compose.deploy.yml up -d
curl localhost:8080     # {"service":"demo-app","version":"1.0.1"}

# инцидент -> откат без сборки
APP_TAG=1.0.0 docker compose -f docker-compose.deploy.yml up -d
curl localhost:8080     # {"service":"demo-app","version":"1.0.0"}
```

1. **Время:** выпуск занял несколько минут (пайплайн + promotion), а откат —
   секунды: образ уже лежит в реестре (и, скорее всего, в локальном кэше
   Docker), нужно только пересоздать контейнер.
2. **Если собирать на сервере при деплое:** откат означал бы пересборку
   старого коммита. Это долго, и результат может отличаться: за это время
   обновились базовый образ и пакеты, а сборка может просто упасть.
   Под откатом не было бы проверенного артефакта.
3. **Почему не `latest`:** это плавающий тег, он уже указывает на сломанную
   версию, и «вернуться на latest» ничего не откатит. Хэш или семвер
   неизменны и однозначно указывают на конкретную проверенную сборку.

---

## Задание 8. Полный цикл

Чек-лист (скриншот на каждый пункт):

- [ ] нет лишних workflow, `broken.yml` удалён — `t8-1-workflows.png`
- [ ] `.trivyignore` с осмысленным комментарием — `t8-2-trivyignore.png`
- [ ] пайплайн зелёный по тегу `v1.0.0` и по ветке main — `t8-3-green.jpg`
- [ ] deploy-файл смотрит в `docker-release-local` — `t8-4-deploy.png`
- [ ] откат к `1.0.0` меньше минуты — `t8-5-rollback.jpg`

```
$ curl localhost:8080/health
{"status":"ok"}
$ curl localhost:8080
{"service":"demo-app","version":"1.0.0"}
$ docker compose -f docker-compose.deploy.yml ps
NAME       IMAGE                                                  STATUS
demo-app   localhost:8081/docker-release-local/pipeline-lab:1.0.0  Up
```

---

## Проблемы стенда и как решены

1. **Свежий JCR (`artifactory-jcr:latest`) не стартовал**: роутер ждал сервис
   `jfbus` (`Missing required services: [jfbus]`), UI отвечал 503. В новых
   версиях JFrog JFBus включён по умолчанию, а в одиночном docker-контейнере
   он не запускается. Решение: `docker-compose.override.yml` с
   `JF_JFBUS_ENABLED=false` — после перезапуска статус `healthy`, UI 200.
2. **Mac на Apple Silicon (arm64)**: `docker pull` отвечал
   `no matching manifest for linux/arm64/v8` — CI собирает образ только под
   `linux/amd64`. Решение: `--platform linux/amd64` при pull и
   `platform: linux/amd64` в compose-файлах (Docker Desktop запускает образ
   в эмуляции). Альтернатива на будущее — мультиплатформенная сборка
   (`platforms: linux/amd64,linux/arm64` в build-push-action).
